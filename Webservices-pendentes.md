
## Monitoramento da eclusa

* `select * from  eclusa.cityfolder_input_packdir('igor')  order by pack_id desc`
* `SELECT * FROM API.uridisp_eclusa_checkuserfiles_step1('/eclusa/checkUserFiles-step1/igor/0')`
   - (ver `select pack_id,ctype,fid, fname,is_valid from eclusa.cityfolder_input_files('igor') order by pack_id desc`)
* `SELECT * FROM eclusa.cityfolder_input('igor') order by pack_id desc;`
* ... porque nao insere?
