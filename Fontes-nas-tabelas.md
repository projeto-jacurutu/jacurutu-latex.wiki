# Informações importantes
> [!NOTE]
> Não foi utilizado pacotes extras para adequar o formato do template à essa regra do manual. A estratégia utilizada foi adicionar mais uma linha para a tabela, e mesclar todas as células, para obter a informação da Fonte da Tabela, alinhada a esquerda com a própria tabela.

> [!NOTE]
> Apesar de não ser uma determinação expressa no manual do SIBI, foi uma solicitação da equipe da biblioteca do NCE. 

# Motivo da utilização
A informação da fonte da tabela deve atende ao padrão estabelecido no manual do SIBI. A informação da Fonte da tabela, indica se ela foi criada pelo autor, ou se foi extraída ou adaptada de outro trabalho.

# Seção atendida do manual
* Seção 3.2.1.1.5 - TABELAS, QUADROS E FIGURAS, do Manual (Edição 8), página 20

# Onde foi utilizado no template
Essa configuração deve ser feita diretamente em cada tabela criada pelo usuário. Um exemplos de sua utilização podem ser vista em [`2-textos/experimentos.tex`](../blob/master/2-textos/experimentos.tex) e em [`2-textos/resultados.tex`](../blob/master/2-textos/resultados.tex) 

# Utilização básica


> [!NOTE]
> No exemplo que segue, temos uma tabela com 5 colunas, e como última linha através do comando *\multicolumn*, com os parâmetros {5}{1}, que significam respectivamente a mesclagem de 5 colunas em apenas 1 linha.

> [!CAUTION]
> Se na tabela, for utilizado o comando `\label`, ele deve ser declarado imediatamente antes do comando `\end{tabelar}`, de fechamento da tabela. Colocar o label em outros lugares, pode atrapalhar na numeração das tabelas, durante as referencias utilizas.

```tex
\begin{table}[H]
\caption{Exemplo de tabela de uso genérico}
\begin{center}
\fontsize{10pt}{13pt}\selectfont
\begin{tabular}{lcccc}
\toprule
                  Base de dados & Observações  &   Features   &   Classe      & Desbalanceamento\\
                                & (used/total) & (used/total) & (used/total)  &                 \\
\midrule
                       Dataset1 &   150/150    &     4/4      &     3/3       & 1.00            \\
                       Dataset3 &   208/208    &    60/60     &     2/2       & 1.14            \\
                       Dataset3 &   214/214    &     9/10     &     6/7       & 8.44            \\
\bottomrule
\multicolumn{5}{l}{Fonte: O autor (2025)}
\end{tabular}
\label{tab:tabelaexemplo1}
\end{center}
\end{table}
```