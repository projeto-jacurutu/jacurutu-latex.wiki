# Informações importantes
> [!NOTE]
> Não foi utilizado pacotes extras para adequar o formato do template à essa regra do manual. 

# Motivo da utilização
Configura os níveis 4 e 5 para serem apresentados na tableofcontents, tanto os nomes quantos os números

# Seção atendida do manual
* Seção 3.2.1.1.5 - Sumário, do Manual (Edição 8), página 25
* Exemplo do próprio Manual (Edição 8), página 7

# Onde foi utilizado no template
Essa configuração deve ser feita diretamente em cada tabela criada pelo usuário. Um exemplo de utilização pode ser vista em: 

# Utilização básica

```tex
%apresenta ate o nivel de subsubsecao
\setcounter{tocdepth}{4}

%apresenta a numeracao ate o nivel da subsubsecao
\setcounter{secnumdepth}{4}
```