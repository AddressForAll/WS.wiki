Conforme [*issue* 20](https://github.com/AddressForAll/WS/issues/20), essa é uma demanda de interoperabilidade.

Foi realizado `alter table ingest.layer_file add column country_id integer` para controlar o ID ISO de país já na ingestão, e posteriormente incluir no pack_id por conversão decimal. Por exemplo se o pack_ID do Brasil é 35, e o ID do Brasil é 76, então o novo pack_id será `(lpad(country_id::text,3,'0')||lpad(pack_id::text,6,'0'))::int` 
;



----

## Lembretes

Padronização de nomes de VIEW: todas iniciam por `vw`, sintaxe `vw{number}{label}`  são padronizadas para múltiplos usos, `vwfast` para consulta rápida de perfil dos dos no terminal, e demais `vw_*` são especializadas ou em análise.

As views abaixo deveriam estar definidas em [ingest-step1-ini.sql](https://github.com/AddressForAll/WS/blob/master/src/ingest-step1-ini.sql), exceto por `ingest.vwfast_layer_file`.

```sql
CREATE VIEW ingest.vw01info_feature_type AS 
 SELECT f.ftid,
    f.ftname,    f.geomtype,
    f.need_join, f.description,
    COALESCE(f.info, '{}'::jsonb) || ((
           SELECT to_jsonb(t2.*) AS to_jsonb
           FROM ( SELECT c.ftid AS class_ftid,
                    c.ftname AS class_ftname,
                    c.description AS class_description,
                    c.info AS class_info
                   FROM ingest.feature_type c
                  WHERE c.geomtype = 'class'::text 
                        AND c.ftid::float = (10::float * round((f.ftid / 10)::float))) t2)) AS info
   FROM ingest.feature_type f
   WHERE f.geomtype <> 'class';

CREATE VIEW ingest.vw03full_layer_file AS
 SELECT lf.file_id,         lf.pck_id,
    lf.pck_fileref_sha256,
    lf.ftid,                lf.file_type,
    lf.proc_step,           lf.hash_md5,
    lf.file_meta,           lf.feature_asis_summary,
    ft.ftname,              ft.geomtype,
    ft.need_join,           ft.description,
    ft.info AS ft_info
   FROM ingest.layer_file lf
     JOIN ingest.vw01info_feature_type ft ON lf.ftid = ft.ftid;

CREATE VIEW ingest.vwfast_layer_file AS
 SELECT pck_id,    file_id,
    ftname,        file_type,
    file_meta ->> 'file' AS file
   FROM ingest.vw03full_layer_file
  ORDER BY vw03full_layer_file.pck_id, vw03full_layer_file.file_id;
```

### Fatorando PubLib

* File functions: 
* Math compĺements https://www.postgresql.org/docs/current/functions-math.html
* GeoJSON functions: depende de file 
 