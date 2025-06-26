# Informações importantes
Pacote tem por objetivo alterar a formatação do sumário, lista de figuras e lista de tabelas do documento.
* Página do pacote: https://ctan.org/pkg/tocloft
* Manual do pacote: http://mirrors.ctan.org/macros/latex/contrib/tocloft/tocloft.pdf

> [!NOTE]
> Uma vez configurado, não é necessário realizar ajustes no texto. Essa ajuste já virá configurado por padrão

> [!IMPORTANT]
> Foi feita uma alteração sobre a formatação dos níveis 4 e 5 do sumário, a pedido da equipe de biblioteca do NCE, e com isso ficou um popuco diferente na estabelecida no manual. A solicitação foi para tratar a partir do nível 4, como um texto simples sem negritou e nem itálico

# Motivo da utilização
O objetivo do uso desse pacote é permitir realizar ajustes relacionado com a formatação do sumário, saída do comando `\tableofcontents`.

# Seção atendida do manual
* Seção 3.2.1.1.5 - Sumário, do Manual (Edição 8), página 25
* Exemplo do próprio Manual (Edição 8), página 7

# Onde foi utilizado no template
A configuração foi feita no arquivo inicial de configurações: [`config/configuracao.tex`](../blob/master/config/configuracoes.tex) e não precisa realizar configurações extras no texto.

# Utilização básica

Declaração do pacote
```tex
\usepackage{titletoc} % Pacote para formatar sumário, lista de figuras e tabelas
```

Configuração da lista de figuras e de tabelas
```tex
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