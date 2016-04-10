#AULA BÁSICA SOBRE O BOOTSTRAP ![](https://vinyanalista.github.io/files/2015/07/bootstrap_0.jpg)
###Internet B

***

##CONTEÚDO ABORDADO
* O que é o Bootstrap?
* Estrutura
* Sistema de Grid
* Uso de botões, formulários, slide show e modal

### O que é o Bootstrap?
* O Bootstrap é um Framework JavaScript, CSS e HTML. 
* É o mais popular para o desenvolvimento de sites e aplicações web responsivas.
* Filosogia Mobile First

### ESTRUTURA
* Estrutura simples.
* O pacote possui três tipos diferentes de arquivos(CSS, JS, FONTS).
* CSS – Contém as folhas de estilo
* JS – Contém o JavaScript 
* FONTS – Contém as Fontes para os textos e os glyphicons

### GRID's
* O uso de grids é fundamental para se obter um bom projeto com o Bootstrap, proporcionando uma flexibilidade maior na hora de apresentar seu site para o usuário.
* Possui uma lógica fácil de compreender
* Possui o recurso de responsividade, tornando as páginas com visuais adaptáveis ao dispositivo que está sendo utilizado.
* Adapta-se a Desktops, Tablets e Celulares sem precisar criar diversas versões do mesmo site
* É organizado em 12 colunas com larguras iguais.

### GRID'S – COMO FUNCIONA?
* As linhas devem ser colocadas dentro de um **.container(largura fixa)** ou **.container-fluid(largura total)** para o alinhamento correto.
* Use **.row(linha)** para criar grupos horizontais de colunas.
* O conteúdo deve ser colocado dentro de **.col(colunas)**, e somente as **.col(colunas)** poder ser filhas imediatas da **.row(linha).**
* As **.row(linhas)** são compostas de até 12 **.col(colunas)**.
* Se houver mais de 12 **.col(colunas)** na mesma **.row(linha)**, as 12 primeiras **.col(colunas)** ficarão na primeira **.row(linha)**, as 12 segundas **.col(colunas)** na segunda **.row(linhas)** e assim por diante.
* Para tratar o comportamento das grids em cada dispositivo (Desktop, Tablet e Celular), utiliza-se as seguintes classes: **.col-lg-* (>=1200px)** para dispositivos grandes, **.col-md-* (>=992px)** para dispositivos médios, **.col-sm-* (>=768px)** para dispositivos pequenos.

* `<div class="container">`
* `      <div class="row">`
* `          <div class="col-md-12"></div>`
* `     </div>`
* `</div>`




### BOTÕES
* Parar chamar o botão, é necessário aplica a classe **.btn**
* Existe vários estilos para os botões: **.default, .primary, .info, .success, .danger**
* Possui um tamanho padrão, mas também pode ser modificado usando: **.btn-lg, .btn-md, .btn-mg, .btn-xs**


*                    `<button class="btn btn-default" type="button">Padrão</button>`
*                    `<button class="btn btn-primary" type="button">Primary</button>`
*                    `<button class="btn btn-info" type="button">Info</button>`
*                   `<button class="btn btn-success" type="button">Success</button>`
*                   `<button class="btn btn-danger" type="button">Danger</button>`


### FORMULÁRIOS
* Formulários são chamados pela classe .form-group
* Formulários em linha: classe .form-inline
* Formulários na horizontal: classe .form-horizontal

*                     `<form class="form-horizontal">`
*                        `<div class="form-group">`
*                            `<label for="nome">Nome</label>`
*                            `<input type="text" class="form-control" id="nome" placeholder="Fulano">`
*                        `</div>`
*                        `<div class="form-group">`
*                            `<label for="sobrenome">Sobrenome</label>`
*                            `<input type="text" class="form-control" id="sobrenome" placeholder="De Tal">`
*                        `</div>`
*                        `<div class="checkbox">`
*                            `<label>`
*                                `<input type="checkbox"> M`
*                            `</label>`
*                            `<label>`
*                                `<input type="checkbox"> F`
*                            `</label>`
*                        `</div>`
*                        `<button type="submit" class="btn btn-default">Enviar</button>`
*                    `</form>`


### TABELAS
* Tabelas são chamados pela classe **.table**
* As tabelas possuem vários tipos de estilos tais como, **.table-striped**(linhas listradas), **.table-borderead**(adiciona borda em toda tabela), **.table-hover**(foca a linha ao passar o mouse) e **.table-condensed**(adiciona borda apenas na parte inferior da linha).

* `<table class="table table-borderead">`
*                        `<thead>`
*                            `<tr>`
*                                `<th>Nome</th>`
*                                `<th>Sobrenome</th>`
*                                `<th>Idade</th>`
*                            `</tr>`
*                        `</thead>`
*                        `<tbody>`
*                            `<tr>`
*                                `<td>Nome</td>`
*                                `<td>Sobrenome</td>`
*                                `<td>Idade</td>`
*                            `</tr>`
*                            `<tr>`
*                               `<td>Nome</td>`
*                                `<td>Sobrenome</td>`
*                                `<td>Idade</td>`
*                            `</tr>`
*                            `<tr>`
*                                `<td>Nome</td>`
*                                `<td>Sobrenome</td>`
*                                `<td>Idade</td>`
*                            `</tr>`
*                        `</tbody>`
*                    `</table>`