Lembretes:
* docs: http://addressforall.org/_foundations/NovaGradeIBGE-poster-v2.pdf
* ...

## Exemplo

### Preparo no PostGIS
Ver https://wiki.openstreetmap.org/wiki/Brazil/Grade_Estat%C3%ADstica_Oficial

Exemplo: 
```sql
unzip grade_id14.zip
shp2pgsql -s 4326 grade_id14.shp | psql postgres://postgres@localhost/ingest1 -q
rm grade_id14.*
```
Grade IBGE expressa como centroides de coordenadas de 1km, ao invés de polígonos: a partir disso podemos verificar pontos que caem ou não nas áreas onde o IBGE identificou presença de habitantes.
 
```sql 
DROP TABLE IF EXISTS grade_merge cascade;
CREATE TABLE grade_merge AS 
  WITH grade_merge AS (
        SELECT nome_1km, masc, fem, pop, geom FROM grade_id04
        UNION ALL
        SELECT nome_1km, masc, fem, pop, geom FROM grade_id13
        UNION ALL
        SELECT nome_1km, masc, fem, pop, geom FROM grade_id14
  )
  SELECT pop, -- nome_1km,
         round(CASE WHEN pop>0 THEN 100.0*pop_fem::real/pop::real ELSE 0.0 END)::smallint AS pop_fem_perc,
         -- (pop_masc+pop_fem)=pop AS is_popsum,
         is_urban, 
         round(ST_x(geom))::int gx,
         round(st_y(geom))::int gy
  FROM (
  SELECT nome_1km ,
         COUNT(*)>1 AS is_urban,
         SUM(masc) AS pop_masc,
         SUM(fem)  AS pop_fem,
         SUM(pop)  AS pop,
         ST_Transform(  ST_Centroid( ST_Collect(geom) ),  952019  ) AS geom
  FROM grade_merge
  GROUP BY nome_1km
  ORDER BY 1
) t;

-- CHECK BY NAME:
--SELECT COUNT(*) FROM grade_merge
--WHERE NOT( substr(nome_1km,5,4)=substr(gx::text,1,4) AND substr(nome_1km,10,4)=substr(gy::text,1,4) );
```

### Resultado

Restringindo as coordenadas a 24 bits (cabem com folga as coordenadas da grade de 1km) e representando em *base 16h* (natural codes)
chegamos à seguinte sumarização da distribuição:

```sql
SELECT substr(code,1,3) as prefix, 
       count(*) n, sum(pop) as pop 
FROM (
  SELECT *, sizednat.vbit_to_baseh( interlace_24bits_pair(gx,gy), 16 ) as code 
  FROM grade_merge
) t 
GROUP BY 1 ORDER BY 1;
```

geocode_prefix |   n_cells   |   pop_tot 
-------|-------|---------
356    |  7840 |  123216
359    |  3850 |     528
 35a    |   126 |       0
 35b    | 42840 |  762055
 35c    | 62164 |  487803
 35d    | 27790 |  480403
 35e    | 68644 | 1735155
 35f    | 58076 | 2101805
 371    |  2545 |    2289
 374    | 14718 | 4345519
 375    | 12768 |  268468

A distribuição é razoável para se publicar arquivos CSV e se visualizar densidades no mapa do brasil.


### Preparo completo no PostGIS

A seguinte query gera o script de definição da UNION que alimenta a tabela final.
```sql
SELECT string_agg(E'\n\tSELECT nome_1km, masc, fem, pop, geom FROM '||table_name, E'\n\tUNION ALL') as sql_script 
FROM information_schema.tables
WHERE table_schema = 'public'   and table_name like 'grade_id%'
ORDER BY table_name;
```
Que poderia ser uma view criada dianamicamente. Então cria-se a tabela final:

