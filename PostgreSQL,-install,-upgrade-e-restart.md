Não instalar em docker, como se trata de um serviço comum para diversos outros serviços (PostgREST, PHP via NGINX, conversores, etc.) convem manter apenas os outros serviços, como PostgREST, em docker.

Se está tudo bem,  no UBUNTU basta verificar *status* ou fazer *restart*:
```sh
sudo service postgresql restart
```