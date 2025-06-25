# Informações importantes
> [!NOTE]
> Uma vez configurado, não é necessário realizar ajustes no texto. Essa ajuste já virá configurado por padrão

# Motivo da utilização
Diminui em "2" a contagem das páginas do texto. Essa diminuição tem por objetivo remover da contagem capa e a ficha catalográfica (que é uma página de verso), da contagem de páginas do documento.

# Seção atendida do manual
* Seção 3 - ESTRUTURA DO TRABALHO ACADÊMICO, do Manual (Edição 8), página 21
* 3.2.1.1.1 Folha de rosto, , do Manual (Edição 8), página 23
* Exemplo do próprio Manual (Edição 8), página 7

# Onde foi utilizado no template
A configuração foi feita no arquivo inicial de configurações: [`config/configuracao.tex`](../blob/master/config/configuracoes.tex) e não precisa realizar configurações no texto.

# Utilização básica

```tex
\addtocounter{page}{-2} 
```