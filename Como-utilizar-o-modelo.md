- [Utilizando diretamente do Overleaf](#utilizando-diretamente-do-overleaf)
  * [Criando uma cópia do template no Overleaf](#criando-uma-c-pia-do-template-no-overleaf)
  * [Configuração necessária](#configura--o-necess-ria)
- [Utilizando diretamente em um Sistema Operacional Linux](#utilizando-diretamente-em-um-sistema-operacional-linux)
  * [Softwares utilizados e suas dependências](#softwares-utilizados-e-suas-depend-ncias)
  * [Ambiente testado](#ambiente-testado)
- [Como obter uma cópia do template](#como-obter-uma-c-pia-do-template)
  * [Baixando uma cópia do overleaf](#baixando-uma-c-pia-do-overleaf)
  * [Obtendo através do projeto no github](#obtendo-atrav-s-do-projeto-no-github)
    + [Clonando o projeto](#clonando-o-projeto)
    + [Baixando o último release disponibilizado](#baixando-o--ltimo-release-disponibilizado)

# Utilizando diretamente do Overleaf

## Criando uma cópia do template no Overleaf

1 - Se autenticar no Overleaf com o seu usuário;

2 - Acessar o template através do link: [Link do projeto no Overleaf](https://pt.overleaf.com/read/skzgbqxcvjhc#8a7eea)

3 - No projeto do Overleaf, abrir o menu de configurações do projeto, que fica localizado na parte superior, no lado esquerdo da tela:

![tela1](https://github.com/user-attachments/assets/d02a088e-d28d-4eb2-adac-f9bed95b8789)

4 - Ao estar logado será apresentada a opção Copiar projeto. Clicar nessa opção:

![tela3](https://github.com/user-attachments/assets/6cb33933-b7f1-43b4-90fb-3ab2adfb9562)


## Configuração necessária

A parte de citações e bibliografia utilizando o [Pacote Citation Style Language](Pacote-citation-style-language) so funciona utilizando o gerador de documento LuaLaTeX. no Para executar o template. É esperado que essa configuralçao esteja feita ao copiar o projeto pelo Overleaf, mas se tiver baixado o template, e esteja inserindo em um projeto em branco, poderá ser necessário definir que a ferramenta de geração do documento seja o LuaLaTeX ao invés da configuração padrão do PdfLaTeX. 

Caso a parte de bibliografia não esteja sendo gerada, será necessário executar os seguintes passos no projeto que se está trabalhando:

1 - No projeto do Overleaf, abrir o menu de configurações do projeto, que fica localizado na parte superior, no lado esquerdo da tela:

![Tela1](https://github.com/user-attachments/assets/10787da3-1f02-431c-85b6-dd5b66bd22b9)

2 - No campo de "Compilador", escolher a opção LuaLaTex. Como por padrão, no overleaf não é necessário salvar essa configuração.

![tela2](https://github.com/user-attachments/assets/8fc0afc5-0f71-434a-b450-848aaf4819ab)

# Utilizando diretamente em um Sistema Operacional Linux
## Softwares utilizados e suas dependências
* Texlive-full 2023.20240207-1 - Distribuição LaTeX utilizada
* Texmaker 5.1.3 - Editor de LaTex utilizado

## Ambiente testado
Pacotes instalados diretamente do gerenciador de pacotes do sistema operacional
* Linux Mint 22.1 Cinnamon
    * Texlive-full 2023.20240207-1
    * Texmaker 5.1.3

# Como obter uma cópia do template
## Baixando uma cópia do overleaf

1 - Como o template não foi adicionado à galeria do Overleaf (estou tentando adicionar), sem estar Logado no Overleaf, acesse o [Link do projeto somente leitura no Overleaf](https://pt.overleaf.com/read/skzgbqxcvjhc#8a7eea);

2 - Acessar o "Menu", no canto superior esquerdo do projeto;

![tela1](https://github.com/user-attachments/assets/d02a088e-d28d-4eb2-adac-f9bed95b8789)


3 - Baixar o item "Fonte".

![tela2](https://github.com/user-attachments/assets/297c0ae5-48f7-4dfb-b234-87ff25114dd6)


## Obtendo através do projeto no github

### Clonando o projeto
Dessa forma você terá acesso a última versão do projeto

```shell
git clone https://github.com/sauloaalmeida/template-dissertacao-ppgi-ufrj.git
```

### Baixando o último release disponibilizado
Para isso, basta acessar a página de release do projeto, e baixar a última versão disponível https://github.com/sauloaalmeida/template-dissertacao-ppgi-ufrj/releases