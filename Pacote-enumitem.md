# Informações importantes
Pacote tem por objetivo permitir customizações de sufixos, prefixos, tipo da numeração (romana, arábica, alpha), em listagens do documento.

* Página do pacote: https://ctan.org/pkg/enumitem
* Manual do pacote: http://mirrors.ctan.org/macros/latex/contrib/enumitem/enumitem.pdf

> [!NOTE]
> Uma vez configurado, não é necessário realizar ajustes para sua utilização. Essa ajuste já virá configurado por padrão.

# Motivo da utilização
Os principais motivos da utilização é permitir a customização de listagens no documento. Um exemplo poderia ser utilizado ao listar as questões de pesquisa do trabalho.

# Onde foi utilizado no template
A configuração foi feita no arquivo inicial de configurações: [`config/configuracao.tex`](../blob/master/config/configuracoes.tex) e não precisa realizar configurações no texto. Um exemplo de utilização pode ser visto em: [`2-textos/proposta_de_pesquisa.tex`](../blob/master/2-textos/proposta_de_pesquisa.tex)

# Utilização básica

## Realizando o import
```tex
\usepackage{enumitem}   
```

## Exemplo de utilização
```tex
\section{Questões de pesquisa} \label{sub:questpesq}

As perguntas que devem ser respondidas ao final deste trabalho são apresentadas a seguir:

\begin{enumerate}[leftmargin=*, label=QP \arabic*:]
    \item Qual a primeira pergunta de pesquisa do trabalho?
    \item Qual seria outra pergunta de pesquisa do trabalho?
    \item Ainda tem mais pergunta de pesquisa para colocar aqui?
\end{enumerate}
```

