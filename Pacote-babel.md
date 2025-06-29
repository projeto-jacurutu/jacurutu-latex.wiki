# Informações importantes
Pacote tem por objetivo internacionalizar um documento. Sua utilização normalmente já traduz saídas de vários comandos nativos e de outros pacotes que assumem o uso desse pacote como um pré-requisito. Ex: Ao utilizar o pacote babel, com o idioma em Brasil português (brazilian), o comando \listoffigures irá imprimir o seu título em português brasileiro.

* Página do pacote: https://ctan.org/pkg/babel
* Manual do pacote: http://mirrors.ctan.org/macros/latex/required/babel/base/babel.pdf

> [!NOTE]
> Uma vez configurado, não é necessário realizar ajustes no texto. Essa ajuste já virá configurado por padrão

# Motivo da utilização
Os principais motivos da utilização do pacote são para a internacionalização do documento, bem como de comandos nativos e de outros pacotes que utilizam babel no processo de internacionalização, quando na ajuda com a separação de sílabas do texto (hifenização).

# Onde foi utilizado no template
A configuração foi feita no arquivo inicial de configurações: [`config/configuracao.tex`](../blob/master/config/configuracoes.tex) e não precisa realizar configurações no texto.

# Utilização básica

```tex
\usepackage[brazilian]{babel}  
```