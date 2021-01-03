```sql
-- CSV file of id_origin 5175, pack_id 12, hash 1ce29a555565be5f540ab0c6f93ac55797c368293e0a6bfb479a645a5a23f542
  -- select ingest.fdw_generate_getCSV('enderecos','br_pk012');
  --   tmp_orig.fdw_enderecos_br_pk012 was created!+
  --   source: /tmp/pg_io/br_pk012-enderecos.csv 

SELECT *, n_geom-n_l AS n_used  FROM (
  SELECT count(*) n, COUNT(distinct GEOMETRIA) n_geom, count(LETRA_IMOVEL) n_l 
  FROM tmp_orig.fdw_enderecos_br_pk012
) t; -- 735894 | 732755 | 137559 | 595196

SELECT array_agg(distinct SIGLA_TIPO_LOGRADOURO) FROM tmp_orig.fdw_enderecos_br_pk012;
--  {ACS,ALA,AVE,BEC,ELP,EST,LRG,PCA,RDP,ROD,RUA,TRE,TRI,TRV,VDP,VDT,VIA}

---------- INSERE:
WITH prep AS (
    SELECT 12 AS pack_id, 
         SIGLA_TIPO_LOGRADOURO ||
            CASE WHEN SIGLA_TIPO_LOGRADOURO IN ('RUA','VIA') THEN ' ' ELSE '. ' END ||
            NOME_LOGRADOURO AS street_name,
         NUMERO_IMOVEL || COALESCE('-'||LETRA_IMOVEL,'') AS house_number,
         ST_Transform( ST_SetSRID(GEOMETRIA::geometry, 31983), 4326) as geom,
         LETRA_IMOVEL
    FROM tmp_orig.fdw_enderecos_br_pk012
    -- WHERE LETRA_IMOVEL is null -- 579018
), prep_dup_geom AS (
   select geom FROM prep GROUP BY 1 HAVING count(*)>1
), prep_dup_addr AS (
   -- duplicados por nome de rua repetido (vizinhos repetidos serão eleminados pelo DO NOTHING) 
   SELECT sthn 
   FROM (
     SELECT street_name||house_number as sthn, array_agg(st_geohash(geom,7)) as ghs_list
     FROM prep GROUP BY 1 HAVING count(*)>1
   ) t
   where count_substring_distinct(ghs_list,5)>1 -- criar funcao
)
  INSERT INTO ingest.addr_point (pack_id,vianame,housenum,geom)
    -- main set of items:
    SELECT pack_id,street_name, house_number, geom
    FROM prep
    WHERE geom NOT IN (select geom FROM prep_dup_geom) 
          AND  street_name||house_number NOT IN (SELECT sthn FROM prep_dup_addr)
    UNION 
    -- sample of duplicated geoms:
    SELECT pack_id,street_name, house_number, geom
    FROM prep
    WHERE LETRA_IMOVEL IS NULL AND geom IN  (select geom FROM prep GROUP BY 1 HAVING count(*)>1)
          AND  street_name||house_number NOT IN (SELECT sthn FROM prep_dup_addr)
    UNION 
    -- sample of duplicated address:
    SELECT pack_id,street_name || ' - zona '||st_geohash(geom,7), house_number, geom
    FROM prep
    WHERE  street_name||house_number IN (SELECT sthn FROM prep_dup_addr)
    
  ON CONFLICT  DO NOTHING -- 715795; union up to 724697
;
-- test:
SELECT pack_id, ghs, n, round(n*1000000/area) as n_km2 FROM 
  (SELECT pack_id, st_geohash(geom,4) ghs, count(*) n from ingest.addr_point group by 1,2 order by 1,2) t,
  LATERAL  (SELECT ST_AREA(ST_GeomFromGeoHash(t.ghs),true) as area) t2
;
--   select distinct streetname from ingest.addr_point order by 1;
```

## Caracterização do pacote

n    | n_geom |  n_l   | n_used 
-----|--------|--------|--------
735894 | 732755 | 137559 | 595196

pack_id | ghs  |   n    | n_km2 
--------|------|--------|-------
12 | 7h2w | 257478 |   360
12 | 7h2x | 103074 |   144
12 | 7h2y | 136422 |   190
12 | 7h2z |  82044 |   114

Dos 595196 pontos disponíveis (n_used = n_geom - n_l), 579018 não aprentaram conflito.

## Perfil das duplicações

