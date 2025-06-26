# Informações importantes
Pacote tem por objetivo alterar configurações de cabeçalho (headers) e ropdapé (footer) dos documentos.

* Página do pacote: https://ctan.org/pkg/fancyhdr
* Manual do pacote: http://mirrors.ctan.org/macros/latex/contrib/fancyhdr/fancyhdr.pdf

> [!NOTE]
> Uma vez configurado, não é necessário realizar ajustes no texto. Essa ajuste já virá configurado por padrão

# Motivo da utilização
Alterar o posicionamento padrão da numeração das páginas, da parte inferior (rodapé / footer), para a parte superior direita (cabeçalho / header).

# Seção atendida do manual
* Seção 2.7 PAGINAÇÃO, do Manual (Edição 8), página 18

# Onde foi utilizado no template
A configuração foi feita no arquivo inicial de configurações: [`config/configuracao.tex`](../blob/master/config/configuracoes.tex) e não precisa realizar configurações no texto.

# Utilização básica

```tex
\usepackage{fancyhdr} % Pacote utilizado para alterar a posicao da paginação

\pagestyle{fancy}
\fancyhf{} % Limpa todos os cabeçalhos e rodapés padrão
\fancyhead[R]{\thepage} % Coloca o número da página no canto superior direito
\renewcommand{\headrulewidth}{0pt} % Remove a linha do cabeçalho (opcional)
\fancypagestyle{plain}{
    \fancyhf{} % Limpa cabeçalhos e rodapés
    \fancyhead[R]{\thepage} % Número da página no canto superior direito
    \renewcommand{\headrulewidth}{0pt} % Remove a linha do cabeçalho
}
```