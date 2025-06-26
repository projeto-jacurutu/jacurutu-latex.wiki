# Informações importantes
Pacote tem por objetivo alterar o comportamento dos contadores de elementos do documento, como a lista de figuras e de tabelas e euqções dos documentos.

* Página do pacote: https://ctan.org/pkg/chngcntr
* Manual do pacote: https://br.mirrors.cicku.me/ctan/macros/latex/contrib/chngcntr/chngcntr.pdf

> [!NOTE]
> Uma vez configurado, não é necessário realizar ajustes no texto. Essa ajuste já virá configurado por padrão

> [!NOTE]
> Apesar do pacote estar descontinuado, ele atende a demanda do template


# Motivo da utilização
O _document class_ **report** tem dois comportamentos que não são desejados com relação a contagem das Figuras, Tabelas e Equações. Ele adiciona a informação de capítulo na contagem, e reinicia contagem para cada capítulo. Para atender as padronizações  de contagem das figuras e tabelas do manual de publicações da SIBI, a contagem precisa ser sequencial, não pode apresentar a informação do capítulo e não pode ser influenciada pela mudança do capítulo.

# Seção atendida do manual
* Seção 2.10 - ILUSTRAÇÕES, do Manual (Edição 8), página 19
* Seção 2.11 - TABELAS, QUADROS E FIGURAS, do Manual (Edição 8), página 20
* Seção 3.2.1.2.5 - Lista de ilustrações, do Manual (Edição 8), página 27
* Seção 3.2.1.2.6 - Lista de tabelas, do Manual (Edição 8), página 27

# Onde foi utilizado no template
A configuração foi feita no arquivo inicial de configurações: [`config/configuracao.tex`](../blob/master/config/configuracoes.tex) e não precisa realizar configurações no texto.

# Utilização básica

```tex
\usepackage{chngcntr} % Permite modificar a numeração dos contadores

% Comando remove a reinicialização da numeração de cada contador, para cada capítulo
\counterwithout{equation}{chapter}
\counterwithout{figure}{chapter}
\counterwithout{table}{chapter}
```