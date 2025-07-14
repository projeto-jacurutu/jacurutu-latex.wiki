# Informações importantes
Pacote tem por objetivo utilizar a linguagem de formatações de referencias bibliográficas "Citation Style Language - CSL" em um Documento LaTeX. O Padrão esta definido em https://citationstyles.org e possui um grande repositório, coma mais de 10.000 estilos, mantidos pela comunidade Zotero, em: https://www.zotero.org/styles 

* Página do pacote: https://ctan.org/pkg/citation-style-language
* Manual do pacote: http://mirrors.ctan.org/biblio/citation-style-language/citation-style-language-doc.pdf

> [!NOTE]
> Uma vez configurado, não é necessário realizar ajustes no texto. Essa ajuste já virá configurado por padrão

> [!IMPORTANT]
> Para utilizar esse pacote é necessário gerar o PDF do documento através da ferramenta LuaTeX ao invés de utilizar o PdfTeX. Essa configuração pode ser feita tanto em uma distribuição LaTeX local (como a TexLive), quanto no Overleaf.

> [!CAUTION]
> O pacote CSL é muito restritivo quanto ao formato das entradas de bibliografia feitos no arquivo bib. Caso o pacote não consiga resolver um erro, ele não inmprime as referencias bibliograficas do documento. É preciso identificar qual a(s) entrada(s) com problema(s) e realizar a correção, para que a impressão das referências volte a funcionar.

> [!IMPORTANT]
> A pedido da equipe da biblioteca do NCE, foi utilizado o estilo Instituto Brasileiro de Informação em Ciência e Tecnologia  - ABNT (autoria completa), mantido pelo IBICT e seu estilo esta disponível em [Instituto Brasileiro de Informação em Ciência e Tecnologia - ABNT (autoria completa)](https://www.zotero.org/styles?q=id%3Ainstituto-brasileiro-de-informacao-em-ciencia-e-tecnologia-abnt). Esse possui uma formatação unificada para os diversos tipos de documentos, e está dentro das normas ABNT de referências bibliográficas.

> [!IMPORTANT]
> O estilo utilizado precisou ser adicionado no template. Ele está sendo mantido na pasta de elementos pós-textuais em: [`3-pos-textuais/3-pos-textuais/instituto-brasileiro-de-informacao-em-ciencia-e-tecnologia-abnt.csl`](../blob/master/3-pos-textuais/3-pos-textuais/instituto-brasileiro-de-informacao-em-ciencia-e-tecnologia-abnt.csl), e se for necessário atualizar a sua versão, será necessário baixar uma nova definição no repositório do Zotero. Ele está sendo mantido na mesma pasta dos elementos e documentos relacionados com as referências bibliográficas

# Motivo da utilização
Os estilos em CSL estão mais atualizados e permitem uma atualização simplificado para etilos de citação e referências bibliográficas.

# Seção atendida do manual
* Seção 3.2.3.1 - Referências, do Manual (Edição 8), página 29
* Todo o Capítulo 4 - REGRAS GERAIS DE APRESENTAÇÃO DAS CITAÇÕES E DAS REFERÊNCIAS, (Edição 8), página 32

# Onde foi utilizado no template
A configuração foi feita no arquivo inicial de configurações: [`config/configuracao.tex`](../blob/master/config/configuracoes.tex) .

# Utilização básica

Declaração do pacote e configuração do arquivo de referências em [`config/configuracao.tex`](../blob/master/config/configuracoes.tex)

```tex
\usepackage[style=3-pos-textuais/instituto-brasileiro-de-informacao-em-ciencia-e-tecnologia-abnt]{citation-style-language}
\addbibresource{3-pos-textuais/referencias_bibliograficas.bib}
```