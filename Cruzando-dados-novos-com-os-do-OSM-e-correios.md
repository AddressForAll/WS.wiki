Depois de [[Trazendo dados pertinentes do OSM]], 

dl03t_main com osm_road, osm_point e osm_city

select c.isolabel_ext, count(*) n, round(sum(st_length(r.geom,true))/1000) as km from osm_road r inner join osm_city c  ON c.osm_id=r.jurisdiction_osm_id group by 1;
