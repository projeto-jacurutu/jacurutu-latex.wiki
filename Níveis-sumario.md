# Informações importantes
> [!NOTE]
> Uma vez configurado, não é necessário realizar ajustes no texto. Essa ajuste já virá configurado por padrão

# Motivo da utilização
Configura os níveis 4 e 5 para serem apresentados na tableofcontents, tanto os nomes quantos os números

# Seção atendida do manual
* Seção 3.2.1.1.5 - Sumário, do Manual (Edição 8), página 25
* Exemplo do próprio Manual (Edição 8), página 7

# Onde foi utilizado no template
A configuração foi feita no arquivo inicial de configurações: [`config/configuracao.tex`](../blob/master/config/configuracoes.tex) e não precisa realizar configurações no texto.

# Utilização básica

```tex
%apresenta ate o nivel de subsubsecao
\setcounter{tocdepth}{4}

%apresenta a numeracao ate o nivel da subsubsecao
\setcounter{secnumdepth}{4}
```