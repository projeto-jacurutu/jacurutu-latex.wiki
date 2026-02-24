Listagem de problemas conhecidos do projeto, e que em determinadas situações, nem chegam a ser problemas de fato, mas sim alguma configuração esquecida ou se o projeto foi inicializado de uma forma diferente do esperado.


# Conteúdo

[1 - O projeto não compila no Overleaf](#1---o-projeto-n%C3%A3o-compila-no-overleaf)

[2 - Nenhuma das citações aparecem no corpo do texto, e seção de Referências não é impressa no Overleaf](#2---nenhuma-das-cita%C3%A7%C3%B5es-aparecem-no-corpo-do-texto-e-se%C3%A7%C3%A3o-de-refer%C3%AAncias-n%C3%A3o-%C3%A9-impressa-no-overleaf)

[3 - Algumas citações aparecem e outras não](#3---algumas-cita%C3%A7%C3%B5es-aparecem-e-outras-n%C3%A3o)

[4 - Mensagem de erro: LaTeX Error: The key 'csl/bib-par-indent' is unknown and is being ignored](#4---mensagem-de-erro-latex-error-the-key-cslbib-par-indent-is-unknown-and-is-being-ignored)

[5 - Os textos dos itens do sumário aparecem desalinhados em relação a sua numeração](#5---o-texto-dos-itens-do-sum%C3%A1rio-aparecem-desalinhados-em-rela%C3%A7%C3%A3o-%C3%A0-sua-numera%C3%A7%C3%A3o)


# 1 - O projeto não compila no Overleaf
## Possível causa: 
A utilização do projeto Jacurutu tem se mostrado cada vez mais difícil de ser executado utilizando o plano gratúito do Overleaf. A plataforma diminuiu muito o seu tempo de compilação, e o Pacote [Citation Style Language](Pacote-citation-style-language) que perminte a execução correta do padrão de referências e de citações no texto, exige o uso do compilador LuaLaTeX, que consome mais recurso de computacional que o PDFLaTeX (padrão do Overleaf). 

> [!IMPORTANT]
> Atualmente o uso do projeto no Overleaf é recomendado para quem tem algum plano pago na plataforma.

### Sugestão de solução 1: 
Utilizar o projeto localmente. Pode ser em um sistema operacional windows ou linux. 
### Sugestão de solução 2: 
Utilizar algum plano pago na plataforma Overleaf.


# 2 - Nenhuma das citações aparecem no corpo do texto, e seção de Referências não é impressa no Overleaf
## Possível causa 1: 
A causa mais comum para ocorrência desse problema é estar usando o compilador PdfLaTeX (que normalmente é o padrão usado no LaTeX). Contudo para esse modelo é necessário utilizar usando o compilador LuaLaTeX, que é um requisito para o funcionamento do pelo Pacote [Citation Style Language](Pacote-citation-style-language), que garante a formatação esperada pelo padrão do SiBI. Esse problema pode ser corrigido pela configuração do seu projeto no deu editor de LaTeX local, ou no Overleaf (se estiver trabalhando na nuvem). Para configuração do compilador padrão no Overleaf, execute as seguintes instruções:

### Sugestão de solução: 
No canto interior esquerdo, clique no ícone de configurações (uma engrenagem), para abrir o painel de configurações do projeto.
<img width="438" height="654" alt="image" src="https://github.com/user-attachments/assets/2a2a6e63-639a-4b1d-acf5-9786b6619088" />

Selecione a opção Compilador, e no campo Compilador, de seleção escolha a opção LuaLaTeX
<img width="1085" height="621" alt="image" src="https://github.com/user-attachments/assets/43a72b85-88a0-4066-a932-394cdcd73640" />

Agora basta clicar no botão para recompilar o projeto. É possível também usar as teclas de atalho `ctrl + s` que iniciam uma compilação ao serem utilizadas.
<img width="939" height="638" alt="image" src="https://github.com/user-attachments/assets/35e81420-b167-4346-a8a5-5c8021321c68" />

## Possível causa 2: 
Essa situação também pode ocorrer, se o projeto Jaacurutu for criado no overleaf a partir de uma cópia obtida diretamente no GitHub do projeto Jacurutu em um projeto novo no Overleaf (pois o Overleaf configura o PDFLaTeX como o conpilador padrão, ao criar um novo projeto). 

Ao utilizar o projeto no Overleaf, o mais recomendado é que ele seja criado a partir de uma cópia do modelo existente na plataforma overleaf. Um passo a passo para essa criação a partir da cópia do modelo do overleaf está disponivel na wiki do projeto. 

### Sugestão de solução:
Basta criar um novo projeto, seguindo as orientações da seção de [Como utilizar o modelo criando uma cópia do overleaf](Como-utilizar-o-modelo#criando-uma-c%C3%B3pia-do-modelo-no-overleaf) nessa wiki do projeto, e todas a configurações necessárias do overleaf já virão ajustadas por padrão.

## Possível causa 3: 
Caso existam entradas de referências, contidas no no arquivo referencias.bib (bibtex) estejam em formato errado, pode ser que parte ou todas as referências não sejam impressas. 
### Sugestão de solução:
Olhar o problema conhecido [Algumas citações aparecem e outras não](#3---algumas-cita%C3%A7%C3%B5es-aparecem-e-outras-n%C3%A3o)

# 3 - Algumas citações aparecem e outras não
## Possível causa: 
Esse problema pode ocorrer tanto no Overleaf, quanto se o projeto for executado localmente. O pacote [Citation Style Language](Pacote-citation-style-language) demanda que as entradas de referências existentes no arquivo .bib do projeto, estejam bem formatados. Idealmente, os atributos devem ser separados por vírculas (com exceção do último, que não precisa ter vírgula), e os valores preferencialmente deve estar contido dentro de chaves{}.

É muito comum, obter essas descrições de referencias em formato bib, de repositórios de material acadênico, como ACM ou IEEE, que normalmente permitem oferecer as referências em formato bib. Muitas vezes essas referências já são apresentadas com algumas inconsistências, como valores entre aspas duplas, ou sem algum tipo de delimitador de valor, ou o último atributo contendo a vírgula de separação dos atributos. Como demonstrado a seguir:

```tex
@software{Projeto_Jacurutu,
   author="Almeida, Saulo Andrade and Ribeiro, Tatiana de Sousa and da Silva, Mônica Ferreira and Marinho, Élton Carneiro",
   title="Projeto Jacurutu: um modelo guiado para elaboração de trabalhos acadêmicos da UFRJ",
   doi="10.5281/zenodo.16969842",
   url="https://doi.org/10.5281/zenodo.16969842",
   year=2025,
   urldate="2025-08-31",
}
```

Se no meio de um conjunto de referências, algumas estiverem com algumas dessas inconsistências, isso pode impactar o funcionamento correto da apresentação das citações no corpo do texto, e da impressão das referências, na seção de Referências do projeto.

### Sugestão de solução:

A sugestão de solução, é tentar seguir o padrão que existe no modelo, no arquivo referencias.bib e para isso, é recomendado: 

1 - colocar a lista de atributos separados por vírgulas (com esceção da última);
2 - remover os espaços entre o nome do atributo e o valor, deixando os dois separados apenas pelo caractere "=" ;
3 - Delimitar todos os campos (mesmo que seja numérico ou ão tenha espaços) com chaves {};

Não foi investigado quais as situações exatas que causam os problemas, mas o exemplo a seguir apresenta uma entrada que normalmente não apresentará problemas com o pacote de citações utilizado no projeto.

```tex
@software{Projeto_Jacurutu,
   author={Almeida, Saulo Andrade and Ribeiro, Tatiana de Sousa and da Silva, Mônica Ferreira and Marinho, Élton Carneiro},
   title={Projeto Jacurutu: um modelo guiado para elaboração de trabalhos acadêmicos da UFRJ},
   doi={10.5281/zenodo.16969842},
   url={https://doi.org/10.5281/zenodo.16969842},
   year={2025},
   urldate = {2025-08-31}
}
```

> [!IMPORTANT]
> Uma sugestão para encontrar dentr todas as entradas, qual a que está dando problema, é ir removendo do arquivo .bib, parte das entradas existentes, até o projeto voltar apresentar as citações e referências, e em seguida, ir gradativamente adicionando as referências removidas, até encontrar qual a referência que está gerando a situação. 

# 4 - Mensagem de erro: LaTeX Error: The key 'csl/bib-par-indent' is unknown and is being ignored

> [!IMPORTANT]
> Esse problema só ocorren no livetex 2023 (testado na versão linux). A versão linux do livetex 2025, e a distribição MikeTex mais recente não devem ser impactados por esse problema. Não testei se isso também ocorre ou não na versão texlive para windows.

## Possível causa: 
O problema ocorre na versão do livetex 2023. Por ser uma versão da distribuição texlive, mais antiga que a que está sendo utilizada atualmente, o pacote [citation-style-language](Pacote-citation-style-language) ainda não reconhece essa configuração. Essa configuração tem por objetivo remover uma indentação que aparece no início de cada entrada das referências (elas precisam estar alinhada a esquerda da página de referências).

### Sugestão de solução 1:
Caso a versão do LaTeX que está susando, for a 2023, basta remover essa configuração, pois por padrão, nessa versão, o alinhamento é a esquerda e sem indentação. Será necessário executar os seguintes passos no  arquivo de configuração [`config/configuracoes.tex`](../blob/master/config/configuracoes.tex), especificamente na configuração do pacote Citation Style Language:

1 - Localizar o seguinte trecho no arquivo:


```tex
%%%%% Configuração do estilo CSL usado na bibilografia - INICIO %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
\usepackage[style=config/template-ibict-completo-20251112]{citation-style-language}
\cslsetup{
  %remove a identacao da primeira linha da referencia
  bib-par-indent = 0pt
}
\addbibresource{3-pos-textuais/referencias.bib}
%%%%% Configuração do estilo CSL usado na bibilografia - FIM %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
``` 

2 - Remova a seguinte configuração que fica , entre a declaração do pacote e a definição do arquivo de bib:
```tex
\cslsetup{
  %remove a identacao da primeira linha da referencia
  bib-par-indent = 0pt
}
``` 

3 - O resultado final da configuração deve ser como apresentado a seguir:
```tex
%%%%% Configuração do estilo CSL usado na bibilografia - INICIO %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
\usepackage[style=config/template-ibict-completo-20251112]{citation-style-language}
\addbibresource{3-pos-textuais/referencias.bib}
%%%%% Configuração do estilo CSL usado na bibilografia - FIM %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
``` 
### Sugestão de solução 2: 
Atualizar a distribuição LaTeX texlive 2023, para a verão mais nova texlive 2025.

# 5 - O texto dos itens do sumário aparecem desalinhados em relação à sua numeração
## Possível causa: 
O ajuste da margem dos textos dos itens do sumário, precisa ser feito de forma manual, de acordo com a profundidade máxima de níveis que o seu texto possuir. 

> [!IMPORTANT]
> Para atender o padrão ABNT 6027, o SiBI orienta que todos os números do sumário devem ser alinhados pela esquerda e todo os textos devem ser alinhados fazendo com que a margem desses textos leve em conta o espaçamento do ítem de nível mais profundo do seu trabalho.

### Sugestão de solução: 
Utilizar o projeto localmente. Pode ser em um sistema operacional windows ou linux. 
Será necessário executar os seguintes passos no  arquivo de configuração [`config/configuracoes.tex`](../blob/master/config/configuracoes.tex), especificamente na configuração do pacote Citation Style Language:

1 - Localizar o seguinte trecho no arquivo:


```tex
% A definição desse comando que estabelece qual o ponto de início do texto (ou seja a margem do texto) dos ítens do sumário.
% Ajuste o valor do espaçamento para a que representa o nível de maior profundidade do seu trabalho
% Por exemplo, se o seu trabalho possui uma subsecao de nível x.x.x (ex 1.2.3), deixe descomentado apenas a configuração de terceiro nível, de valor 32pt. O padrão desse documento são dois níveis (valor 23pt)
% 1 - nível: \newcommand{\sumariotextmarginlenght}{13pt}
% 2 - nível: \newcommand{\sumariotextmarginlenght}{23pt}
% 3 - nível: \newcommand{\sumariotextmarginlenght}{32pt}
% 4 - nível: \newcommand{\sumariotextmarginlenght}{38pt}
% 5 - níveil: \newcommand{\sumariotextmarginlenght}{46pt}
\newcommand{\sumariotextmarginlenght}{23pt}
``` 

2 - No exemplo vamos alterar a quantidade de níveis de dois para três níveis, e para isso será necessário substituir o valor definido no comando que define o espaçamento da margem para o nível adequado do seu documento:
```tex
\newcommand{\sumariotextmarginlenght}{32pt}
``` 

3 - O resultado final da configuração deve ser como apresentado a seguir:
```tex
% A definição desse comando que estabelece qual o ponto de início do texto (ou seja a margem do texto) dos ítens do sumário.
% Ajuste o valor do espaçamento para a que representa o nível de maior profundidade do seu trabalho
% Por exemplo, se o seu trabalho possui uma subsecao de nível x.x.x (ex 1.2.3), deixe descomentado apenas a configuração de terceiro nível, de valor 32pt. O padrão desse documento são dois níveis (valor 23pt)
% 1 - nível: \newcommand{\sumariotextmarginlenght}{13pt}
% 2 - nível: \newcommand{\sumariotextmarginlenght}{23pt}
% 3 - nível: \newcommand{\sumariotextmarginlenght}{32pt}
% 4 - nível: \newcommand{\sumariotextmarginlenght}{38pt}
% 5 - níveil: \newcommand{\sumariotextmarginlenght}{46pt}
\newcommand{\sumariotextmarginlenght}{32pt}
``` 
