# Informações importantes
Pacote tem por objetivo substituir o caractere de dois ponmtos ":" pelo caractere de travessão curto "&ndash;" "&mdash;" "&ldash;" nos títulos das figuras e tabelas do documento.

* Página do pacote: https://ctan.org/pkg/caption
* Documentação do pacote: https://mirrors.ctan.org/macros/latex/contrib/caption/caption.pdf

> [!NOTE]
> Uma vez configurado, não é necessário realizar ajustes no texto. Essa ajuste já virá configurado por padrão

# Motivo da utilização
Os principais motivos da utilização do pacote foi para ajustar o separador padrão dos títulos das figuras e tabelas no LaTeX. O separador padrão é o caractere de dois pontos ":" e a norma ABNT sugere que o separador seja um caractere de travessão. Para isso foi usado o pacote Caption, que já tinha um comando específico para definir qual o caractere utilizado como separador.

# Onde foi utilizado no modelo
A configuração foi feita no arquivo inicial de configurações: [`config/configuracao.tex`](../blob/master/config/configuracoes.tex) e não precisa realizar configurações no texto.

# Utilização básica

```tex
\usepackage{caption}
\captionsetup[table]{labelsep=endash}
\captionsetup[figure]{labelsep=endash} 
```