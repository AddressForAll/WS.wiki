
## preparo

Levando a `optim.jurisdiction` para a  base dl01t_osm e conferindo municípios disponíveis.
```sh
#psql dl03t_main -- building
#psql dl01t_osm   -- dump OSM Planet
pg_dump  --format plain --verbose --file "/tmp/pg_io/test.sql" --table optim.jurisdiction dl03t_main
psql dl01t_osm < "/tmp/pg_io/test.sql"
```

```sql
select count(*) 
from planet_osm_polygon p inner join optim.jurisdiction j 
     ON  -p.osm_id=j.osm_id and p.tags->'IBGE:GEOCODIGO' ~ '^\d+$' 
     and (p.tags->'IBGE:GEOCODIGO')::bigint=jurisd_local_id
;
```


