# Informações importantes
* Página do pacote: [https://ctan.org/pkg/quoting](https://ctan.org/pkg/quoting)
* Manual do pacote: https://br.mirrors.cicku.me/ctan/macros/latex/contrib/quoting/quoting.pdf

# Motivo da utilização
Para atender a formatação de textos recuados em formato de bloco.

# Seção atendida do manual
* Seção 2.10 - ILUSTRAÇÕES, do Manual (Edição 8), página 19

# Onde foi utilizado no template
Notemplate foram utilizados basicamente em elementos pré-textuais:
* [`1-pre-textuais/dedicatoria.tex`](../blob/master/1-pre-textuais/dedicatoria.tex); 
* [`1-pre-textuais/epigrafe.tex`](../blob/master/1-pre-textuais/epigrafe.tex); 
* [`1-pre-textuais/folha_aprovacao.tex`](../blob/master/1-pre-textuais/folha_aprovacao.tex); 
* [`1-pre-textuais/folha_rosto.tex`](../blob/master/1-pre-textuais/folha_rosto.tex);

# Utilização básica

```tex
#Exemplo de utilização na dedicatória
\begin{quoting}[leftmargin=6.5cm, rightmargin=1cm]
    Dedico esse trabalho ao meus pais, por todo amor, dedicação e compreensão. Amo vocês.
\end{quoting}
```

> [!NOTE]
> o parâmetro ´[b]´ (bottom), utilizado no início do comando, indica que a legenda será colocada na parte inferior da figura.

> [!CAUTION]
> Se na figura, for utilizado o comando `\label`, ele deve ser declarado imediatamente antes do comando `\end{figure}`, de fechamento da figura. Colocar o label em outros lugares, pode atrapalhar na numeração das figuras, durante as referencias utilizadas no texto.
