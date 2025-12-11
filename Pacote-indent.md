# Informações importantes
Pacote tem por objetivo igualar o comportamento das  intentações no documento. 

* Página do pacote: https://ctan.org/pkg/indent
* Implementação do pacote: https://ctan.org/tex-archive/macros/latex209/contrib/misc/indent.sty

> [!NOTE]
> Uma vez configurado, não é necessário realizar ajustes no texto. Essa ajuste já virá configurado por padrão

# Motivo da utilização
Os principais motivos da utilização do pacote se deu pelo fato do documentclass "report" (usado nesse modelo), ter comportamentos de identação diferenciado em alguns níveis de seção. A configuração poadão de indentação do documentclass report, faz com que o primeiro parágrafo de ums subseção não apareça indentado. O pacote indent faz com que todos os níveis tenham o mesmo comportamento de identação.

# Onde foi utilizado no modelo
A configuração foi feita no arquivo inicial de configurações: [`config/configuracao.tex`](../blob/master/config/configuracoes.tex) e não precisa realizar configurações no texto.

# Utilização básica

```tex
\usepackage{indent}  
```