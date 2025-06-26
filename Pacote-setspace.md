# Informações importantes
Pacote utilizado para definir os espaçamento entre linhas no documento.
* Página do pacote: https://ctan.org/pkg/setspace
* Manual do pacote: http://mirrors.ctan.org/macros/latex/contrib/setspace/setspace-doc.pdf
> [!NOTE]
> Uma vez configurado, não é necessário realizar ajustes no texto. Essa ajuste já virá configurado por padrão

# Motivo da utilização
Configura o espaçamento entre linhas padrão do texto para 1,5. Também configura o espaçamento para simples (ou "1"), em alguns elementos pré-txstuais, como o Resumo e o Abstract.

# Seção atendida do manual
* Seção 2.4 ESPAÇAMENTO, do Manual (Edição 8), página 14

# Onde foi utilizado no template
A configuração foi feita no arquivo inicial de configurações: [`config/configuracao.tex`](../blob/master/config/configuracoes.tex) e nos arquivos [`1-pre-textuais/abstract.tex`](../blob/master/1-pre-textuais/abstract.tex) e [`1-pre-textuais/resumo.tex`](../blob/master/1-pre-textuais/resumo.tex). 

# Utilização básica
Definindo o espaçamento padrão para todo o texto, em [`config/configuracao.tex`](../blob/master/config/configuracoes.tex)
```tex
\usepackage{setspace}  
\onehalfspacing % definindo espaçamento padrao de 1,5 nas entrelinhas
```

Ou em uma parte do texto, delimitando o início e o final do trecho
```tex
\begin{spacing}{1}
Conteúdo do texto que utilizará o espaçamento definido no parâmetro do comando: \begin{spacing}{1}
\end{spacing}
```