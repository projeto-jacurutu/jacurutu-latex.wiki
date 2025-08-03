# Informações importantes
Pacote utilizado para criar blocos de epígrafe (citações diretas com dados informações do autor) com textos recuados. 

O recurso do texto recuado também foi utilizado em outros lugares do template, como nas folhas de rosto e de aprovação.

* Página do pacote: [https://ctan.org/pkg/epigraph](https://ctan.org/pkg/epigraph)
* Manual do pacote: http://mirrors.ctan.org/macros/latex/contrib/epigraph/epigraph.pdf
> [!NOTE]
> Esse recurso já vem configurado e com isso não é necessário realizar configurações no texto de quem utiliza o template, a não ser que queira utilizar esse tipo de recurso em outro ponto do seu próprio texto.

# Motivo da utilização
Para atender a formatação de textos recuados em estilo de bloco.

# Seção atendida do manual

* Seção 3.2.1.1.1 - Folha de rosto, do Manual (Edição 8), 23
* Seção 3.2.1.1.2 - Folha de aprovação, do Manual (Edição 8), 24
* Seção 3.2.1.2.2 - Dedicatória, do Manual (Edição 8), página 26
* Seção 3.2.1.2.4 - Epígrafe, do Manual (Edição 8), 27

# Onde foi utilizado no template
No template foram utilizados basicamente em elementos pré-textuais: 

* [`1-pre-textuais/dedicatoria.tex`](../blob/master/1-pre-textuais/dedicatoria.tex); 
* [`1-pre-textuais/epigrafe.tex`](../blob/master/1-pre-textuais/epigrafe.tex); 
* [`1-pre-textuais/folha_aprovacao.tex`](../blob/master/1-pre-textuais/folha_aprovacao.tex); 
* [`1-pre-textuais/folha_rosto.tex`](../blob/master/1-pre-textuais/folha_rosto.tex);

# Utilização básica

```tex
%Exemplo de utilização na dedicatória
\epigraph{\normalsize Dedico esse trabalho ao meus pais, por todo amor, dedicação e compreensão. Amo vocês.}
```