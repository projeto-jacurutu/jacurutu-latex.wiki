# Informações importantes
Pacote tem por objetivo permitir tabelas preparadas para quebra de página.

* Página do pacote: https://ctan.org/pkg/longtable
* Manual do pacote: https://mirrors.ctan.org/macros/latex/required/tools/longtable.pdf

> [!NOTE]
> Uma vez configurado, não é necessário realizar ajustes para a sua utilização. Essa ajuste já virá configurado por padrão.

# Motivo da utilização
Para permitir melhores adaptação das tabelas com tamanho mair que uma página.

# Onde foi utilizado no modelo
A configuração foi feita no arquivo inicial de configurações: [`config/configuracao.tex`](../blob/master/config/configuracoes.tex) e um exemplo de uso está disponível no Apêndice-A

# Utilização básica

Declaração do pacote

```tex
\usepackage{longtable}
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