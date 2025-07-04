Esses são os diretórios e principais arquivos existentes no template, bem como uma breve explicação. O usuário poderá seguir essa estrutura, ou adicionar novos elementos, de acordo com a sua necessidade.

# Diretórios do template

Esses são os diretórios existentes no template, juntamente com sua descrição/objetivos.

| Diretório                                             | Descrição/Objetivo |
| ----------------                                      | ------------------ |
| [`1-pre-textuais`](../blob/master/1-pre-textuais)     |  Diretório que contém os elementos pré textuais do documento, como capa, folhas de rosto e aprovação, epígrafe, etc. |
| [`2-textos`](../blob/master/2-textos)                 |  Diretório que contém os elementos principais do texto, como introdução, desenvolvimento, conclusão, etc. |
| [`3-pos-textuais`](../blob/master/3-pos-textuais)     |  Diretório que contém os elementos pós textuais do documento, como referências bibliográficas, anexos, glossário, etc. |
| [`config`](../blob/master/config)                     |  Diretório que contém os arquivos de configuração utilizados no template. |
| [`figuras`](../blob/master/figuras)                   |  Diretório que contém os arquivos de imagem do projeto do usuário que utiliza o template.|
| [`figuras/template`](../blob/master/figuras/template) |  Diretório que contém os arquivos de imagem do próprio template. Atualmente só contém o logo utilizado na capa. |
| [`metadados`](../blob/master/metadados)               |  Diretório que contém arquivos que podem ser incluídos no texto, como a ficha catalográfica, anexos e apéndices.|

# Principais arquivos

Esses são os principais arquivos existentes no template, juntamente com sua descrição/objetivos e se tem necessidade ou não de serem alterados.

