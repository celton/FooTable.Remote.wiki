# Apresentação
Conhece o FooTable? 

Não? Conheça-o [aqui](http://fooplugins.github.io/FooTable/).

# Instalação

O projeto possui a versão do jQuery compatível (Já testei com versões superiores e é preciso realizar melhorias. Sinta-se a vontade para compatibilizá-lo ou para alterar para javascript nativo.

* jquery-1.12.0.js
* footable-3.0.10.js
* footable-3.0.10-extend.js (Precisa muito ser descolado do jQuery - E é fácil. Com tempo o farei)
* site.js (Esse eu gostaria de incorporar ao extend)
* Precisa dos arquivos CSS que estão no projeto

```html
<table id="grid" class="table table-hover" data-url="/Home/Consultar/" data-sorting="true" data-sidx="Nome" data-sord="ASC"></table>
```

## Inicialização

```javascript
var options = {
    "showToggle": true,
    "columns": [
        { "name": "Id", "title": "Id", "visible": false, "sortable": false, }, //Não exibo o id em nenhum momento
        { "name": "Nome", "title": "Nome", "sortable": true, "style": "width:200px" }, //Abaixo, em breakpoints, as classes do bootstrap para não exibir
        { "name": "Descricao", "title": "Descrição", "breakpoints": "xs sm", "sortable": true, "style": "width:300px" },//Forma de implementar o estilo
        { "name": "Acao", "title": "", "sortable": false, style: { "text-align": "center", "width": "100px" } } //Outra forma de implementar o estilo
    ],
};

var controls = '                <br/><br/>';
controls += '                   <button id="btnImprimirResumido" title="Relatório Resumido" type="button" class="Imprimir btn btn-warning" data-url="' + $("#hfImprimirResumido").val() + '">';
controls += '                       <span class="glyphicon glyphicon-tasks"></span>';
controls += '                    <span class="text-sm-btn">Imprimir Resumido</span>';
controls += '                </button>';
controls += '                   <button id="btnImprimirDetalhado" title="Relatório Detalhado" type="button" class="Imprimir btn btn-warning" data-url="' + $("#hfImprimirDetalhado").val() + '">';
controls += '                    <span class="glyphicon glyphicon-align-justify"></span>';
controls += '                    <span class="text-sm-btn">Imprimir Detalhado</span>';
controls += '                </button>';

FooTableExtend.Init("#grid", options, false, controls);
//FooTableExtend.Init("#grid", options, false); /*Essa linha é para quando não houver necessidade de adicionar controles abaixo do grid*/
```

## Chamar uma requisição para o servidor
```javascript
FooTableExtend.PostData("#grid", $("#grid").attr("data-url"), true, [], FooTableExtend.__gridRows, FooTableExtend.__gridPage, $("#grid").attr("data-sidx"), $("#grid").attr("data-sord"), true, "#grid");
```
