
```sql
-- CSV file of id_origin 5175, pack_id 12, hash 1ce29a555565be5f540ab0c6f93ac55797c368293e0a6bfb479a645a5a23f542
 -- select ingest.fdw_generate_getCSV('enderecos','br_mg_bho');
 -- creates tmp_orig.fdw_enderecos_br_mg_bho by source: /tmp/pg_io/br_mg_bho-enderecos.csv

INSERT INTO ingest.addr_point (pack_id,streetname,housenumber,geom)
  SELECT 12, SIGLA_TIPO_LOGRADOURO ||' '|| NOME_LOGRADOURO AS street_name,
         NUMERO_IMOVEL AS house_number,
         ST_Transform( ST_SetSRID(GEOMETRIA::geometry, 31983), 4326) as geom
  FROM tmp_orig.fdw_enderecos_br_mg_bho
  WHERE LETRA_IMOVEL is null OR LETRA_IMOVEL=''
;
-- test: select pack_id, st_geohash(geom,5) ghs, count(*) n from ingest.addr_point group by 1,2 order by 1,2;
--   select distinct streetname from ingest.addr_point order by 1;
```