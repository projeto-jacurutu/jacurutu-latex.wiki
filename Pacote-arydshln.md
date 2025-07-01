# Informações importantes
Pacote tem por objetivo melhorar a apresentação de tabelas no LaTeX, adicionando a possibilidade de adicionar linhas pontilhadas.

* Página do pacote: https://ctan.org/pkg/arydshln
* Manual do pacote: http://mirrors.ctan.org/macros/latex/contrib/arydshln/arydshln-man.pdf

> [!NOTE]
> Uma vez configurado, não é necessário realizar outros ajustes para utilizar. Essa ajuste já virá configurado por padrão.

# Motivo da utilização
Os principais motivos da utilização é melhorar a apresentação de tabelas, adicionando a possibilidade de adicionar linhas pontilhadas.

# Onde foi utilizado no template
A configuração foi feita no arquivo inicial de configurações: [`config/configuracao.tex`](../blob/master/config/configuracoes.tex) e não precisa realizar configurações no texto. Um exemplo de utilização pode ser visto na tabela, na seção de resultados, : [`2-textos/resultados.tex`](../blob/master/2-textos/resultados.tex).

# Utilização básica

## Declaração do pacote
```tex
\usepackage{arydshln}   
```

## Exemplo de utilização
```tex

% Exemplo de utilização, com os comandos \cdashline

\begin{table}
\caption{Exemplo de tabela complexa e rotacionada}
\fontsize{10pt}{13pt}\selectfont
\begin{tabular}{lcccccc}
\toprule
Dataset                       & Tipo processamento  & Tempo Treinamento (s) &   Tempo Predict1 (s)   &    Tempo Predict2 (s)  &  Acurácia1    &  Acurácia2    \\
\midrule
Nome Dataset1                 & Serial              &     2.03 (0.06)       &  0.0287 (0.005281)     & 0.0237 (0.000715)      &  94.24 (1.41) & 94.71 (1.24)  \\
\cdashline{2-7}[1pt/1pt]
                              & CPU Multi-thread    &     2.44 (0.06)       &  0.0272 (0.000206)     & 0.0240 (0.000617)      &  93.22 (0.91) & 93.93 (1.17)  \\
\cdashline{2-7}[1pt/1pt]
                              & GPU                 &     3.00 (0.13)       &  0.0279 (0.000537)     & 0.0244 (0.000725)      &  93.31 (1.64) & 94.22 (1.43)  \\
\bottomrule
\multicolumn{7}{l}{Fonte: O autor (2025)}
\end{tabular}
\label{tab:resultados}
\end{table}
```