```sql
DROP TABLE IF EXISTS grade_merge cascade;
CREATE TABLE grade_merge AS 
  WITH grade_merge AS (
  SELECT nome_1km, masc, fem, pop, geom FROM grade_id04
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id13
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id14
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id15
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id23
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id24
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id25
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id26
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id27
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id33
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id34
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id35
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id36
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id37
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id39
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id42
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id43
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id44
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id45
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id46
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id47
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id50
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id51
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id52
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id53
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id54
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id55
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id56
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id57
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id58
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id60
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id61
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id62
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id63
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id64
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id65
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id66
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id67
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id68
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id69
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id70
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id71
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id72
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id73
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id74
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id75
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id76
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id77
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id80
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id81
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id82
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id83
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id84
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id85
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id92
  UNION ALL SELECT nome_1km, masc, fem, pop, geom FROM grade_id93
  ),
  coredata AS (
   SELECT pop, -- nome_1km,
         round(CASE WHEN pop>0 THEN 100.0*pop_fem::real/pop::real ELSE 0.0 END)::smallint AS pop_fem_perc,
         -- (pop_masc+pop_fem)=pop AS is_popsum,
         is_urban, 
         round(ST_x(geom))::int gx,
         round(st_y(geom))::int gy
   FROM (
   SELECT nome_1km ,
         COUNT(*)>1 AS is_urban,
         SUM(masc) AS pop_masc,
         SUM(fem)  AS pop_fem,
         SUM(pop)  AS pop,
         ST_Transform(  ST_Centroid( ST_Collect(geom) ),  952019  ) AS geom
   FROM grade_merge
   GROUP BY nome_1km
   ORDER BY 1
   ) t
 )
 SELECT *, sizednat.vbit_to_baseh( interlace_24bits_pair(gx,gy), 16 ) as code
 FROM coredata
;
-- CHECK BY NAME:
--SELECT COUNT(*) FROM grade_merge
--WHERE NOT( substr(nome_1km,5,4)=substr(gx::text,1,4) AND substr(nome_1km,10,4)=substr(gy::text,1,4) );
```

----

## Download

```sh
cd /tmp/sandbox
mkdir ibge_grade
cd ibge_grade
ftp geoftp.ibge.gov.br
anonymous


cd /recortes_para_fins_estatisticos/grade_estatistica/censo_2010/
bin
passive
get grade_id04.zip 
get grade_id13.zip 
get grade_id14.zip 
get grade_id15.zip 
get grade_id23.zip 
get grade_id24.zip 
get grade_id25.zip 
get grade_id26.zip 
get grade_id27.zip 
get grade_id33.zip 
get grade_id34.zip 
get grade_id35.zip 
get grade_id36.zip 
get grade_id37.zip 
get grade_id39.zip 
get grade_id42.zip 
get grade_id43.zip 
get grade_id44.zip 
get grade_id45.zip 
get grade_id46.zip 
get grade_id47.zip 
get grade_id50.zip 
get grade_id51.zip 
get grade_id52.zip 
get grade_id53.zip 
get grade_id54.zip 
get grade_id55.zip 
get grade_id56.zip 
get grade_id57.zip 
get grade_id58.zip 
get grade_id60.zip 
get grade_id61.zip 
get grade_id62.zip 
get grade_id63.zip 
get grade_id64.zip 
get grade_id65.zip 
get grade_id66.zip 
get grade_id67.zip 
get grade_id68.zip 
get grade_id69.zip 
get grade_id70.zip 
get grade_id71.zip 
get grade_id72.zip 
get grade_id73.zip 
get grade_id74.zip 
get grade_id75.zip 
get grade_id76.zip 
get grade_id77.zip 
get grade_id80.zip 
get grade_id81.zip 
get grade_id82.zip 
get grade_id83.zip 
get grade_id84.zip 
get grade_id85.zip 
get grade_id92.zip 
get grade_id93.zip 
```

Depois de confirmada a quantidade de arquivos baixados (56) e os tamanhos (de 118K  `grade_id93.zip` a 27M  `grade_id67.zip`) pode-se efetuar  

```sh
cd /; ls /tmp/sandbox/ibge_grade/*.zip > /tmp/sandbox/ibge_grade/grades.txt; cd /tmp/sandbox/ibge_grade
while read in; do  unzip "$in"; done < grades.txt
cd /; ls /tmp/sandbox/ibge_grade/*.shp > /tmp/sandbox/ibge_grade/grades_shp.txt; cd /tmp/sandbox/ibge_grade
while read in; do  shp2pgsql -s 4326 "$in" | psql postgres://postgres@localhost/ingest1 -q ; done < grades_shp.txt
```
O processo pode ser moroso. Depois, se confirmados os ~56 shapefiles e a sua ingestão o PostgreSQL como tabelas `\dt grade_id` pode-se remover com segurança todos os arquibos gerados, `rm grade_id14.*`.