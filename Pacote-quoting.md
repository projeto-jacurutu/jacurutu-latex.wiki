# Informações importantes
* Página do pacote: [https://ctan.org/pkg/quoting](https://ctan.org/pkg/quoting)
* Manual do pacote: https://br.mirrors.cicku.me/ctan/macros/latex/contrib/quoting/quoting.pdf

# Motivo da utilização
Para atender a formatação de textos recuados em formato de bloco.

# Seção atendida do manual
* Seção 2.10 - ILUSTRAÇÕES, do Manual (Edição 8), página 19

# Onde foi utilizado no template
No Epígrafe, na folha de rosto e na folha de aprovação.

# Utilização básica

```tex
\begin{figure}
    \centering
    \caption{Processo iterativo usado no desenvolvimento}
    \copyrightbox[b]
  	{\includegraphics[width=0.4\linewidth]{figuras/metodologia.png}}
        {Fonte: O autor (2025)}
    \label{fig:metodologia}
\end{figure}
```

> [!NOTE]
> o parâmetro ´[b]´ (bottom), utilizado no início do comando, indica que a legenda será colocada na parte inferior da figura.

> [!CAUTION]
> Se na figura, for utilizado o comando `\label`, ele deve ser declarado imediatamente antes do comando `\end{figure}`, de fechamento da figura. Colocar o label em outros lugares, pode atrapalhar na numeração das figuras, durante as referencias utilizadas no texto.
