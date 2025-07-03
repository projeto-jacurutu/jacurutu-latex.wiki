# Informações importantes
Pacote tem por objetivo realizar uma configuração mais flexível do posicionamento de imagens e tabelas, incluindo o argumento H.

* Página do pacote: https://ctan.org/float
* Manual do pacote: http://mirrors.ctan.org/macros/latex/contrib/float/float.pdf

> [!NOTE]
> Uma vez configurado, não é necessário realizar ajustes para a sua utilização. Essa ajuste já virá configurado por padrão.

# Motivo da utilização
Para permitir melhores recursos de posicionamento no documento.

# Onde foi utilizado no template
A configuração foi feita no arquivo inicial de configurações: [`config/configuracao.tex`](../blob/master/config/configuracoes.tex) e em todas as imagens do template. Exemplos podes ser vistos em [`2-textos/introducao.tex`](../blob/master/2-textos/introducao.tex) e em [`2-textos/metodologia.tex`](../blob/master/2-textos/metodologia.tex)

# Utilização básica

Declaração do pacote

```tex
\usepackage{float}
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