# Diálogo de reenvio #

Esta caixa de diálogo permite que você envie novamente uma solicitação, depois de fazer quaisquer alterações.

## Aba de Request ##

Isto mostra o cabeçalho de request e os dados, seja em um ou dois painéis, dependendo das opções escolhidas.

Um menu pull down de 'Método' permite que você alterne entre os métodos HTTP.
Observe que quando o método é alterado "para" um POST, então os parâmetros de URL são movidos para o corpo, e quando o método é alterado "de" um POST, então, todos os parâmetros no corpo são movidos para a URL.

Menus pull-down permitem que você selecione diferentes [Visualizações][Visualiza_es] do cabeçalho de request e do corpo.

### ![view_split.png][]  Visualização dividida para cabeçalho e corpo ###

Aqui se altera a exibição, para que painéis separados sejam usados para o cabeçalho e para o corpo.


### ![view_all.png][]  Visualização combinada para cabeçalho e corpo ###

Isso altera a exibição para que o cabeçalho e o corpo sejam mostrados em um só painel.


### ![cookie.png][]  Usar a sessão de rastreamento atual ###

Consulte o item de menu 'Habilitar rastreamento de sessão (Cookie)' no [Menu Editar][].


### ![118.png][]  Seguir os redirecionamentos ###

Se selecionado automaticamente segue qualquer redirecionamento enviado ao navegador.


### ![layout_tabbed.png][]  Abas de Request e Resposta lado-a-lado ###

Isso altera a exibição para que as abas de Request e Resposta estejam lado a lado.
Isto aumenta o volume de informação que pode ser exibida, mas significa que você não pode ver o Request e a Resposta ao mesmo tempo.

### ![layout_vertical_split.png][]  Request exibido acima da Resposta ###

Isso altera a exibição para que o painel de Request seja exibido acima do painel de resposta.
Isto reduz o volume de informação que pode ser exibida, mas significa que você consegue ver o Request e a Resposta ao mesmo tempo.

### ![layout_horizontal_split.png][]  Painéis de Request e Resposta ao lado ###

Isso altera a exibição para que o painel de Request seja mostrado à esquerda do painel de resposta.
Isto reduz o volume de informação que pode ser exibida, mas significa que você consegue ver o Request e a Resposta ao mesmo tempo.

## Aba de Resposta ##

Isto mostra os dados enviados para seu navegador em resposta à solicitação que você enviou, em um ou dois painéis, dependendo das opções escolhidas.

Menus pull-down permitem que você selecione diferentes [Visualizações][Visualiza_es] para o cabeçalho de resposta e o corpo.

## Menu do botão direito ##

Clicando no botão direito do mouse fará aparecer um menu que permitirá a você:

### Localizar... ###

Isso irá abrir o [diálogo Localizar][di_logo Localizar].

### Codificar/decodificar... ###

Isso irá abrir o [diálogo Codificar/Decodificar][di_logo Codificar_Decodificar].
Se você tem algum texto realçado, ele será automaticamente incluído na caixa de diálogo.

## Acessado via ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiTabsSites" rel="nofollow">Aba de Sites</a></td>
   <td>Item de menu de clique direito de 'Reenviar...'</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiTabsHistory" rel="nofollow">Aba de hist&oacute;rico</a></td>
   <td>Item de menu de clique direito de 'Reenviar...'</td>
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


[Visualiza_es]: HelpUiViews
[view_split.png]: https://github.com/zaproxy/zap-core-help/wiki/images/view_split.png
[view_all.png]: https://github.com/zaproxy/zap-core-help/wiki/images/view_all.png
[cookie.png]: https://github.com/zaproxy/zap-core-help/wiki/images/fugue/cookie.png
[Menu Editar]: HelpUiTlmenuEdit
[118.png]: https://github.com/zaproxy/zap-core-help/wiki/images/16/118.png
[layout_tabbed.png]: https://github.com/zaproxy/zap-core-help/wiki/images/layout_tabbed.png
[layout_vertical_split.png]: https://github.com/zaproxy/zap-core-help/wiki/images/layout_vertical_split.png
[layout_horizontal_split.png]: https://github.com/zaproxy/zap-core-help/wiki/images/layout_horizontal_split.png
[di_logo Localizar]: HelpUiDialogsFind
[di_logo Codificar_Decodificar]: HelpUiDialogsEnc_dec