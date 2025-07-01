# Informações importantes
Pacote tem por objetivo disponibilizar da melhor forma possível, URLs no texto (inclusive criando links externos).

* Página do pacote: https://ctan.org/pkg/url
* Manual do pacote: https://br.mirrors.cicku.me/ctan/macros/latex/contrib/url/url.pdf

> [!NOTE]
> Uma vez configurado, não é necessário realizar ajustes para a sua utilização. Essa ajuste já virá configurado por padrão.

# Motivo da utilização
Os principais motivos da utilização é ter uma melhor apresentação no texto para URLs, bem como criar links com endereços externos.

# Onde foi utilizado no template
A configuração foi feita no arquivo inicial de configurações: [`config/configuracao.tex`](../blob/master/config/configuracoes.tex) e não precisa realizar configurações no texto.

# Utilização básica

## Durante a sua configuração

```tex
\usepackage{opensans}   
```

## Um exemplo de uso
```tex
Também foi criado um DOI para identificar univocamente essa implementação. A ferramenta Zenodo \cite{zenodo} foi utilizada para essa finalidade. O DOI criado foi o \textbf{10.5281/zenodo.15048153} \footnote{A última versão da implementação do trabalho pode ser acessada em: \url{https://doi.org/10.5281/zenodo.15048153}}.
```