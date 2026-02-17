# Formatações

Foram utilizados comandos nativos e diversos pacotes para formatar o modelo da forma mais simples e sem utilizar macros complicadas. Seguem os principais comandos e pacotes utilizados para atender os padrões no manual, e para de uso comum em documentos LaTeX, bem como detalhamento de suas utilizações no modelo.

## Formatações utilizando comandos nativos para atender o manual do SIBI

* [[Informação das Fontes nas tabelas|Fontes-nas-tabelas]]
* [[Configurações dos níveis do sumário|Níveis-sumario]]
* [[Removendo a capa e a ficha catalográfica da contagem do sumário|Contagem-do-sumário]]

## Formatações feitas com pacotes para atender o manual do SIBI

Pacotes que foram utilizados para atender alguma norma do manual

* [[chngcntr|pacote-chngcntr]]: Ajusta contagem das Figuras, Tabelas e Equações
* [[copyrightbox|pacote-copyrightbox]]: Adiciona as fontes das imagens
* [[fancyhdr|pacote-fancyhdr]]: Move a paginação para a parte superior direita
* [[geometry|pacote-geometry]]: Usado para definir as margens do documento
* [[pdfpages|pacote-pdfpages]]: Usado para incluir paginas pdf no documento (ficha catalográfica, anexos e apêndices)
* [[setspace|pacote-setspace]]: Usado para definir espaçamento entre linhas no texto
* [[titletoc|pacote-titletoc]]: Pacote para formatar sumário, lista de figuras e tabelas
* [[titlesec|pacote-titlesec]]: Pacote para formatar os títulos e seções no texto
* [[hyphenat|pacote-hyphenat]]: Pacote para evitar a hifenização (separação de sílabas) nas quebras de linhas.
* [[ragged2e|pacote-ragged2e]]: Pacote para usar alinhamento justificado em textos.
* [[citation-style-language|Pacote-citation-style-language]]: Pacote para formatar as citações e referência bibliográficas no estilo IBICT
* [[imakeidk|Pacote-imakeidx]]: Pacote para criar o indice do texto (opcional)
* [[indent|Pacote-indent]]: Pacote para padronizar o comportamento da indentação no texto.
* [[caption|Pacote-caption]]: Pacote para padronizar os títulos das figuras e tabelas conforme ABNT.

## Pacotes básicos do LaTeX (utilizados na maioria dos textos)

Pacotes de uso genérico, que são comumente utilizados em documentos LaTeX

* [[babel|pacote-babel]]: Usado por diversos pacotes para tradução de termos
* [[xcolor|pacote-xcolor]]: Define nomenclaturas de cores que podem ser utilizadas em diversos pacotes
* [[microtype|pacote-microtype]]: Usado na melhoria de justificação (alinhamento) de texto
* [[float|pacote-float]]: Necessario para posicionar as figuras e tabelas de forma flutuante
* [[graphicx|pacote-graphicx]]: Permite adicionar figuras nos formato gif, jpeg, pdf, entre outros
* [[opensans|pacote-opensans]]: Pacote da fonte utilizada no texto
* [[url|pacote-url]]: Usado para formatar URLs no texto
* [[enumitem|pacote-enumitem]]: Permite alterar a formatação das listas enumeradas 
* [[amsmath|pacote-amsmath]]: Usado nas referencias de equações, através do comando \eqref
* [[hyperref|pacote-hyperref]]: Criar links internos no documento
* [[longtable|pacote-longtable]]: Criar tabelas que se adaptam com quebras de página