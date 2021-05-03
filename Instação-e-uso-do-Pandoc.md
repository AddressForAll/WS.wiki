Lembrar que além do Pandoc tem o software especializado, [markdown-it](https://github.com/markdown-it/markdown-it) que converte para HTML incluindo markdowns linkados, com port para Python, resolvendo o problema como [mkdocs](https://www.mkdocs.org/).

---

O [Pandoc](https://pandoc.org) é uma importante ferramenta para a gestão e registro de documentos, inclusive na [Uniproof](uniproof.com.br), pois garante que coisas estranhas sejam convertidas em coisas padronizadas:

* Markdown para documentação técnica em geral;
* [HTML5-onlyContent](https://github.com/okfn-brasil/HTML5-onlyContent) para documentos oficiais.

## Instalação

As instruções para Debian Linux são claras em [pandoc.org/installing](https://pandoc.org/installing.html), mas tem uma importante pegadinha: **jamais usar `apt`**, sempre seguir a segunda recomendação, que é `sudo dpkg -i $DEB`. Exemplo: 

```sh
wget https://github.com/jgm/pandoc/releases/download/2.9.2.1/pandoc-2.9.2.1-1-amd64.deb`
sudo dpkg -i pandoc-2.9.2.1-1-amd64.deb
pandoc --version
```

## Uso

Usando o comando `pandoc` no terminal  Linux.

### Conversão de HTML GoogleDoc para HTML5 limpo
Tipicamente utulizaremos o GoogleDoc, que é o mais seguro e ao mesmo tempo ainda mais simples do que MS-Word, além de fazer o meio de campo com o próprio MS-Word. Basta solicitar *download* do formato *"página Web (`.html` compactado)"*, que vai baixar um arquivo `.zip`, por exemplo `EstatutoAfA.htm.zip`.

```sh
unzip EstatutoAfA.htm.zip
pandoc -t html5  EstatutoAfA.htm  > EstatutoAfA.pandoc1.htm
```

No futuro outros softwares farão parsing to `.pandoc1.htm`. Para gerar PDF podemos usar PrinceXML ou [similar](https://print-css.rocks/tools).

### Conversão de HTML GoogleDoc para Markdown

Ver [instruções de exemplo neste link](https://github.com/CidadeAmarela/transcri-lex/blob/master/BR/Federal/Lei/_originais/lote2018-03-13~planalto/README.md).

No caso de documentos destivados à documentação técnica, Specs, pode fazer direto, por exemplo
```sh
pandoc -f html-native_divs-native_spans -t gfm  a4a-Spec03A1-cep.html > spec03A1-cep.md
```