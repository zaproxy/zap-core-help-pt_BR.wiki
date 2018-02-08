# Tela de Entrada de opções para Vetores de Varredura Ativa #

Esta tela permite que você configure a entrada de vetores para [varredura ativa][] .
Estes são os elementos que a varredura ativa irá atacar.
Varrer todos os elementos disponíveis vai demorar mais, mas não varrer alguns deixará escapar algumas vulnerabilidades.

### Alvos injetáveis ###

Os elementos de request que o scanner ativo terá como alvo:

#### URL Query String & Data Driven Nodes ####

Par de valores-chave na URL query, ou seja, depois do '?' `?`.
If there are no query parameters then an arbitrary one will be tested. If [Data Driven Nodes][] are defined within a Context they will be tested.

#### Dados do POST ####

Key value pairs in the request POST data.

#### Caminho da URL ####

Path elements in the request URL, ie the elements separated by `/`.

#### Cabeçalhos HTTP ####

Request HTTP Headers.

##### Todas as solicitações #####

Allows to scan the HTTP Headers of all requests. Not just requests that send parameters, through the query or request body.

#### Dados do cookie ####

Request cookies.

### Janelas de entrada de vetor ###

The data formats that the active scanner will target:

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Dados multipart de formul&aacute;rios</td>
   <td></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>atributos/tag XML</td>
   <td></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>JSON</td>
   <td></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Google Web Toolkit</td>
   <td></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>id/filtro OData</td>
   <td></td>
  </tr> 
 </tbody>
</table>

### Habilitar entrada de vetores em scripts ###

If this option is selected then the active scanner will use any enabled script input vectors.
Script input vectors are scripts which you have written or imported into ZAP and allow you to target elements which are not supported by default.

Esta tela também permite a você configurar os parâmetros a serem ignorados pela varredura ativa.

## Leia também ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiOverview" rel="nofollow">Vis&atilde;o geral da UI</a></td>
   <td>para uma vis&atilde;o geral da interface do usu&aacute;rio</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiDialogsOptionsOptions" rel="nofollow">Di&aacute;logos das op&ccedil;&otilde;es</a></td>
   <td>para detalhes das outras telas de di&aacute;logos de op&ccedil;&otilde;es</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiDialogsOptionsAscaninput" rel="nofollow">Vetores de entrada de varredura ativa</a></td>
   <td></td>
  </tr> 
 </tbody>
</table>


[varredura ativa]: HelpStartConceptsAscan
[Data Driven Nodes]: HelpStartConceptsDdc