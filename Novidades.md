Novidades sobre os redirecionamentos e *webservices* nos nomes de dominio do Instituto AddressForAll.

## Redirecionamentos

* `tv.addressforall.org` esta funcionando, por hora redireciona apenas Youtube, mas *downloads* e outros  fornecedores de *streaming* podem ser utilizados.

    - Canal http://tv.addressforall.org
    - Video específico,  http://tv.addressforall.org/MXzDtA48rdo 

* `preserv.addressforall.org` esta funcionando no modo download, ou seja, permite fazer download a partir do nome completo do arquivo. Exemplos: 
    - [preserv.addressforall.org/download/058a602*.rar](http://preserv.addressforall.org/download/058a6022054e8b3f9ba81f25f7511b58cbd4ad616b0510033b917f3f7f9f23d5.rar)
    - [preserv.addressforall.org/download/076312e*.zip](http://preserv.addressforall.org/download/076312ec9decde9d854e0cd6913e3706703373500e129e39cd80c1b25dbead45.zip)
    - [preserv.addressforall.org/download/079c405*.geojson](http://preserv.addressforall.org/download/079c4057762797ae4e046e330e1053e1dcf3cbb411c617772be44049764b60f0.geojson)
    - [preserv.addressforall.org/download/08074d0*.kmz](http://preserv.addressforall.org/download/08074d0c4cf032ffbaf8f6c0596afd637ea5be38280d0b943d00eddec4451a88.kmz)
    - [preserv.addressforall.org/download/f0fd316*.pdf](http://preserv.addressforall.org/download/f0fd316ff8482ded50be8c537c48c17c6114c6844a6b76a0e99335a0288a60e7.pdf)

* `git.addressforall.org` esta funcionando. Exemplos:
    - Geral http://git.addressforall.org
    - Git específico,  http://git.addressforall.org/digital-preservation
    - Arquivo específico,  http://git.addressforall.org/digital-preservation-BR/blob/master/data/in/br-donor.csv
    - Git diferenciado,  http://git.addressforall.org/licenses

* `git-raw.addressforall.org` esta funcionando, permite o *download* direto de dados brutos. No exemplo acima, se queremos nao a pagina HTML do Github mas o arquivo `br-donor.csv`, basta remover o `/blob`, ou seja, sera simplesmente<br/>http://git-raw.addressforall.org/digital-preservation-BR/master/data/in/br-donor.csv

## API teste

A base *testing*, `dl03t_main`, eh utilizada no dia a dia do desenvolvimento e manutencao.  Principais dispositivos ativos, falta o recheio com tabelas e funcoes.

APIs ja em uso, sintaxe `/v1{formatoSaida}/{modulo}/{funcao}/{parametros}`:

* http://api-test.addressforall.org/v1/ Bug (no futuro catalogo)

* **Eclusa**, exemplos. 
     - ([htm](http://api-test.addressforall.org/v1.htm/eclusa/checkuserdir/peter)) http://api-test.addressforall.org/v1/eclusa/checkuserdir/peter
     - ([htm](http://api-test.addressforall.org/v1.htm/eclusa/checkuserfiles_step1/igor/0)) http://api-test.addressforall.org/v1/eclusa/checkuserfiles_step1/igor/0
     - ([htm](http://api-test.addressforall.org/v1.htm/eclusa/checkuserfiles_step1/igor)) http://api-test.addressforall.org/v1/eclusa/checkuserfiles_step1/igor
     - ([htm](http://api-test.addressforall.org/v1.htm/eclusa/checkuserfiles_step2/igor)) http://api-test.addressforall.org/v1/eclusa/checkuserfiles_step2/igor
     - ...

* **Nav Eclusa**, exclusivamente HTML, implementando certa navegabilidade pelas APIs da Eclusa. <br/>http://api-test.addressforall.org/v1.htm/nav_eclusa

* View Core, **Jurisdiction** item, exemplos:
     - ([htm](http://api-test.addressforall.org/v1.htm/vw_core/jurisdiction/BR-MG-BHE))  http://api-test.addressforall.org/v1/vw_core/jurisdiction/BR-MG-BHE
     - ([htm](http://api-test.addressforall.org/v1.htm/vw_core/jurisdiction/BR-SP-SJC))  http://api-test.addressforall.org/v1/vw_core/jurisdiction/BR-SP-SJC
     - ([htm](http://api-test.addressforall.org/v1.htm/vw_core/jurisdiction/BR-SP-SaoJoseCampos)) http://api-test.addressforall.org/v1/vw_core/jurisdiction/BR-SP-SaoJoseCampos
     - ([htm](http://api-test.addressforall.org/v1.htm/vw_core/jurisdiction/br;sp;sao.jose.campos))  http://api-test.addressforall.org/v1/vw_core/jurisdiction/br;sp;sao.jose.campos
     - ([htm](http://api-test.addressforall.org/v1.htm/vw_core/jurisdiction/298019))  http://api-test.addressforall.org/v1/vw_core/jurisdiction/298019
     - ([htm](http://api-test.addressforall.org/v1.htm/vw_core/jurisdiction/br/3549904)) http://api-test.addressforall.org/v1/vw_core/jurisdiction/br/3549904
     - ([htm](http://api-test.addressforall.org/v1.htm/vw_core/jurisdiction/76/3549904))  http://api-test.addressforall.org/v1/vw_core/jurisdiction/76/3549904

* View Core, **Jurisdiction** listagem (completa ou com filtro), exemplos:
     - full paginada ([htm](http://api-test.addressforall.org/v1.htm/vw_core/jurisdiction?limit=100&offset=34))    http://api-test.addressforall.org/v1/vw_core/jurisdiction?limit=100&offset=34
     - free ([htm](http://api-test.addressforall.org/v1.htm/vw_core/jurisdiction/isolabel_ext.lk.BR-SP-Ad))  http://api-test.addressforall.org/v1/vw_core/jurisdiction/isolabel_ext.lk.BR-SP-Ad
     - second level ([htm](http://api-test.addressforall.org/v1.htm/vw_core/jurisdiction/parent_abbrev.lk.BR))  http://api-test.addressforall.org/v1/vw_core/jurisdiction/parent_abbrev.lk.BR
     - free ([htm](http://api-test.addressforall.org/v1.htm/vw_core/jurisdiction/parent_abbrev.eq.INT))  http://api-test.addressforall.org/v1/vw_core/jurisdiction/parent_abbrev.eq.INT

* View Core, **Donor** item, exemplos:
     - ([htm](http://api-test.addressforall.org/v1.htm/vw_core/donor/1))  http://api-test.addressforall.org/v1/vw_core/donor/1
     - ([htm](http://api-test.addressforall.org/v1.htm/vw_core/donor/IBGE)) http://api-test.addressforall.org/v1/vw_core/donor/IBGE
     - ([htm](http://api-test.addressforall.org/v1.htm/vw_core/donor/cnpj:33787094000140)) http://api-test.addressforall.org/v1/vw_core/donor/cnpj:33787094000140
     - ([htm](http://api-test.addressforall.org/v1.htm/vw_core/donor/Q268072)) http://api-test.addressforall.org/v1/vw_core/donor/Q268072

* View Core, **Donor** listagem (completa ou com filtro), exemplos:
     - ([htm](http://api-test.addressforall.org/v1.htm/vw_core/donor/)) http://api-test.addressforall.org/v1/vw_core/donor/
     - ([htm](http://api-test.addressforall.org/v1.htm/vw_core/donor/scope.lk.BR-SP)) http://api-test.addressforall.org/v1/vw_core/donor/scope.lk.BR-SP
     - ([htm](http://api-test.addressforall.org/v1.htm/vw_core/donor/legalname.lk.Prefeitura+Municipal+DE+V)) http://api-test.addressforall.org/v1/vw_core/donor/legalname.lk.Prefeitura+Municipal+DE+V
     - ([htm](http://api-test.addressforall.org/v1.htm/vw_core/donor/legalname.lk.Vila)) http://api-test.addressforall.org/v1/vw_core/donor/legalname.lk.Vila
     - ([htm](http://api-test.addressforall.org/v1.htm/vw_core/donor/url~SC.gov)) http://api-test.addressforall.org/v1/vw_core/donor/url~SC.gov
     - ([htm](http://api-test.addressforall.org/v1.htm/vw_core/donor/shortname~SP-S)) http://api-test.addressforall.org/v1/vw_core/donor/shortname~SP-S

* **Nav Core Donor**, exclusivamente HTML, implementando certa navegabilidade pelas APIs da Eclusa. <br/>http://api-test.addressforall.org/v1.htm/nav_core/donor

* View Core, **Origin** listagem (completa ou com filtro), exemplos:
     - ([htm](http://api-test.addressforall.org/v1.htm/vw_core/origin/jurisd_state.eq.SP)) http://api-test.addressforall.org/v1/vw_core/origin/jurisd_state.eq.SP
     - ([htm](http://api-test.addressforall.org/v1.htm/vw_core/origin/jurisd_isolabel_ext.eq.BR-SP-Itu)) http://api-test.addressforall.org/v1/vw_core/origin/jurisd_isolabel_ext.eq.BR-SP-Itu
     - ([htm](http://api-test.addressforall.org/v1.htm/vw_core/origin/donor_id.eq.24)) http://api-test.addressforall.org/v1/vw_core/origin/donor_id.eq.24
     - ([htm](http://api-test.addressforall.org/v1.htm/vw_core/origin/donor_shortname.eq.SP-ITU)) http://api-test.addressforall.org/v1/vw_core/origin/donor_shortname.eq.SP-ITU

* View Core, **Origin** item, exemplos:
     - ([htm](http://api-test.addressforall.org/v1.htm/vw_core/origin/sha256:c35e3b28)) http://api-test.addressforall.org/v1/vw_core/origin/sha256:c35e3b28
     - ([htm](http://api-test.addressforall.org/v1.htm/vw_core/origin/5524)) http://api-test.addressforall.org/v1/vw_core/origin/5524

* **Nav Core Origin**, exclusivamente HTML, implementando certa navegabilidade pelas APIs da Eclusa. <br/>http://api-test.addressforall.org/v1.htm/nav_core/origin

API geral de consulta aa base ou seu catalogo:

* http://api-test.addressforall.org no futuro vai listar os nomes do primeiro nivel e indicar como solicitar help dos demais
* http://api-test.addressforall.org/_sql ou http://api-test.addressforall.org/_sql.json , catalogo geral em JSON 
* http://api-test.addressforall.org/_sql.csv , catalogo geral em CSV 
* `http://api-test.addressforall.org/_sql/{query}` Roda query SQL de tabela valida (conforme catalogo geral). Por exemplo http://api-test.addressforall.org/_sql/donor?select=id,legalname,url&limit=10
* `http://api-test.addressforall.org/_sql.csv/{query}` mesmo que `/_sql/{query}` porem retornando formato CSV.

Exemplo de query:
* html http://api-test.addressforall.org/v1.html/eclusa/checkuserdir/peter?select=username,pack_path
* json http://api-test.addressforall.org/v1.json/eclusa/checkuserdir/peter?select=username,pack_path

## API estavel

Por hora apenas amostra em  http://api.addressforall.org/_sql/

Assim que a base DL03 estiver consolidada poderemos promovela-la a DL04.
