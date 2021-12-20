https://github.com/AddressForAll/WS-CO

## Users e origem
elpbatista, Gamamarcello. Origem fork: https://github.com/elpbatista/address-for-all

1. Fork as WS-CO
2. add README, mv src/assert.sql, src/queries.sql
2. add lib from Batista's database, src/lib-API.sql

## Issue1
a pasta web é uma simulação de site "com casca AddressForAll". É um site apartado, para ficar em http://local.addressforall.org

Adendos:

* depois que registrado o pacote, atualizar com cuidado usando fragmentos do index de [elpbatista/address-for-all/tree/main/web](https://github.com/elpbatista/address-for-all/tree/main/web) e atualizando integralmente com ele as pastas /assets e /img

* quem for colocar no servidor, rodar as permissões abaixo.

```bash
chown -R postgres:www-data /var/www/local.addressforall.org/
find  /var/www/local.addressforall.org/* -type d -exec chmod 774 {} \+
find  /var/www/local.addressforall.org/* -type f -exec chmod 664 {} \+
```

## Issue2
Olhando para o [fonte HTML publicado online](http://local.addressforall.org/) reparamos que são duas `div`s a serem acertadas,     

* div do mapa, `<div id="map">` 
* div da caixa de texto para busca, `<div id="afo-search" class="ui-widget search">` 

As duas estão com CSS errado (absoluto), tornar ele relativo

Nota: para ver a fonte, se ^U desabilitado, acrescente `view-source:`  à URL. Ou seja, use `view-source:http://local.addressforall.org/`