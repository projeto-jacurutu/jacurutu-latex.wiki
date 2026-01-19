# Projeto Jacurutu

## Um modelo guiado para trabalhos acadêmicos da UFRJ

<img width="150" height="150" alt="logo_jacurutu_pequeno" src="https://github.com/user-attachments/assets/449e9d9a-b087-47d4-b04b-3d2bea836b33" />

Bem vindos a wiki do Projeto Jacurutu - Um modelo guiado para trabalhos acadêmicos da UFRJ

Além dessa [Página inicial](Home), as principais informações necessárias para o entendimento desse modelo são: informações sobre [como utilizar o modelo](Como-utilizar-o-modelo), tanto no Overleaf, quanto localmente]; Uma indicação sobre [como citar o projeto](Como-citar); Um detalhamento sobre quais os [pacotes e comandos utilizados na formatação](Pacotes-e-Comandos-utilizados-na-formatação) do modelo]; A explicação da [estrutura do modelo](Estrutura-do-modelo), uma listagem contendo os [problemas conhecidos](Problemas-conhecidos), alguns [materiais de referência relevantes](Materiais-de-referência) e informações sobre [quem já contribuiu com o projeto](Quem-j%C3%A1-contribuiu-com-o-projeto)

O menu lateral também contem atalhos para os links dessas informações.

## Principais objetivos

Por que um novo modelo?

O Modelo se diferencia dos outros modelos existentes por três motivos relavantes:

1 - Apesar de existirem diversos modelos em diversos cursos de graduação e programas de pós graduação na UFRJ, todos (que encontrei) estavam defasados. Esse modelo foi construído em parceria com a equipe da biblioteca do NCE. Está atualizado com as últimas regras estabelecido no manual de trabalhos acadêmicos da UFRJ estabelecido pelo SIBI (https://www.sibi.ufrj.br/index.php/inicio/700-atualizacao-do-manual-de-trabalhos-academicos-da-ufrj), e o manual está disponível em: [Manual da padronização](https://drive.google.com/file/d/1IfNy51_qMf8cXEabOlm1U6zMXcH10FWL/view?usp=sharing);

2 - Por ser um modelo LaTeX para trabalhos acadêmicos da UFRJ aberto, de uso e manutenção simplificado. Como a formatação e estrutura do texto dos trabalhos de mestrado, doutorado e graduação são parecidas e com o modelo possui em formato aberto, a adaptação é viável e bem simplificada;

3 - Por já ter sido construído desde o início em um formato de controle de mudanças, baseados na utilização de [issues](../issues) e [releases](../releases), na tentativa de tornar esse processo manutenível.

## Ideia do projeto

A ideia desse projeto é de criar um modelo LaTeX para ser utilizado em trabalhos acadêmicos da UFRJ, aderente às normas definidas pelo SIBI, e  seguindo mais algumas premissas:

### O modelo precisa ser simples
A principal ponto do projeto é a de tentar fazer um modelo que seja fácil de usar e de manter. Para isso o princípio do KISS (Keep It Simple Stupid) é muito bem vindo. 

Seguem algumas sugestões podem ajudar a alcançar esse objetivo de simplicidade:

1. Utilizando preferencialmente os recursos básicos e existentes do LaTeX.
1. É importante tentar minimizar o uso de macros e comandos mirabolantes. Esse tipo de comando muitas vezes dificulta o entendimento e ajustes no trabalho dos usuários.
1. Utilizar pacotes de latex já existentes para conseguir que as formatações desejadas. Por exemplo, para escrever uma epígrafe no formato estabelecido no manual, bastou utilizar o pacote epigraph já existente. 

### Semântica do modelo
Além de ser aderente ao padão de formatação sugerido pelo SiBI da UFTJ, o modelo tenta apresentar um conteúdo guiado, que também ajude com a semântica do trabalho acadêmico. É possível indicar boas práticas na semântica esperadas em um texto acadêmico, como: as principais seções e subseções esperadas bem como as indicações sobre qual seria o conteúdo esperado para cada uma delas.  

## Como colaborar

Dentre as maneiras possíveis para colaborar com o projeto, podemos destacar:

### Citando o projeto

O tópico [Como citar ](Como-citar) da wiki do projeto, apresenta de forma mais detalhada, como citar esse modelo. A seção de [`2-textos/metodologia.tex`](../blob/master/2-textos/metodologia.tex) também apresenta um exemplo de citação.

### Reportar o problemas existentes no formato 

1. Avaliar o formato atual do texto gerado pelo projeto (pode ser olhando o arquivo [`documento.pdf`](../blob/master/documento.pdf), na raiz do repositório);
1. Verificar se ja existe uma [um ticket](../issues?q=is:issue) aberto, fechado ou em execução, bem como qual o contexto dele, para entender sua abertura de uma nova issue/ticket é válida;
1. Caso não exista, [abrir um issue/ticket](../issues/new?q=is:issue) para que o problema possa ser endereçado.

### Melhorar a documentação do projeto

[Abrir um issue/ticket](../issues/new?q=is:issue) e registrar melhorar de alguma forma a documentação do projeto

### Sugerir uma maneira mais simples, para fazer algo que o modelo já faz

Informar através de [uma issue/ticket](../issues/new?q=is:issue) e um [Pull Request](../pulls), com uma sugestão mais simples ou elegante, para fazer alguma coisa que o modelo já faz.

Algumas coisas que podem ser melhoradas seriam: 
* Utilizar o comando /appendix para definir alguns dos elementos pós textuais (talvez com o pacote appendix do LaTeX)
* Tornar a formatação dos elementos de (capítulo, seção, subsessção) no texto, algo mais flexível
* Sugerir ajustes na estrutura do projeto

### Resolver alguma das issues abertas 

A melhor forma de colaborar é assumindo algum dos issues do projeto, e para isso basta:

1. Submeter através de um push, um novo [Pull Request](../pulls) com a solução implementada. O nome da branch do pull request deve referenciar o número da issue que está sendo tratada. Ex: 1-Ajustes_titulo_sumario
