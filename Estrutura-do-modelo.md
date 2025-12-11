Esses são os diretórios e principais arquivos existentes no modelo, bem como uma breve explicação. O usuário poderá seguir essa estrutura, ou adicionar novos elementos, de acordo com a sua necessidade.

# Diretórios do modelo

Esses são os diretórios existentes no modelo, juntamente com sua descrição/objetivos.

| Diretório                                             | Descrição/Objetivo |
| ----------------                                      | ------------------ |
| [`1-pre-textuais`](../blob/master/1-pre-textuais)     |  Diretório que contém os elementos pré textuais do documento, como capa, folhas de rosto e aprovação, epígrafe, etc. |
| [`2-textos`](../blob/master/2-textos)                 |  Diretório que contém os elementos principais do texto, como introdução, desenvolvimento, conclusão, etc. |
| [`3-pos-textuais`](../blob/master/3-pos-textuais)     |  Diretório que contém os elementos pós textuais do documento, como referências bibliográficas, anexos, glossário, etc. |
| [`config`](../blob/master/config)                     |  Diretório que contém os arquivos de configuração utilizados no modelo. |
| [`figuras`](../blob/master/figuras)                   |  Diretório que contém os arquivos de imagem do projeto do usuário que utiliza o modelo.|
| [`figuras/modelo`](../blob/master/figuras/modelo) |  Diretório que contém os arquivos de imagem do próprio modelo. Atualmente só contém o logo utilizado na capa. |
| [`metadados`](../blob/master/metadados)               |  Diretório que contém arquivos que podem ser incluídos no texto, como a ficha catalográfica, anexos e apéndices.|

# Principais arquivos

Esses são os principais arquivos existentes no modelo, juntamente com sua descrição/objetivos e se tem necessidade ou não de serem alterados. 

