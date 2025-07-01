# Informações importantes
Pacote tem por objetivo disponibilizar recursos relacionados com fórmulas matemáticas para o documento.

* Página do pacote: https://ctan.org/pkg/amsmath
* Manual do pacote: http://mirrors.ctan.org/macros/latex/required/amsmath/amsldoc.pdf

> [!NOTE]
> Uma vez configurado, não é necessário realizar outros ajustes para utilizar. Essa ajuste já virá configurado por padrão.

# Motivo da utilização
Os principais motivos da utilização é permitir a citação de formulas matemáticas através do comando \eqref.

# Onde foi utilizado no template
A configuração foi feita no arquivo inicial de configurações: [`config/configuracao.tex`](../blob/master/config/configuracoes.tex) e não precisa realizar configurações no texto. Alguns exemplos de utilização podem ser vistos seção de experimentos : [`2-textos/experimentos .tex`](../blob/master/2-textos/experimentos .tex) e na seção de resultados : [`2-textos/resultados.tex`](../blob/master/2-textos/resultados.tex).

# Utilização básica

## Declaração do pacote
```tex
\usepackage{amsmath}   
```

## Exemplo de utilização
```tex

% Exemplo de utilização, com o comando \eqref

\section{Exemplo de Section do experimento}

\begin{equation} 
DP = (T_p - T_s) / T_s * 100
\label{eq:diferenca_percentual}
\end{equation}

A equação \eqref{eq:diferenca_percentual} apresentada em a diferença percentual entre o tempo serial e o tempo paralelo de execução. 
```