> [!IMPORTANT]
> O detalhamento sobre quais os arquivos obrigatórios e opcionais do documento, estão disponíveis no [Manual para elaboração e normalização de trabalhos acadêmicos do SIBI](https://drive.google.com/file/d/1IfNy51_qMf8cXEabOlm1U6zMXcH10FWL/view?usp=sharing), nas Seções: 3 ESTRUTURA DO TRABALHO ACADÊMICO; 3.1.1 Capa; 3.2.1.1 Elementos essenciais, 3.2.1.2 Elementos opcionais e 3.2.3 PARTE PÓS-TEXTUAL 

| Diretório | Precisa alterar? | Descrição/Objetivo |
|---------  | :--------------: |---------------     |
| [`documento.tex`](../blob/master/) | Não | É o principal arquivo LaTeX e espinha dorsal do projeto. Se não for alterado, terá a mesma estrutura do modelo, mas elementos de texto podem/devem ser incluídos ou removidos através desse documento. Esse é o documento LaTeX do projeto que deve ser compilado. |
| [`1-pre-textuais/capa.tex`](../blob/master/1-pre-textuais/capa.tex) | Não | É um elemento obrigatório, e pode ser customizado pelo arquivo de configuração de [`config/informacoes_gerais.tex`](../blob/master/config/informacoes_gerais.tex), não precisa ser alterado diretamente. |
| [`1-pre-textuais/folha_rosto.tex`](../blob/master/1-pre-textuais/folha_rosto.tex) | Não | É um elemento obrigatório, e pode ser customizado pelo arquivo de configuração de [`config/informacoes_gerais.tex`](../blob/master/config/informacoes_gerais.tex), não precisa ser alterado diretamente. |
| [`1-pre-textuais/ficha_catalografica.tex`](../blob/master/1-pre-textuais/ficha_catalografica.tex) | Não | É um elemento obrigatório, e pode ser customizado substituindo o arquivo [`metadados/ficha_catalografica.pdf`](../blob/master/metadados/ficha_catalografica.pdf), disponível na pasta de [`metadados`](../blob/master/metadados). Sendo assim, não precisa ser alterado diretamente. |
| [`1-pre-textuais/folha_aprovacao.tex`](../blob/master/1-pre-textuais/folha_aprovacao.tex) | Não | É um elemento obrigatório, e pode ser customizado pelo arquivo de configuração de [`config/informacoes_gerais.tex`](../blob/master/config/informacoes_gerais.tex), não precisa ser alterado diretamente. |
| [`1-pre-textuais/dedicatoria.tex`](../blob/master/1-pre-textuais/dedicatoria.tex) | Sim | É um elemento opcional, mas se for escolhido para ser utilizado, deve ser customizado com a dedicatória do trabalho |
| [`1-pre-textuais/agradecimentos.tex`](../blob/master/1-pre-textuais/agradecimentos.tex) | Sim | É um elemento opcional, mas se for escolhido para ser utilizado, deve ser customizado com o agradecimento do trabalho |
| [`1-pre-textuais/epigrafe.tex`](../blob/master/1-pre-textuais/epigrafe.tex) | Sim | É um elemento opcional, mas se for escolhido para ser utilizado, deve ser customizado com a epígrafe do trabalho |
| [`1-pre-textuais/resumo.tex`](../blob/master/1-pre-textuais/resumo.tex) | Sim  | É um elemento obrigatório, e deve ser customizado diretamente no arquivo. |
| [`1-pre-textuais/abstract.tex`](../blob/master/1-pre-textuais/abstract.tex) | Sim | É um elemento obrigatório, e deve ser customizado diretamente no arquivo. |
| [`1-pre-textuais/lista_figuras.tex`](../blob/master/1-pre-textuais/lista_figuras.tex) | Não | É um elemento opcional (mas fortemente recomendado), mas se for escolhido para ser utilizado, será criado automaticamente a partir das figuras inseridas no texto. Não deve ser customizado. |
| [`1-pre-textuais/lista_tabelas.tex`](../blob/master/1-pre-textuais/lista_tabelas.tex) | Não | É um elemento opcional (mas fortemente recomendado), mas se for escolhido para ser utilizado, será criado automaticamente a partir das tabelas inseridas no texto. Não deve ser customizado. |
| [`1-pre-textuais/lista_siglas.tex`](../blob/master/1-pre-textuais/lista_siglas.tex) | Sim | É um elemento opcional, mas se for escolhido para ser utilizado, deve ser customizado diretamente no arquivo |
| [`1-pre-textuais/sumario.tex`](../blob/master/1-pre-textuais/sumario.tex) | Não | É um elemento obrigatório, mas será criado automaticamente a partir das Seções definidas no texto. Não deve ser modificado. |
| [`2-textos/introducao.tex`](../blob/master/2-textos/introducao.tex) | Sim | É indicada como item necessário no manual do SIBI (na Seção 3.2.2 PARTE TEXTUAL), e deve ser alterada para comportar a introdução do seu trabalho. Tem uma estrutura de exemplo, que costuma ser utilizada em trabalhos acadêmicos. |
| [`2-textos/trabalhos_relacionados.tex`](../blob/master/2-textos/trabalhos_relacionados.tex) | Sim | Apesar de não ser indicado como item necessário no manual do SIBI (na Seção 3.2.2 PARTE TEXTUAL), é sugerido que seja usado e alterado para comportar os trabalhos que tem similaridades, explicitando quais são as principais igualdades e difereças. Essa seção é tipicamente utilizada em trabalhos acadêmicos. |
| [`2-textos/referencial_teorico.tex`](../blob/master/2-textos/referencial_teorico.tex) | Sim | É um indicado como item necessário no manual do SIBI (na Seção 3.2.2 PARTE TEXTUAL), e deve ser alterada para comportar a introdução do seu trabalho. Tem uma estrutura de exemplo, que costuma ser utilizada em trabalhos acadêmicos. |
| [`2-textos/proposta_de_pesquisa.tex`](../blob/master/2-textos/proposta_de_pesquisa.tex) | Sim | Apesar de não ser indicado como item necessário no manual do SIBI (na Seção 3.2.2 PARTE TEXTUAL), é sugerido que seja usado e alterado para comportar elementos como: Questões de pesquisa; Objetivo principal; e Contribuições esperadas. Essa seção é tipicamente utilizada em trabalhos acadêmicos, e o exemplo do template possui uma estrutura que também é comumente usada. |
| [`2-textos/metodologia.tex`](../blob/master/2-textos/metodologia.tex) | Sim | Apesar de não ser indicado como item necessário no manual do SIBI (na Seção 3.2.2 PARTE TEXTUAL), é sugerido que seja usado e alterado para comportar um detalhamento da metodologia utilizada no trabalho. Essa seção é comum em trabalhos acadêmicos. |
| [`2-textos/desenvolvimento_trabalho.tex`](../blob/master/2-textos/desenvolvimento_trabalho.tex) | Sim | É indicado como item necessário no manual do SIBI (na Seção 3.2.2 PARTE TEXTUAL), e deve ser alterada para comportar o desenvolvimento do seu trabalho. |
| [`2-textos/experimentos.tex`](../blob/master/2-textos/experimentos.tex) | Sim | Apesar de não ser indicado como item necessário no manual do SIBI (na Seção 3.2.2 PARTE TEXTUAL), é sugerido que seja usado e alterado para comportar um detalhamento dos experimentos realizados no trabalho. Essa seção é comum em trabalhos acadêmicos. |
| [`2-textos/resultados.tex`](../blob/master/2-textos/resultados.tex) | Sim | Apesar de não ser indicado como item necessário no manual do SIBI (na Seção 3.2.2 PARTE TEXTUAL), é sugerido que seja usado e alterado para comportar um detalhamento dos resultados dos experimentos do trabalho. Essa seção é comum em trabalhos acadêmicos, quando existe uma seção de experimentos. |
| [`2-textos/conclusao.tex`](../blob/master/2-textos/conclusao.tex) | Sim | É indicada como item necessário no manual do SIBI (na Seção 3.2.2 PARTE TEXTUAL), e deve ser alterada para comportar a conclusão do seu trabalho. |
| [`3-pos-textuaisinstituto-brasileiro-de-informacao-em-ciencia-e-tecnologia-abnt.csl`](../blob/master/3-pos-textuaisinstituto-brasileiro-de-informacao-em-ciencia-e-tecnologia-abnt.csl) | Não | Esse arquivo contem a definição do estilo CSL usado nas citações e nas referências bibliográficas, e não precisa ser modificado (a menos que se deseje atualizar para uma versão mais nova). O pacote não realiza o download desses arquivos, e ele precisou ser adicionado no template. Escolheu-se deixar todos os arquivos relacionados com Referências bibliográficas juntos, na pasta de [`3-pos-textuais`](../blob/master/3-pos-textuais) |
| [`3-pos-textuaisreferencias_bibliograficas.bib`](../blob/master/3-pos-textuaisreferencias_bibliograficas.bib) | Não | Esse arquivo contem as definições BibTex que serão utilizadas durante as citações do texto. Esses dados, uma vez citados no textos,  são o insumo para a seção de referência bibliográfica do trabalho |
| [`3-pos-textuaisreferencias.tex`](../blob/master/3-pos-textuais/referencias.tex) | Não |  É um elemento obrigatório, mas será criado automaticamente a partir das citações feitas no texto, pelo pacote [[citation-style-language|Pacote-citation-style-language]]. Não deve ser modificado. |
| [`config/config/configuracoes.tex`](../blob/master/config/config/configuracoes.tex) | Não | |
| [`config/informacoes_gerais.tex`](../blob/master/config/informacoes_gerais.tex) | Não | |
| [`figuras/metodologia.png`](../blob/master/figuras/metodologia.png) | Não | É só uma imagem de exemplo, e deve ser removida do projeto |
| [`figuras/mlapplications.png`](../blob/master/figuras/mlapplications.png) | Não | É só uma imagem de exemplo, e deve ser removida do projeto |
| [`figuras/template/logo_capa.svg`](../blob/master/figuras/template/logo_capa.svg) | Não | É a imagem da capa do projeto, não deve ser removoda ou modificada. |
| [`metadados/ficha_catalografica.pdf`](../blob/master/metadados/ficha_catalografica.pdf) | Sim | deve ser substituída pelo pdf gerado no site https://fichacatalografica.sibi.ufrj.br/ do SIBI, responsável por criar as fichas catalográficas dos trabalhos da UFRJ |