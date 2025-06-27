# Informações importantes
Pacote tem por objetivo alterar a formatação do sumário, lista de figuras e lista de tabelas do documento.
* Página do pacote: https://ctan.org/pkg/titletoc
* Manual do pacote: http://mirrors.ctan.org/macros/latex/contrib/titlesec/titlesec.pdf

> [!NOTE]
> Uma vez configurado, não é necessário realizar ajustes no texto. Essa ajuste já virá configurado por padrão

> [!IMPORTANT]
> Foi feita uma alteração sobre a formatação dos níveis 4 e 5 do sumário, a pedido da equipe de biblioteca do NCE, e com isso ficou um pouco diferente na estabelecida no manual. A solicitação foi para tratar a partir do nível 4, como um texto simples sem negritou e nem itálico

# Motivo da utilização
O objetivo do uso desse pacote é permitir realizar ajustes relacionado com a formatação do sumário, saída do comando `\tableofcontents`.

# Seção atendida do manual
* Seção 3.2.1.1.5 - Sumário, do Manual (Edição 8), página 25
* Exemplo do próprio Manual (Edição 8), página 7

# Onde foi utilizado no template
A configuração foi feita no arquivo inicial de configurações: [`config/configuracao.tex`](../blob/master/config/configuracoes.tex) e no próprio arquivo [`1-pre-textuais/sumario.tex`](../blob/master/1-pre-textuais/sumario) e não precisa realizar configurações extras no texto.

# Utilização básica

Declaração do pacote e configuração das listas de Figuras e de Tabelas em [`config/configuracao.tex`](../blob/master/config/configuracoes.tex)

```tex
\usepackage{titletoc} % Pacote para formatar sumário, lista de figuras e tabelas

%a configuração só funciona se for antes do documentclass

%Lista de Figuras
\titlecontents{figure}[0pt]
{}
{\figurename\ \thecontentslabel\ - }
{}
{\titlerule*[0.4pc]{.}\contentspage}
[\addvspace{5pt}]

%Lista de Tabelas
\titlecontents{table}[0pt]
{}
{\tablename\ \thecontentslabel\ - }
{ }
{\titlerule*[0.4pc]{.}\contentspage}
[\addvspace{5pt}]
```

Configuração do sumário foi feita no próprio arquivo do sumário, em  [`1-pre-textuais/sumario.tex`](../blob/master/1-pre-textuais/sumario)

```tex
% titletoc - Configuração da formatação dos títulos (em seus vários níveis) no sumário. 
% A formatação desses mesmos títulos dentro do texto, precisa ser feito antes do begin{document} e ficou no arquivo: config/configuracoes.tex
\titlecontents{chapter}[12pt]
  {\normalfont\normalsize\bfseries}
  {\contentslabel{12pt}\uppercase} % removido \MakeUppercase
  {}
  {\titlerule*[0.4pc]{.}\contentspage} % aqui sim!

\titlecontents{section}[20pt]
  {\normalfont\normalsize}
  {\contentslabel{20pt}\uppercase}
  {}
  {\titlerule*[0.4pc]{.}\contentspage}

\titlecontents{subsection}[32pt]
  {\normalfont\normalsize\bfseries}
  {\contentslabel{32pt}}
  {}
  {\titlerule*[0.4pc]{.}\contentspage}

\titlecontents{subsubsection}[38pt]
  {\normalfont\normalsize}
  {\contentslabel{38pt}}
  {}
  {\titlerule*[0.4pc]{.}\contentspage}

\titlecontents{paragraph}[46pt]
  {\normalfont\normalsize}
  {\contentslabel{46pt}}
  {}
  {\titlerule*[0.4pc]{.}\contentspage}
```