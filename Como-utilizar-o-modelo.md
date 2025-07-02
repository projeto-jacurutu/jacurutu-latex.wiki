# Como obter o template
## Baixando uma cópia do overleaf

Como o template não foi adicionado à galeria do Overleaf (estou tentando adicionar), por enquanto ele pode ser acessado pelo link de leitura do próprio overleaf: [Link do projeto no Overleaf](https://pt.overleaf.com/read/skzgbqxcvjhc#8a7eea)

## Obtendo através do projeto no github

### Clonando o projeto
Dessa forma você terá acesso a última versão do projeto

```shell
git clone https://github.com/sauloaalmeida/template-dissertacao-ppgi-ufrj.git
```

### Baixando o último release disponibilizado
Para isso, basta acessar a página de release do projeto, e baixar a última versão disponível https://github.com/sauloaalmeida/template-dissertacao-ppgi-ufrj/releases




# Diretamente em um Sistema Operacional Linux
## Softwares utilizados e suas dependências
* Texlive-full 2023.20240207-1 - Distribuição LaTeX utilizada
* Texmaker 5.1.3 - Editor de LaTex utilizado
* Pacote LaTeX SVG - Para gerar a imagem da capa a partir de uma imagem vetorial
    * Inkscape 1.2.2ubuntu12 - Necessário para o pacote LaTeX SVG
## Ambiente testado
Pacotes instalados diretamente do gerenciador de pacotes do sistema operacional
* Linux Mint 22.1 Cinnamon
    * Texlive-full 2023.20240207-1
    * Texmaker 5.1.3
    * Inkscape 1.2.2ubuntu12
# No Overleaf

## Como ter acesso ao template

Como o template não foi adicionado à galeria do Overleaf (estou tentando adicionar), por enquanto ele pode ser acessado pelo link de leitura do próprio overleaf: [Link do projeto no Overleaf](https://pt.overleaf.com/read/skzgbqxcvjhc#8a7eea)

## Configuração necessária

A parte de citações e bibliografia utilizando o [Pacote Citation Style Language](Pacote-citation-style-language) so funciona utilizando o gerador de documento LuaLaTeX. no Para executar o template, poderá ser necessário definir que a ferramenta de geração do documento seja o LuaLaTeX ao invés da configuração padrão do PdfLaTeX. 

Caso a parte de bibliografia não esteja sendo gerada, será necessário executar os seguintes passos no projeto que se está trabalhando:

1 - No projeto do Overleaf, abrir o menu de configurações do projeto, que fica localizado na parte superior, no lado esquerdo da tela:

![Tela1](https://github.com/user-attachments/assets/10787da3-1f02-431c-85b6-dd5b66bd22b9)

2 - No campo de "Compilador", escolher a opção LuaLaTex. Como por padrão, no overleaf não é necessário salvar essa configuração.

![tela2](https://github.com/user-attachments/assets/8fc0afc5-0f71-434a-b450-848aaf4819ab)

## Modelo disponível no Overleaf

