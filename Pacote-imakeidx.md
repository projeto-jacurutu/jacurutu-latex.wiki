# Informações importantes
Pacote utilizado para cria o índice do documento, que é um elemento opcional.
* Página do pacote: https://ctan.org/pkg/imakeidx
* Manual do pacote: http://mirrors.ctan.org/macros/latex/contrib/imakeidx/imakeidx.pdf

> [!NOTE]
> Uma vez configurado, não é necessário realizar ajustes no texto. Essa ajuste já virá configurado por padrão> 

[!NOTE]
> Uma arquivo de estilo [`config/estilo-indice.ist`](../blob/master/config/estilo-indice.ist) foi criado, para agrupar os itens do índice por letra

> [!IMPORTANT]
> O seu funcionamento é automático depende da realização de marcações usando o comando \index no corpo do texto.


# Motivo da utilização
Configura o indice do documento, se for utilizado. Sua configuração padrão não precisa ser modificada, e nem no elemento LaTeX que é gerado. 

# Seção atendida do manual
* Seção 3.2.3.5 Índice , do Manual (Edição 8), página 31

# Onde foi utilizado no template
A configuração foi feita no arquivo inicial de configurações: [`config/configuracao.tex`](../blob/master/config/configuracoes.tex) e exemplos de sua utilização podem ser vistos em [`2-textos/introducao.tex`](../blob/master/2-textos/introducao.tex), [`2-textos/metodologia.tex`](../blob/master/2-textos/metodologia.tex), [`2-textos/desenvolvimento_trabalho.tex`](../blob/master/2-textos/desenvolvimento_trabalho.tex), [`2-textos/proposta_de_pesquisa.tex`](../blob/master/2-textos/proposta_de_pesquisa.tex) e em [`2-textos/experimentos.tex`](../blob/master/2-textos/experimentos.tex)

# Utilização básica
## Durante sua confguração
```tex
\usepackage{imakeidx} % Pacote para criar o índice
\makeindex[columns=3, options= -s config/estilo-indice.ist] % Configura quantidade de colunas do índice e o arquivo de estilo usado
```

## Exemplo de uso
```tex
Como apresentado em \cite{mohri2018foundations}, com o resultado do desenvolvimento 
das tecnologias web, das redes sociais\index{redes sociais} e 
dispositivos móveis\index{dispositivos móveis}, 
ocorreu uma verdadeira explosão no crescimento dos dados\index{dados}. 
```