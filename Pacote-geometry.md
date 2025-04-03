# Informações importantes
* Página do pacote: https://ctan.org/pkg/geometry
* Manual do pacote: http://mirrors.ctan.org/macros/latex/contrib/geometry/geometry.pdf

> [!NOTE]
> Uma vez configurado, não é necessário realizar ajustes no texto. Essa ajuste já virá configurado por padrão

# Motivo da utilização
O _document class_ **report** não possui as margens solicitadas pelo manual da padrões de trabalhos acadêmicos da SIBI da UFRJ. Esse pacote permite com facilidade a adequação para esse padrão.

# Seção atendida do manual
* Seção 2.10 - ILUSTRAÇÕES, do Manual (Edição 8), página 19

# Onde foi utilizado no template
A configuração foi feita no arquivo inicial de configurações: [`config/configuracao.tex`](../blob/master/config/configuracoes.tex) e não precisa realizar configurações extras no texto.

# Utilização básica

```tex
\usepackage[top=3cm,
            bottom=2cm,
            left=3cm,
            right=2cm]{geometry}
```