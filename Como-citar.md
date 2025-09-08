Se julgar que esse modelo foi importante durante produção do seu trabalho e quiser ajudar em sua divulgação, uma citação para esse modelo pode ser feita na seção de metodologia do seu trabalho. Para isso, pode ser utilizada algum desses formatos de citação:

## Citação bibtex

Uma citação em formato bibtex é a maneira mais simples para citar esse modelo. Basta adicionar a entrada bibitex que segue, no arquivo: [3-pos-textuais/referencias_bibliograficas.bib](../blob/master/3-pos-textuais/referencias_bibliograficas.bib), ajustando o valor campo urldate para a data de acesso do arquivo no formato ano/mes/dia. Ex.: urldate = {2025/08/31}
```tex
@software{Projeto_Jacurutu,
   author={Almeida, Saulo Andrade and Ribeiro, Tatiana de Sousa and da Silva, Mônica Ferreira and Marinho, Élton Carneiro},
   title={Projeto Jacurutu: um modelo guiado para elaboração de trabalhos acadêmicos da UFRJ},
   doi={10.5281/zenodo.16969842},
   url={https://doi.org/10.5281/zenodo.16969842},
   year={2015},
   urldate = {YYYY-MM-DD}
}
```

Em seguida basta citar o projeto, utilizando o comando \cite do LaTeX:
```tex
Esse trabalho utilizou o modelo de trabalho acadêmico mantido no Projeto Jacurutu \cite{Projeto_Jacurutu}\footnote{A última versão do modelo para trabalhos acadêmicos do Projeto Jacuruto pode ser acessada em: \url{https://doi.org/10.5281/zenodo.16969842}}.
```

## Citação texto plano

ALMEIDA, Saulo Andrade; RIBEIRO, Tatiana de Sousa; SILVA, Mônica Ferreira da; MARINHO, Élton Carneiro. Projeto Jacurutu: um modelo guiado para elaboração de trabalhos acadêmicos da UFRJ. Rio de Janeiro, 2025. DOI:10.5281/zenodo.16969842. Disponível em: https://doi.org/10.5281/zenodo.16969842. Acesso em: DD mês. YYYY.

_**Obs: Exemplo do formato da data de acesso:** 27 abr. 2025._
