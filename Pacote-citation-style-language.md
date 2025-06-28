# Informações importantes
Pacote tem por objetivo utilizar a linguagem de formatações de referencias bibliográficas "Citation Style Language - CSL" em um Documento LaTeX. O Padrão esta definido em https://citationstyles.org e possui um grande repositório, coma mais de 10.000 estilos, mantidos pela comunidade Zotero, em: https://www.zotero.org/styles 

* Página do pacote: https://ctan.org/pkg/citation-style-language
* Manual do pacote: http://mirrors.ctan.org/biblio/citation-style-language/citation-style-language-doc.pdf

> [!NOTE]
> Uma vez configurado, não é necessário realizar ajustes no texto. Essa ajuste já virá configurado por padrão

> [!IMPORTANT]
> A pedido da equipe da biblioteca do NCE, foi utilizado o estilo Instituto Brasileiro de Informação em Ciência e Tecnologia  - ABNT (autoria completa), mantido pelo IBICT e seu estilo esta disponível em [Instituto Brasileiro de Informação em Ciência e Tecnologia - ABNT (autoria completa)](https://www.zotero.org/styles?q=id%3Ainstituto-brasileiro-de-informacao-em-ciencia-e-tecnologia-abnt). 

> [!NOTE]
> Esse possui uma formatação unificada para os diversos tipos de documentos, e está dentro das normas ABNT de referências bibliográficas.

> [!IMPORTANT]
> O estilo utilizado precisou ser adicionado no template. Ele está sendo mantido na pasta de elementos pós-textuais em: [`3-pos-textuais/3-pos-textuais/instituto-brasileiro-de-informacao-em-ciencia-e-tecnologia-abnt.csl`](../blob/master/3-pos-textuais/3-pos-textuais/instituto-brasileiro-de-informacao-em-ciencia-e-tecnologia-abnt.csl), e se for necessário atualizar a sua versão, será necessário baixar uma nova definição no repositório do Zotero. Ele está sendo mantido na mesma pasta dos elementos e documentos relacionados com as referências bibliográficas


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