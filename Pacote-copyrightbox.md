# Informações importantes
Pacote tem por objetivo adicionar um informação sobre a fonte/origem de uma figura.

* Página do pacote: [https://ctan.org/pkg/copyrightbox](https://ctan.org/pkg/copyrightbox)
* Manual do pacote: https://br.mirrors.cicku.me/ctan/macros/latex/contrib/copyrightbox/copyrightbox.pdf

# Motivo da utilização
Para atender a padronização das figuras do manual de publicações da SIBI. A figura deve possuir duas informações. Um título (que é centralizada na parte superior) e uma Fonte, que indica se ela foi criada pelo autor, ou se foi extraída ou adaptada de outro trabalho/livro.

# Seção atendida do manual
* Seção 2.10 - ILUSTRAÇÕES, do Manual (Edição 8), página 19

# Onde foi utilizado no template
Em todas as imagens do texto, e exemplos podes ser vistos em [`2-textos/introducao.tex`](../blob/master/2-textos/introducao.tex) e em [`2-textos/metodologia.tex`](../blob/master/2-textos/metodologia.tex)

# Utilização básica

Declaração do pacote e configuração inicial, para ajustar o formato dos textos das fontes 

```tex
\usepackage{copyrightbox} % Necessario para adicionar origem das imagem e das tabelas
\makeatletter
\renewcommand{\CRB@setcopyrightfont}{%
\color{black}
}
\makeatother
```

Exemplo de utilização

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