```sql
SELECT SIGLA_TIPO_LOGRADOURO ||'. '|| NOME_LOGRADOURO AS street_name, NUMERO_IMOVEL,
       count(*) n, count(LETRA_IMOVEL) n_l
from tmp_orig.fdw_enderecos_br_pk012 group by 1,2 having count(LETRA_IMOVEL)>0
order by 3 desc, 1,2
limit 100;
```

street_name            | numero_imovel | n  | n_l 
----------------------------------|---------------|----|-----
RUA. LOURIVAL AMBROSIO BALBINO   | 94            | 26 |  25
 VDP. SEM NOME                    | 5             | 24 |   1
 RUA. ITABIRA                     | 413           | 20 |  19
 VDP. SEM NOME                    | 10            | 17 |   3
 RUA. PADRE TIAGO DE ALMEIDA      | 182           | 16 |  15
 RUA. PORANGA                     | 180           | 16 |  15
 BEC. SANTA LUZIA                 | 40            | 15 |   9
 RUA. CALDAS DA RAINHA            | 650           | 15 |  14
 RUA. ESTRADA NOVA                | 200           | 15 |  14
 RUA. PADRE TIAGO DE ALMEIDA      | 202           | 15 |  14
 RUA. RAUL SEIXAS                 | 460           | 15 |  14
 RUA. TRES                        | 50            | 15 |   4

Tipos destacados:

* **Desmembrado**: mesmo endereço de rua, diversos complementos diferentes. Caracterizado por `n-n_l ≈ 1` e `n_l>0`. Exemplo: "RUA ITABIRA, 413"; "RUA ITABIRA, 413-A"; "RUA ITABIRA, 413-B"; etc.  O algorito de localização por interpolação é o mesmo que endereço-complemento utilizado em condomínios horizontais, ou seja, localiza-se apenas o portão principal do condomínio. Neste caso, todavia, com 137559/735894=19% dos endereços com letra,  **o município deve ter seu sistema de numeracao devidamente classificado e configurado para aceitar os desmembramentos**. 

* **Informal**: caracterizado por  endereço com nome de rua informal (invalido!),  repetindo em diversos bairros ou loteamentos. Como consequência `n_l=0` ou `n/n_l>50%`. Exemplos: "VDP. SEM NOME, 5"; "RUA TRES, 50".

--------

## Resolucao das siglas

```sql
SELECT SIGLA_TIPO_LOGRADOURO, 
   COUNT(*) n, count(distinct NOME_LOGRADOURO) ndist,
   (array_agg(distinct NOME_LOGRADOURO))[1] 
FROM tmp_orig.fdw_enderecos_br_pk012 
group by 1 order by 1;
```

SIGLA | n | n_nomes | amostra de nome 
------|---|---------|-------
ACS                   |      1 |     1 | DOIS MIL QUATROCENTOS E TRINTA E UM
ALA                   |   1977 |    53 | ABIURANA
AVE                   |  49640 |   305 | MINISTRO GUILHERMINO DE OLIVEIRA
BEC                   |  33489 |  1548 | CAETANO
ELP                   |      2 |     1 | UM MIL QUATROCENTOS E TRINTA E CINCO
EST                   |    714 |     9 | ANTIGA PARA LAGOA SANTA
LRG                   |     25 |     5 | DA CASTANHEIRA
PCA                   |   2808 |   391 | ABADIA
RDP                   |     49 |    12 | J
ROD                   |   2056 |     7 | ANEL RODOVIARIO CELSO MELLO AZEVEDO
RUA                   | 642169 | 10345 | AGUINALDO DE OLIVEIRA MANGEROTTI
TRE                   |     30 |     6 | ANEL RODOVIARIO X CRISTIANO MACHADO
TRI                   |      4 |     2 | HORACIO DE MIRANDA PEREIRA
TRV                   |   2020 |   167 | ADAO
VDP                   |    814 |    96 | UM MIL E QUARENTA E QUATRO
VDT                   |     14 |     7 | ENGENHEIRO ANDRADE PINTO
VIA                   |     82 |     2 | GERALDO DIAS

Segundo a VIII - Tipo de logradouro,  https://fazenda.pbh.gov.br/ISS/cmc/preenchforms.htm
* ELP = ?
* EST = ESTRADA
* RDP = RUA DE PEDESTRE
* TRI = TRINCHEIRA
* VDP = VIA DE PEDESTRE
* VDT = VIADUTO

