# Informações importantes
Pacote utilizado para incluir pdfs no texto.

* Página do pacote: https://ctan.org/pkg/pdfpages
* Manual do pacote: http://mirrors.ctan.org/macros/latex/contrib/pdfpages/pdfpages.pdf

> [!NOTE]
> Já vem configurado por padrão, não é necessário realizar ajustes no texto.

# Motivo da utilização
O site da SIBI que cria a ficha catalográfica, já gera essa informação em formato PDF. A maneira mais simples para adicionar esse documento ao trabalho é apenas incluir esse PDF criado pelo site da SIBI no documento que está sendo criado. O pacote pdfpages permite esse tipo de inclusão, onde é possível adicionar uma página PDF inteira no seu texto.

Caso seja necessário incluir um pdf, mas em um contexto de uma imagem, como um gráfico por exemplo, o pacote graphicx já resolve esse problema.

Esse recurso também poderá ser utilizado durante outros momentos no texto (a depender da necessidade de cada um). Um exemplo seria durante a inclusão de documentos na parte pós textual, como anexos e apêndices. 

# Seção atendida do manual
* Anexo C - Ficha Catalográfica, do Manual (Edição 8), página 117

# Onde foi utilizado no template
A configuração foi feita no arquivo inicial de configurações: [`config/configuracao.tex`](../blob/master/config/configuracoes.tex) e não precisa realizar configurações no texto.

Para adicionaa sua ficha catalográfica, basta substituir a existente na pasta metadados: [`metadados/ficha_catalografica.pdf`](../blob/master/metadados/ficha_catalografica.pdf)

# Utilização básica

```tex
\usepackage{pdfpages} % Permite modificar a numeração dos contadores

% Comando remove a reinicialização da numeração de cada contador, para cada capítulo
\includepdf{metadados/ficha_catalografica.pdf}
```