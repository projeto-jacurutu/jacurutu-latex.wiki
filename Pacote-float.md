# Informações importantes
Pacote tem por objetivo realizar uma configuração mais flexível do posicionamento de imagens e tabelas, incluindo o argumento H.

* Página do pacote: https://ctan.org/float
* Manual do pacote: http://mirrors.ctan.org/macros/latex/contrib/float/float.pdf

> [!NOTE]
> Uma vez configurado, não é necessário realizar ajustes para a sua utilização. Essa ajuste já virá configurado por padrão.

# Motivo da utilização
Para permitir melhores recursos de posicionamento no documento. Realizar configurações sobre elementos flutuantes, na tentativa de evitar que um elemento fique sozinho em uma página.

# Onde foi utilizado no modelo
A configuração foi feita no arquivo inicial de configurações: [`config/configuracao.tex`](../blob/master/config/configuracoes.tex) e em todas as imagens do modelo. Exemplos podes ser vistos em [`2-textos/introducao.tex`](../blob/master/2-textos/introducao.tex) e em [`2-textos/metodologia.tex`](../blob/master/2-textos/metodologia.tex)

# Utilização básica

Declaração do pacote

```tex
\usepackage{float}

%%%%% Configurações de flutuantes - INICIO %%%%%%%%%%%%%%%%%%%%%%%%
% Não permite que elementos flutuantes (figuras, tabelas, etc.) fiquem em páginas sem texto, quando há espaço
\renewcommand{\topfraction}{0.95}
\renewcommand{\bottomfraction}{0.95}
\renewcommand{\textfraction}{0.05}
\renewcommand{\floatpagefraction}{0.9}
\setcounter{topnumber}{5}
\setcounter{bottomnumber}{5}
\setcounter{totalnumber}{10}
%%%%% Configurações de flutuantes - FIM %%%%%%%%%%%%%%%%%%%%%%%%
```

Exemplo de utilização

```tex
\begin{figure}[ht]
    \centering
    \caption{Processo iterativo usado no desenvolvimento}
    \copyrightbox[b]
  		{\includegraphics[width=0.4\linewidth]{metodologia}}
        {Fonte: O autor (2025)}
    \label{fig:metodologia}
\end{figure}
```