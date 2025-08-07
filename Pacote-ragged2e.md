# Informações importantes
Pacote utilizado para realizar alinhamentos mais elaborados de texto, incluindo trechos de textos justificados.

* Página do pacote: [https://ctan.org/pkg/hyphenat
* Manual do pacote: http://mirrors.ctan.org/macros/latex/contrib/ragged2e/ragged2e.pdf
> [!NOTE]
> Esse recurso já vem configurado e com isso não é necessário realizar configurações no texto de quem utiliza o template, a não ser que queira utilizar esse tipo de recurso em outro ponto do seu próprio texto.

> [!NOTE]
> Pode ser configurado para ser utilizado em todo o texto, em blocos definidos pelos comandos \begin{justify} e \end{justify}, ou apenas em um trecho de textos específico através do comando \justifying.


# Motivo da utilização
Para atender a formatação do texto das folhas de rosto e de aprovação do template, conforme exemplos do anexo do manual.

# Seção atendida do manual

* Seção 3.2.1.1.1 - Folha de rosto, do Manual (Edição 8), 23
* Seção 3.2.1.1.2 - Folha de aprovação, do Manual (Edição 8), 24
* ANEXO B - FOLHA DE ROSTO, do Manual (Edição 8), 116
* ANEXO D- FOLHA DE APROVAÇÃO, do Manual (Edição 8), 118


# Onde foi utilizado no template
No template foram utilizados nas elementos pré-textuais das folhas de rosto e de aprovação: 

* [`1-pre-textuais/folha_aprovacao.tex`](../blob/master/1-pre-textuais/folha_aprovacao.tex); 
* [`1-pre-textuais/folha_rosto.tex`](../blob/master/1-pre-textuais/folha_rosto.tex);

# Utilização básica

```tex
%Exemplo de utilização na folha de rosto
\epigraph{\normalsize\justifying\nohyphens{\@textofolharosto}}
```