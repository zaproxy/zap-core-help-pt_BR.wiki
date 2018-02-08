# Diálogo Acrescentar Alerta #

Esta caixa de diálogo permite que você manualmente adicione ou altere um [alerta][] associado a uma request específica.


## Campos ##

A caixa de diálogo possui os seguintes campos:

### Tipo ###

O tipo do alerta é um campo 'pull down' que permite a você selecionar um conjunto de tipos de problemas já definidos.
Você também pode inserir seu próprio texto ou alterar o texto de um dos itens selecionados.
If you select one of the existing types then the Description, Solution and Other Info fields will be populated with text associated with the item you chose.

### Risco ###

Um campo pull down que permite a você especificar o grau de risco:

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Informativo</td>
   <td></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Baixo</td>
   <td></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>M&eacute;dio</td>
   <td></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Alto</td>
   <td></td>
  </tr> 
 </tbody>
</table>

### Confiança ###

Um campo pull down que permite a você especificar seu grau de confiança sobre a validade das conclusões:

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Falso Positivo</td>
   <td>para problemas em potencial que mais tarde voc&ecirc; n&atilde;o considerar&aacute; explor&aacute;veis</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Baixo</td>
   <td>para problemas n&atilde;o confirmados</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>M&eacute;dio</td>
   <td>para problemas com os quais voc&ecirc; est&aacute; um tanto confiante</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Alto</td>
   <td>para descobertas nas quais voc&ecirc; tem quase certeza</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Confirmado</td>
   <td>problemas confirmados</td>
  </tr> 
 </tbody>
</table>

### Parâmetro ###

Um campo pull down que permite a você especificar a que parâmetro o problema está associado.
O campo é previamente preenchido com quaisquer parâmetros encontrados de URL ou formulário, mas você também pode inserir seu próprio nome de parâmetro.
Array parameters (in URL query component and `x-www-form-urlencoded` request body) are identified with its index. For example, for a request containing `choices[]=ChoiceA&choices[]=ChoiceB` the first parameter would be identified as `choices[0]` and the second as `choices[1]`.

### Descrição ###

A general description of the type of issue found.
Isto é preenchido quando você seleciona um dos tipos predefinidos, mas você também pode alterá-lo conforme necessário.
Observe que as alterações feitas serão perdidas se você selecionar outro tipo.

### Outras informações ###

Information specific to the particular issue you have found.
This is not prepopulated.

### Solução ###

Recommendations about how to fix the issue.
This is populated when you select one of the predefined types, but you can also change it as required.
Note that any changes you make will be lost if you select another type.

### Referência ###

One or more URLs pointing to more information on the internet about the selected type of alert.
This is populated when you select one of the predefined types, but you can also change it as required.
Note that any changes you make will be lost if you select another type.

## Acessado via ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiTabsHistory" rel="nofollow">Aba de hist&oacute;rico</a></td>
   <td>&laquo;Novo alerta...&raquo; item de menu de bot&atilde;o direito do mouse</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiTabsAlerts" rel="nofollow">Aba de alertas</a></td>
   <td>duplo clique em uma alerta existente</td>
  </tr> 
 </tbody>
</table>

## Leia também ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiOverview" rel="nofollow">Vis&atilde;o geral da interface do usu&aacute;rio</a></td>
   <td>para uma vis&atilde;o geral da interface do usu&aacute;rio</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiDialogsDialogs" rel="nofollow">Caixas de di&aacute;logo</a></td>
   <td>para obter detalhes das caixas de di&aacute;logo ou pop-ups </td>
  </tr> 
 </tbody>
</table>


[alerta]: HelpStartConceptsAlerts