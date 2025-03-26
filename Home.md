Bem vindos a wiki do projeto template-dissertacao-ppgi-ufrj!

# Pacotes utilizados
##  [[copyrightbox|pacote-copyrightbox]] 
* Página do pacote: [https://ctan.org/pkg/copyrightbox](https://ctan.org/pkg/copyrightbox)
* Manual do pacote: https://br.mirrors.cicku.me/ctan/macros/latex/contrib/copyrightbox/copyrightbox.pdf
* Utilização do pacote no projeto: Para atender a padronização das figuras do manual de publicações da SIBI

Utilização básica:

 solicita que o caption da figura seja centralizada e fique na parte superior. Na parte inferior, alinhada ao Dentro da figura, utilizar o pacote informando dois parâmetros

`
\begin{figure}[ht]
    \centering
    \caption{Processo iterativo usado no desenvolvimento}
    \copyrightbox[b]
  		{\includegraphics[width=0.4\linewidth]{figuras/metodologia.png}}
        {Fonte: O autor (2025)}
    \label{fig:metodologia}
\end{figure}
`
