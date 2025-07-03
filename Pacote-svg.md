# Informações importantes
Pacote tem por objetivo permitir que imagens do tipo svg sejam adicionadas no documento. 

* Página do pacote: https://ctan.org/pkg/svg
* Manual do pacote: http://mirrors.ctan.org/graphics/svg/doc/svg.pdf

> [!NOTE]
> Uma vez configurado, não é necessário realizar ajustes para a sua utilização. Essa ajuste já virá configurado por padrão.

> [!NOTE]
> No pacote graphicx, foi configurado os diretórios onde são esperados que sejam encontrados as imagens, e com isso, ao utilizar a imagem, basta colocar o nome do arquivo. Também não é necessário informar a extensão arquivo. Essa ajuste já virá configurado por padrão para os diretórios figuras e figuras/template.

> [!IMPORTANT]
> O pacote executa o trabalho em duas etapas, primeiro ele cria um arquivo pdf, a partir do svg informado. Para isso é necessário ter o software inskscape instalado, e que possa ser utilizado por linha de comando. E ao final esse pdf é o que na prática será adicionado ao documento.

# Motivo da utilização
Os principais motivos da utilização é ter a possibilidade de utilizar arquivos vetoriais, que terão uma saída de alta qualidade.

# Onde foi utilizado no template
A configuração foi feita no arquivo inicial de configurações: [`config/configuracao.tex`](../blob/master/config/configuracoes.tex) e não precisa realizar configurações no texto. Um exemplo de uso pode ser encontrado em [`1-pre-textuais/capa.tex`](../blob/master/1-pre-textuais/capa.tex).

# Utilização básica

## Durante a sua configuração

```tex
\usepackage{svg}   
```

## Um exemplo de uso
```tex
\includesvg[width=1\textwidth]{logo_capa}
```