# Informações importantes
Pacote utilizada para definir as margens do documento.

* Página do pacote: https://ctan.org/pkg/geometry
* Manual do pacote: http://mirrors.ctan.org/macros/latex/contrib/geometry/geometry.pdf

> [!NOTE]
> Uma vez configurado, não é necessário realizar ajustes no texto. Essa ajuste já virá configurado por padrão

# Motivo da utilização
Formatar as margens do documento, no tamanho definido no manual do SIBI.

# Seção atendida do manual
* Seção 2.3 - MARGEM, do Manual (Edição 8), página 13

# Onde foi utilizado no template
A configuração foi feita no arquivo inicial de configurações: [`config/configuracao.tex`](../blob/master/config/configuracoes.tex) e não precisa realizar configurações extras no texto.

# Utilização básica

```tex
\usepackage[top=3cm,
            bottom=2cm,
            left=3cm,
            right=2cm]{geometry}
```