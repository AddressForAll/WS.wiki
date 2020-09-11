Resumo:

1. cadastrar doador (nome, CNPJ, etc.)
2. a cada pacote recebido, cadastrar pacote (doador, data de doação, curador responsável e data de aceitação na curadoria)
3. desmembrar pacote em múltiplos arquivos se necessário (arquivo direto como geoJSON ou um arquivo zip fácil de carregar no PostGIS)
4. subir um ou mais arquivos para as respectivas pastas (tipicamente cidade e tipo de dado)
5. aguardar (max 1 dia) a Eclusa identificar o pacote indicar status na API. Por exemplo falhas nas pastas Igor seriam identificadas por   http://api.addressforall.org/v1.json/eclusa/checkUserFiles-step1/igor/0 e http://api.addressforall.org/v1.json/eclusa/checkUserFiles-step2/igor/0 <br>(o step2 por si já garante o backup de uma semana pelo hash, outros arquivos serão indicados como v1, v2, etc.)
6. repetir passo4 caso hajam correções ou novos pacotes. 
7. homologar e fechar o pacote: dar ok preservar permanentemente e fechar o pacote.
8. iniciar processo assistido de carga no PostGIS
9. homologar material no PostGIS
10. (caso material ruim para AddressForall) solicitar novo pacote com correções
11. gerar relatório de preservação digital com contagens, etc.
12. homologar material e realizar inclusão permanente na versão-test da base AddressForAll




