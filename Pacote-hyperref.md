# Informações importantes
Pacote tem por objetivo disponibilizar os links internos entre itens do LaTeX, como Sumário, Lista de Figuras e de Tabelas, Equações, bem como referencias bibliográficas.

* Página do pacote: https://ctan.org/pkg/hyperref
* Manual do pacote: http://mirrors.ctan.org/macros/latex/contrib/hyperref/doc/hyperref-doc.pdf

> [!NOTE]
> Uma vez configurado, não é necessário realizar outros ajustes para utilizar. Essa ajuste já virá configurado por padrão.

> [!NOTE]
> No templafe foi definido que os hiperlinks não apresentarão formatações extras (como sublinhados, bordas ou cores diferenciadas). A única diferenciação do link pode ser vista no pdf gerado, ao passar o mouse sobre o link, mas isso não aparece em impressões.

# Motivo da utilização
Habilitar os links internos, entre os diversos tipos de item no documento, para facilitar a navegação durante sua utilização em formato digital .

# Onde foi utilizado no template
A configuração foi feita no arquivo inicial de configurações: [`config/configuracao.tex`](../blob/master/config/configuracoes.tex) e não precisa realizar configurações no texto. 

# Utilização básica

## Declaração do pacote
```tex
\usepackage{hyperref}
```

## Configuração do formato do link
```tex
\makeatletter
\hypersetup{
    pdftitle={\@title},
    pdfpagemode=FullScreen,
    colorlinks=true,      % Ativa a coloração dos links
    linkcolor=black,     % Cor dos links internos
    citecolor=black,     % Cor das citações
    urlcolor=black       % Cor dos links de URL
}
\makeatother
```

> [!IMPORTANT]
> Durante a configuração da formatação do link, foi utilizada uma funcionalidade do pacote hyperref, que permite definir um título para o documenmto pdf gerado. Nessa configuração, foram utilizados os comandos \makeatletter e \makeatother, que definem um trecho da LaTeX, onde é possível utilizar variáveis. E nesse caso, foi utilizada a variável @title, que replica o nome do trabalho para o nome do arquivo pdf que será gerado. A variável @title é definida no arquivo de configuração de informações gerais do texto, em: [`config/informacoes_gerais.tex`](../blob/master/config/informacoes_gerais.tex)

