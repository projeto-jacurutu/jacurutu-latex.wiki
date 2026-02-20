- [Utilizando diretamente do Overleaf](#utilizando-diretamente-do-overleaf)
  * [Criando uma cópia do modelo no Overleaf](#criando-uma-cópia-do-modelo-no-overleaf)
  * [Configurações na plataforma Overleaf](#configurações-na-plataforma-overleaf)
- [Utilizando diretamente em um Sistema Operacional Windows](#utilizando-diretamente-em-um-sistema-operacional-windows)
  * [Softwares utilizados e suas dependências](#softwares-utilizados-e-suas-dependências-windows)
  * [Ambiente testado](#ambiente-testado-windows)
- [Utilizando diretamente em um Sistema Operacional Linux](#utilizando-diretamente-em-um-sistema-operacional-linux)
  * [Softwares utilizados e suas dependências](#softwares-utilizados-e-suas-dependências)
  * [Ambientes testado](#ambientes-testado)
- [Como obter uma cópia do modelo](#como-obter-uma-cópia-do-modelo)
  * [Baixando uma cópia do overleaf](#baixando-uma-cópia-do-overleaf)
  * [Obtendo através do projeto no github](#obtendo-através-do-projeto-no-github)
    + [Clonando o projeto](#clonando-o-projeto)
    + [Baixando o último release disponibilizado](#baixando-o-último-release-disponibilizado)

# Utilizando diretamente do Overleaf

A utilização do projeto Jacurutu tem se mostrado cada vez mais difícil de ser executado utilizando o plano gratúito do Overleaf. A plataforma diminuiu muito o seu tempo de compilação, e o pacote que perminte a execução correta do padrão de referências e de citações no texto (o pacote [Citation Style Language](Pacote-citation-style-language)) exige o uso do compilador LuaLaTeX, que consome mais recurso de computacional que o PDFLaTeX (padrão do Overleaf). 

> [!IMPORTANT]
> Atualmente o uso do projeto no Overleaf é recomendado para quem tem algum plano pago na plataforma.

Caso utilize um plano pago, é sugerido que o seu novo projeto seja criado a partir de uma copiado  modelo já existente no Overleaf, seguindo os passos abaixo.

## Criando uma cópia do modelo no Overleaf

1 - Se autenticar no Overleaf com o seu usuário;

2 - Acessar o modelo através do link: [Link do projeto no Overleaf](https://pt.overleaf.com/read/skzgbqxcvjhc#8a7eea)

3 - No projeto do Overleaf, abrir o menu de configurações do projeto, que fica localizado na parte superior, no lado esquerdo da tela:

![tela1](https://github.com/user-attachments/assets/d02a088e-d28d-4eb2-adac-f9bed95b8789)

4 - Ao estar logado será apresentada a opção Copiar projeto. Clicar nessa opção:

![tela3](https://github.com/user-attachments/assets/6cb33933-b7f1-43b4-90fb-3ab2adfb9562)


## Configurações na plataforma Overleaf
Ao utilizar o projeto Jacurutu no Overleaf, criando diretamente do overleaf, nenhuma configuração extra é necessário, pois ele já é criado com os ajustes corretos. Caso o projeto seja baixado do github, e seja feito o upload em um projeto em branco no overleaf, duas configurações serão necessárias e podem ser encontradas na seção de problemas conhecidos dessa wiki: 

A primeira é a configuração do compilador LuaLaTeX, e detalhes podem ser vistos no item de [Configuração do compilador LuaLaTeX no Overleaf](Problemas-conhecidos#sugest%C3%A3o-de-solu%C3%A7%C3%A3o)

A segunda configuração que pode ser necessária (também caso o projeto seja baixado diretamente do github ao invés do modelo do Overleaf), é para corrigir a indentação que ocorre na primeira linha de cada referência, apresentada na seção Referências do projeto. Esse problema pode ser corrigido, seguindo a orientação existente na página de Promebas conhecidos, no item [Rerefências aparecem cum uma intentação na primeira linha de cada referência no Overleaf](Problemas-conhecidos#4---as-refer%C3%AAncias-aparecem-com-uma-indenta%C3%A7%C3%A3o-na-primeira-linha-de-cada-refer%C3%AAncia-no-overleaf).

# Utilizando diretamente em um Sistema Operacional Windows
## Softwares utilizados e suas dependências windows
* MikTeX 24.1 (Portable) - Distribuição LaTeX utilizada
* TeXstudio 4.9.0 (Portable) - Editor de LaTex utilizado

## Ambiente testado windows
Pacotes instalados em versões portable, onde é possível fazer a instalação e utilizar sem ser administrador do sistema
* Windows 11
    * MikTeX 24.1 (Portable)
    * TeXstudio 4.9.0 (Portable)

# Utilizando diretamente em um Sistema Operacional Linux
## Softwares utilizados e suas dependências
* Texlive-full 2023.20240207-1 - Distribuição LaTeX utilizada
* Texmaker 5.1.3 - Editor de LaTex utilizado

## Ambientes testado
* Linux Mint 22.1 Cinnamon - Pacotes instalados diretamente do gerenciador de pacotes do sistema operacional
    * Texlive-full 2023.20240207-1
    * Texmaker 5.1.3
* Red Hat Enterprise Linux 8.10 - Instalação Portable
    * Texlive-full 2025 (Portable)
    * Texstudio 4.9.2 (AppImage)

# Como obter uma cópia do modelo
## Baixando uma cópia do overleaf

1 - Como o modelo não foi adicionado à galeria do Overleaf (estou tentando adicionar), sem estar Logado no Overleaf, acesse o [Link do projeto somente leitura no Overleaf](https://pt.overleaf.com/read/skzgbqxcvjhc#8a7eea);

2 - Acessar o "Menu", no canto superior esquerdo do projeto;

![tela1](https://github.com/user-attachments/assets/d02a088e-d28d-4eb2-adac-f9bed95b8789)


3 - Baixar o item "Fonte".

![tela2](https://github.com/user-attachments/assets/297c0ae5-48f7-4dfb-b234-87ff25114dd6)


## Obtendo através do projeto no github

### Clonando o projeto
Dessa forma você terá acesso a última versão do projeto

```shell
git clone https://github.com/sauloaalmeida/modelo-guiado-trabalho-academico-ufrj.git
```

### Baixando o último release disponibilizado
Para isso, basta acessar a página de [releases](../releases) do projeto, e baixar a última versão disponível