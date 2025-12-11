# Informações importantes
Pacote é uma extensão do pacote color, e tem por objetivo prover cores para textos, desenhos e etc. Outros pacotes LaTeX se apoiam em seus padrões e constantes para também prover recursos de cores (como por exemplo o hyperref).

* Página do pacote: https://ctan.org/pkg/xcolor
* Manual do pacote: http://mirrors.ctan.org/macros/latex/contrib/xcolor/xcolor.pdf

> [!NOTE]
> Uma vez configurado, não é necessário realizar ajustes no texto. Essa ajuste já virá configurado por padrão

# Motivo da utilização
Os principais motivos da utilização é disponibilizar constantes de cores para serem utilizados no documento. No modelo, foi utilizado o comando `\rowcolor{gray!10}` para definir cor de fundo da linha de cabeçalho de tabelas.

# Onde foi utilizado no modelo
A configuração foi feita no arquivo inicial de configurações: [`config/configuracao.tex`](../blob/master/config/configuracoes.tex) e não precisa realizar configurações no texto. Um exemplo de uso pode ser encontrado em [`2-textos/referencial_teorico.tex`](../blob/master/2-textos/referencial_teorico.tex) no comando `\rowcolor{gray!10}`.


# Utilização básica

## Declaração do pacote
```tex
\usepackage{xcolor}
```

## Configuração do formato do link
```tex
\begin{table}[H]
	\caption{Exemplo de tabela.}
	\begin{center}
		\begin{tabular}{|p{0.1\linewidth}|p{0.4\linewidth}|p{0.4\linewidth}|}
			\hline
			\rowcolor{gray!10} Coluna1 & Coluna2 \\
			\hline
			valor 1 & valor 2 \\
			valor 3 & valor 4 \\
			\hline
			\multicolumn{3}{l}{Fonte: O Autor (2025)
		\end{tabular}
		\label{tab:tab_exemplo}
	\end{center}
\end{table}
```