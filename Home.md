Bem vindos a wiki do projeto template-dissertacao-ppgi-ufrj!

# Pacotes utilizados
* [[copyrightbox|pacote-copyrightbox]]: Adiciona as fontes das imagens
* [[babel|pacote-babel]]:
* [[geometry|pacote-geometry]]:
* [[fontenc|pacote-fontenc]]:
* [[inputenc|pacote-inputenc]]: Define o encode utilizado no documento
* [opensans[|pacote-opensans]]: Pacote da fonte utilizada no texto
* [[graphicx|pacote-graphicx]]: Permite adicionar figuras nos formato gif, jpeg, entre outros
* [[svg|pacote-svg]]: Permite adicionar figuras no formato svg
* [[|pacote-]]: 
* [[|pacote-]]: 
* [[|pacote-]]: 
* [[|pacote-]]: 
* [[|pacote-]]: 
* [[|pacote-]]: 
* [[|pacote-]]: 
* [[|pacote-]]: 
* [[|pacote-]]: 
* [[|pacote-]]: 




\usepackage[T1]{fontenc}		% Selecao de codigos de fonte.
\usepackage{lscape} % permite colocar um conteudo em formato paisagem (rotacionar)
\usepackage{adjustbox}
\usepackage{color}
\usepackage{microtype} 			% para melhorias de justificação
\usepackage[indentfirst=false]{quoting} % Usado para citação
\usepackage{setspace} % define o espacamento entre linhas do texto e de partes especificas
\usepackage{url} %Usado para formatar URLs no texto
\usepackage{enumitem} % Permite alterar o formato das listas enumeradas 
\usepackage{booktabs} % Usado para personalizar elementos em tabelas, como \toprule e \midrule
\usepackage{arydshln} % Usado para personalizar elementos em tabelas, como \cdashline
\usepackage{amsmath} % Usado nas referencias de equações, através do comando \eqref
\usepackage{tocloft} % Pacote para formatar sumário, lista de figuras e tabelas
\usepackage{float} % Necessario para posicionar as figuras e tabelas de forma flutuante


%%%%% Configurações de links das referencias internas e externos - INICIO  %%%%%%%%%%%%%%%%%%%%%%%%
\usepackage{hyperref} % Cria os links das referencias internas e para links externos tb
\makeatletter
\hypersetup{
    pdftitle={\@title},
    pdfpagemode=FullScreen,
}
\makeatother
%%%%% Configurações de links das referencias internas e externos - FIM  %%%%%%%%%%%%%%%%%%%%%%%%



%%%%% Redefinindo localização da paginação - INICIO %%%%%%%%%%%%%%%%%%%%%%%%
\usepackage{fancyhdr} % Pacote utilizado para alterar a posicao da paginação