> [!IMPORTANT]
> Mesmo que algum elemento do modelo esteja marcado como "Não precisa ser alterado diretamente", é importante lembrar que o modelo é aberto e qualquer alteração pode ser feita pelo autor, para atender as suas necessidades. Por exemplo, caso o projeto não tenha um co-orientador, basta remover esses elementos nos locais onde essa informação aparece (como a capa, folhas de rosto e de aprovação, etc).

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
| [`2-textos/referencial_teorico.tex`](../blob/master/2-textos/referencial_teorico.tex) | Sim | É um indicado como item necessário no manual do SIBI (na Seção 3.2.2 PARTE TEXTUAL), e deve ser alterada para comportar a introdução do seu trabalho. Tem uma estrutura de exemplo, que costuma ser utilizada em trabalhos acadêmicos. |
| [`2-textos/metodologia.tex`](../blob/master/2-textos/metodologia.tex) | Sim | Apesar de não ser indicado como item necessário no manual do SIBI (na Seção 3.2.2 PARTE TEXTUAL), é sugerido que seja usado e alterado para comportar um detalhamento da metodologia utilizada no trabalho. Essa seção é comum em trabalhos acadêmicos. |
| [`2-textos/desenvolvimento.tex`](../blob/master/2-textos/desenvolvimento_trabalho.tex) | Sim | É indicado como item necessário no manual do SIBI (na Seção 3.2.2 PARTE TEXTUAL), e deve ser alterada para comportar o desenvolvimento do seu trabalho. |
| [`2-textos/conclusao.tex`](../blob/master/2-textos/conclusao.tex) | Sim | É indicada como item necessário no manual do SIBI (na Seção 3.2.2 PARTE TEXTUAL), e deve ser alterada para comportar a conclusão do seu trabalho. |
| [`3-pos-textuais/glossario.tex`](../blob/master/3-pos-textuais/glossario.tex) | Sim |  É um elemento opcional, mas se for escolhido para ser utilizado, deve ser customizado com os termos e descrições necessárias. |
| [`3-pos-textuais/apendice-a.tex`](../blob/master/3-pos-textuais/apendice-a.tex) | Sim |  É um elemento opcional, mas se for escolhido para ser utilizado, deve ser customizado com conteudo desenvolvido pelo proprio autor. O apendice-c traz informações técnicas do modelo e exemplos de elementos LaTeX comunmente utilizados, como imagens, tabelas e etc.|
| [`3-pos-textuais/apendice-b.tex`](../blob/master/3-pos-textuais/apendice-b.tex) | Sim |  É um elemento opcional, mas se for escolhido para ser utilizado, deve ser customizado com conteudo desenvolvido pelo proprio autor. O apendice-b traz um exemplo de documento inserido como um pdf no projeto. |
| [`3-pos-textuais/apendice-c.tex`](../blob/master/3-pos-textuais/apendice-c.tex) | Sim |  É um elemento opcional, mas se for escolhido para ser utilizado, deve ser customizado com conteudo desenvolvido pelo proprio autor. O apendice-c traz um exemplo de apendice criado como um LaTeX no projeto. |
| [`3-pos-textuais/anexo-a.tex`](../blob/master/3-pos-textuais/anexo-a.tex) | Sim |  É um elemento opcional, mas se for escolhido para ser utilizado, deve um conteúdo que não foi criado pelo proprio autor. O anexo-a traz um exemplo de documento inserido como um pdf no projeto. |
| [`3-pos-textuais/indice.tex`](../blob/master/3-pos-textuais/indice.tex) | Não |  É um elemento opcional, e se for escolhido não precisa sercustomizado. Seu conteudo é criado no proprio texto através de marcações feitas com o uso do pacote [imakeidx](Pacote-imakeidx). |
| [`3-pos-textuais/referencias_bibliograficas.bib`](../blob/master/3-pos-textuais/referencias_bibliograficas.bib) | Sim | Esse arquivo contem as definições BibTex que serão utilizadas durante as citações do texto. Esses dados, uma vez citados no textos,  são o insumo para a seção de referência bibliográfica do trabalho |
| [`3-pos-textuais/referencias.tex`](../blob/master/3-pos-textuais/referencias.tex) | Não |  É um elemento obrigatório, mas será criado automaticamente a partir das citações feitas no texto, pelo pacote [citation-style-language](Pacote-citation-style-language). Não deve ser modificado. |
| [`config/configuracoes.tex`](../blob/master/config/configuracoes.tex) | Não | Esse arquivo contém a maioria das declarações e configurações de pacotes utilizados no modelo. Uma lista detalhada pode sobre esse pacotes pode ser visto na parte de [Pacotes e comandos utilizados na formatação do modelo](Pacotes-e-Comandos-utilizados-na-formatação) dessa wiki. Tipicamente não precisa ser modificado, pois todas as configurações necessárias oara versão atual do modelo, já vem configuradas por padrão. |
| [`config/estilo-indice.ist`](../blob/master/config/estilo-indice.ist) | Não | Esse define o estilo utilizado no índice, e foi criado basicamente para adicionar a letra em negrito de cada agrupamento de ítens do índice. Tipicamente não precisa ser modificado, pois todas as configurações necessárias para versão atual do modelo, já vem configurada por padrão. |
| [`config/informacoes_gerais.tex`](../blob/master/config/informacoes_gerais.tex) | Sim | Contem as informações básicas do trabalho, deve ser modificada e essas informações serão aplicadas em diversos elementos do trabalho como Capa, Folhas de Rosto e aprovação, dentre outras |
| [`config/template-ibict-completo-20251112.csl`](../blob/master/config/template-ibict-completo-20251112.csl) | Não | Esse arquivo contem a definição do estilo CSL usado nas citações e nas referências bibliográficas, e não precisa ser modificado (a menos que se deseje atualizar para uma versão mais nova). O pacote não realiza o download desses arquivos, e ele precisou ser adicionado no modelo. |
| [`figuras/electrical_process.pdf`](../blob/master/figuras/electrical_process.pdf) | Sim | É só uma imagem de exemplo, e deve ser removida do projeto |
| [`figuras/fluxo_fsp.pdf`](../blob/master/figuras/fluxo_fsp.pdf) | Sim | É só uma imagem de exemplo, e deve ser removida do projeto |
| [`figuras/metodologia.pdf`](../blob/master/figuras/metodologia.pdf) | Sim | É só uma imagem de exemplo, e deve ser removida do projeto |
| [`figuras/mlapplications.pdf`](../blob/master/figuras/mlapplications.pdf) | Sim | É só uma imagem de exemplo, e deve ser removida do projeto |
| [`figuras/modelo/logo_jacurutu.svg`](../blob/master/figuras/modelo/logo_jacurutu.svg) | Não | É o arquivo original da logo do projeto Jacurutu. Deve ser removido. |
| [`figuras/modelo/logo_programa_capa.pdf`](../blob/master/figuras/modelo/logo_programa_capa.pdf) | Não | É um pdf da logo do programa (PPGI) usada na capa do projeto, não deve ser removida ou modificada. |
| [`figuras/modelo/logo_programa_capa.svg`](../blob/master/figuras/modelo/logo_programa_capa.svg) | Não | É o arquivo original da logo do programa (PPGI) usada na capa do projeto, deve ser removido. |
| [`figuras/modelo/logo_ufrj_capa.pdf`](../blob/master/figuras/modelo/logo_ufrj_capa.pdf) | Não | É um pdf da logo da UFRJ usada na capa do projeto, não deve ser removida ou modificada. |
| [`figuras/modelo/logo_ufrj_capa.svg`](../blob/master/figuras/modelo/logo_ufrj_capa.svg) | Não | É o arquivo original da logo da UFRJ usada na capa do projeto, deve ser removido. |
| [`metadados/NT-2-06.pdf`](../blob/master/metadados/NT-2-06.pdf) | Sim | esse arquivo deve ser removido. Se no trabalho for usado anexos, normalmente sera um documento inserido, e deve utilizar a pasta metadado também para essa finalidade. |
| [`metadados/ficha_catalografica.pdf`](../blob/master/metadados/ficha_catalografica.pdf) | Sim | deve ser substituída pelo pdf gerado no site https://fichacatalografica.sibi.ufrj.br/ do SIBI, responsável por criar as fichas catalográficas dos trabalhos da UFRJ |
| [`metadados/plano_revisao.pdf`](../blob/master/metadados/plano_revisao.pdf) | Sim | esse arquivo deve ser removido. Se no trabalho for usado apêndice, e no formato de documento inserido, e deve utilizar a pasta metadado também para essa finalidade. |