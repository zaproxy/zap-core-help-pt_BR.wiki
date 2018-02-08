# Menu de Arquivo #

Este menu é da sessão atual. Por default, estão presentes nele os seguintes itens:


### Nova Sessão ###

Serve paa criar uma nova sessão.
Caso você não tenha salvo a sessão atual, um aviso aparecerá.
Iniciar uma nova sessão sem salvar a sessão atual fará com que sejam perdidos todos os dados relativos a ela.

### Abrir Sessão... ###

Isso permite abrir uma sessão previamente salva.
Abrir uma sessão previamente salva sem salvar a sessão atual implicará a perda dos dados da sessão atual.

### Persistir com a sessão... ###

Faz com que a sessão atual persista (continue).
Embora uma sessão seja sempre salva em disco, ela será perdida quando o ZAP for fechado, a menos que tenha sito "persistida".
Você só precisa assinalar 'persistir' uma vez - depois disso todas as alterações serão salvas.

### Snapshot Session As... ###

Isso salva o estado atual de uma sessão persistente.
It will suggest the same filename as the persisted session with a date-time string appended to it, and allow the user to set whatever name they choose.


### Session Properties... ###

Isso exibe o [diálogo de Propriedades da Sessão][di_logo de Propriedades da Sess_o] .
Isso permite que você defina o nome da sessão e sua descrição.

### Import Context... ###

Allows to import a [Context][].

### Export Context... ###

Allows to export a Context.

### Load Add-on file... ###

Load a local [add-on][] file.
Add-ons are typically installed from via the [Manage Add-ons][] dialog, but this option can be useful if you have downloaded an add-on manually or are testing one you have developed yourself.
Add-ons remain installed until you manually uninstall them.

### Exit and Delete Session... ###

This will exit ZAP and delete the session, even if you have previously persisted it.
The session will no longer be accessible when you restart ZAP, although any snapshots you took will still be available.
A warning dialog will be displayed to ensure you really meant to choose this option.

### Exit ###

This will exit ZAP.
If you have not saved the current session then you will be given the option to do so.

Observe que [Complementos][add-on] podem acrescentar outros itens de menu.

## Leia também ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiTlmenuTlmenu" rel="nofollow">O menu de n&iacute;vel superior</a></td>
   <td></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiOverview" rel="nofollow">Vis&atilde;o geral da interface do usu&aacute;rio</a></td>
   <td>para uma vis&atilde;o geral da interface do usu&aacute;rio</td>
  </tr> 
 </tbody>
</table>


[di_logo de Propriedades da Sess_o]: HelpUiDialogsSessionSessprop
[Context]: HelpStartConceptsContexts
[add-on]: HelpStartConceptsAddons
[Manage Add-ons]: HelpUiDialogsManageaddons