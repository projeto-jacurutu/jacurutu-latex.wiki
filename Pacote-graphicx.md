# Informações importantes
Pacote tem por objetivo adicionar mais recursos para o o pacote graphic. É possível inserir arquivos eps e pdf como imagens.

* Página do pacote: https://ctan.org/graphicx
* Manual do pacote: http://mirrors.ctan.org/macros/latex/required/graphics/grfguide.pdf

> [!NOTE]
> Uma vez configurado, não é necessário realizar ajustes para a sua utilização. Essa ajuste já virá configurado por padrão.

> [!NOTE]
> Também foi configurado os diretórios onde são esperados que sejam encontrados as imagens, e com isso, ao utilizar a imagem, basta colocar o nome do arquivo. Também não é necessário informar a extensão arquivo. Essa ajuste já virá configurado por padrão para os diretórios figuras e figuras/template. Essa configuração também afeta o  [Pacote-svg](Pacote svg)

# Motivo da utilização
Para permitir melhores recursos para o comando /includgraphics.

# Onde foi utilizado no template
A configuração foi feita no arquivo inicial de configurações: [`config/configuracao.tex`](../blob/master/config/configuracoes.tex) e em todas as imagens do template. Exemplos podes ser vistos em [`2-textos/introducao.tex`](../blob/master/2-textos/introducao.tex) e em [`2-textos/metodologia.tex`](../blob/master/2-textos/metodologia.tex)

# Utilização básica

Declaração do pacote e configuração dos diretórios que serão lidos automaticamente

```tex
\usepackage{graphicx}		            % Inclusão de gráficos, pdfs
\graphicspath{{figuras/}{figuras/template}}
```

Exemplo de utilização

```tex
\includegraphics[width=0.7\linewidth]{mlapplications}
```