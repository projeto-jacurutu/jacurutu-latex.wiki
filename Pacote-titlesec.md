# Informações importantes
Pacote tem por objetivo alterar a formatação dos títulos dos capítulos, seções, subseções e demais níveis do documento no corpo do documento.

* Página do pacote: https://ctan.org/pkg/titlesec
* Manual do pacote: http://mirrors.ctan.org/macros/latex/contrib/titlesec/titlesec.pdf

> [!NOTE]
> Uma vez configurado, não é necessário realizar ajustes no texto. Essa ajuste já virá configurado por padrão

> [!NOTE]
> Os títulos dos diversos níveis do documento devem seguir a mesma formatação utilizada no sumário

> [!IMPORTANT]
> Foi feita uma alteração sobre a formatação dos níveis 4 e 5, para ficar da mesma forma que o sumário, a pedido da equipe de biblioteca do NCE, e com isso ficou um pouco diferente na estabelecida no manual. A solicitação foi para tratar a partir do nível 4, como um texto simples sem negrito e nem itálico

# Motivo da utilização
Realizar ajustes relacionado com a formatação do alterar a formatação dos capítulos, seções, subseções e demais níveis do documento no corpo do documento.

# Seção atendida do manual
* Seção 3.2.1.1.5 - Sumário, do Manual (Edição 8), página 25
* Exemplo do próprio Manual (Edição 8), página 7

# Onde foi utilizado no template
A configuração foi feita no arquivo inicial de configurações: [`config/configuracao.tex`](../blob/master/config/configuracoes.tex) .

# Utilização básica

Declaração do pacote e configuração das listas de Figuras e de Tabelas em [`config/configuracao.tex`](../blob/master/config/configuracoes.tex)

```tex
\usepackage{titlesec}

\titlespacing{\chapter}
  {0pt}   % Espaço à esquerda
  {-17pt}   % Espaço acima do título do capítulo (é aqui que se reduz)
  {15pt}  % Espaço abaixo do título do capítulo

\titleformat{\chapter}[hang] % shape
{\normalsize\bfseries\uppercase} % format
{\thechapter}
{10pt}
{}

\titleformat{\section}[hang] % shape
{\normalsize\normalfont\uppercase} % format
{\thesection}
{10pt}
{}

\titleformat{\subsection}[hang] % shape
{\normalsize\bfseries} % format
{\thesubsection}
{10pt}
{}

\titleformat{\subsubsection}[hang] % shape
{\normalfont\normalsize} % format
{\thesubsubsection}
{10pt}
{}

\titleformat{\paragraph}[hang] % shape
{\normalfont\normalsize} % format
{\theparagraph}
{10pt}
{}

\titleformat{\subparagraph}[hang] % shape
{\normalfont\normalsize} % format
{\thesubparagraph}
{}
{}
```