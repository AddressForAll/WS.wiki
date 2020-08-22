O _dataset_ https://datasets.ok.org.br/city-codes é um dos "core datasets" em ambos, Projeto OSMcodes-BR e Projeto AddressForAll-BR.
Em geral a ingestão se dá numa das bases de ingestão, por exemplo `ingest1`, de modo que seu conteúdo pode também ser normalizado como tabela `city` do esquema *ingest*  de transferência. 

## Preparo prévio
```sh
  cd /tmp/pg_io;
  rm br-city-codes*.*
  wget https://github.com/datasets-br/city-codes/raw/master/data/br-city-codes.csv
  # wget -O br-city-codes-datapackage.json https://github.com/datasets-br/city-codes/raw/master/datapackage.json
```

