
## preparo

Levando a `optim.jurisdiction` para a  base dl01t_osm e conferindo municípios disponíveis.
```sh
#psql dl03t_main -- building
#psql dl01t_osm   -- dump OSM Planet
pg_dump  --format plain --verbose --file "/tmp/pg_io/transport01.sql" --table optim.jurisdiction \
         --table optim.donor --table optim.auth_user --table optim.donatedPack \
         dl03t_main
psql dl01t_osm < "/tmp/pg_io/transport01.sql"
```

```sql
select count(*) 
from planet_osm_polygon p inner join optim.jurisdiction j 
     ON  -p.osm_id=j.osm_id and p.tags->'IBGE:GEOCODIGO' ~ '^\d+$' 
     and (p.tags->'IBGE:GEOCODIGO')::bigint=jurisd_local_id
;
-- test:
select * from eclusa.cityfolder_input('igor');
```

... Trazer todos municípios de `optim.origin` e interseções com respectivas BBOX.

```sql
select array_agg(distinct jurisd_osm_id) from optim.origin; -- resulta em 
select unnest('{242324,242397,242595,296625,296650,297533,297564,297599,297611,297687,297897,297919,297968,297991,297995,298019,298216,298227,298253,298285,298413,298424,298426,298442,298470,303585,314856,326253,334022,368782,368786,1825815,1825817,1826737,2220782,2220789}'::bigint[]) as osm_id;
```



