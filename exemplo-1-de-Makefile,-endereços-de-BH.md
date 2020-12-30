
```sql
-- CSV file of id_origin 5175, pack_id 12, hash 1ce29a555565be5f540ab0c6f93ac55797c368293e0a6bfb479a645a5a23f542
 -- select ingest.fdw_generate_getCSV('enderecos','br_mg_bho');
 -- creates tmp_orig.fdw_enderecos_br_mg_bho by source: /tmp/pg_io/br_mg_bho-enderecos.csv

SELECT *, n_geom-n_l AS n_used  FROM (
  SELECT count(*) n, COUNT(distinct GEOMETRIA) n_geom, count(LETRA_IMOVEL) n_l 
  FROM tmp_orig.fdw_enderecos_br_mg_bho
) t; -- 735894 | 732755 | 137559 | 595196

SELECT array_agg(distinct SIGLA_TIPO_LOGRADOURO) FROM tmp_orig.fdw_enderecos_br_mg_bho;
--  {ACS,ALA,AVE,BEC,ELP,EST,LRG,PCA,RDP,ROD,RUA,TRE,TRI,TRV,VDP,VDT,VIA}

INSERT INTO ingest.addr_point (pack_id,streetname,housenumber,geom)
  SELECT 12, SIGLA_TIPO_LOGRADOURO ||'. '|| NOME_LOGRADOURO AS street_name,
         NUMERO_IMOVEL AS house_number,
         ST_Transform( ST_SetSRID(GEOMETRIA::geometry, 31983), 4326) as geom
  FROM tmp_orig.fdw_enderecos_br_mg_bho
  WHERE LETRA_IMOVEL is null OR LETRA_IMOVEL=''
ON CONFLICT DO NOTHING; --  INSERT 0 579018
-- test:
SELECT pack_id, ghs, n, round(n*1000000/area) as n_km2 FROM 
  (SELECT pack_id, st_geohash(geom,4) ghs, count(*) n from ingest.addr_point group by 1,2 order by 1,2) t,
  LATERAL  (SELECT ST_AREA(ST_GeomFromGeoHash(t.ghs),true) as area) t2
;
--   select distinct streetname from ingest.addr_point order by 1;
```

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
