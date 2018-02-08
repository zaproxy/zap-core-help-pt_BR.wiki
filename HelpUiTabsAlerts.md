# Aba de alertas #

A guia alertas mostrar os [alertas][] que surgiram durante a sessão. Os alertas são exibidos em uma árvore, em ordem de risco, no painel da esquerda, e o número total de alertas é mostrado embaixo de cada nó da árvore.

Selecionar um alerta com um clique irá exibir no painel da direita. Duplo clique num alerta exibirá a caixa de diálogo [Adicionar alerta][] que permitirá que você altere os detalhes do alerta.

## Filtragem de alertas ##

Os botões de filtro, exibidos imediatamente acima da árvore, permitem restringir os alertas a serem mostrados:

### ![target.png][] /  ![target-grey.png][]  Mostrar apenas URLs do Escopo / Mostrar todas as URLs ###

Permite mostrar apenas os alertas de URLs que estão no [escopo][].

### ![094.png][] / ![earth-grey.png][] Linkar / Deslinkar com seleção de Sites ###

Permite mostrar apenas os alertas do nó selecionado na [Aba de Sites][] .

**Nota:** Selecionar um filtro irá desativar os outros, porque eles são mutuamente exclusivos.

### ![018.png][]  Edit Alert ###

Will display the [Add Alert][Adicionar alerta] dialog which will allow you to change the alert details, for the selected alert.

**Note:** If multiple alerts are selected in the tree, the most recently selected item is edited.

## Menu do botão direito ##

Right clicking on a node will bring up a menu which will allow you to:

### Resend... ###

This will bring up the [Resend dialog][] which allows you to resend the request associated with the alert after making any changes to it that you want to.

## Leia também ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiOverview" rel="nofollow">Vis&atilde;o geral da interface do usu&aacute;rio</a></td>
   <td>para uma vis&atilde;o geral da interface do usu&aacute;rio</td>
  </tr> 
 </tbody>
</table>


[alertas]: HelpStartConceptsAlerts
[Adicionar alerta]: HelpUiDialogsAddalert
[target.png]: https://github.com/zaproxy/zap-core-help/wiki/images/fugue/target.png
[target-grey.png]: https://github.com/zaproxy/zap-core-help/wiki/images/fugue/target-grey.png
[escopo]: HelpStartConceptsScope
[094.png]: https://github.com/zaproxy/zap-core-help/wiki/images/16/094.png
[earth-grey.png]: https://github.com/zaproxy/zap-core-help/wiki/images/16/earth-grey.png
[Aba de Sites]: HelpUiTabsSites
[018.png]: https://github.com/zaproxy/zap-core-help/wiki/images/16/018.png
[Resend dialog]: HelpUiDialogsResend