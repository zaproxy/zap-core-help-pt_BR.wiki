# Aba de Busca #

A aba de busca permite a busca de expressões regulares em todas as solicitações, respostas, URLs, cabeçalhos e outras funcionalidades fornecidas pelos Complementos.

Digite na caixa de busca a expressão regular que você gostaria de pesquisar busca e tecle enter ou clique no botão Buscar: ![049.png][]

Um menu pull down permite que você escolha se deseja pesquisar em todas as URLs, requests, respostas ou tudo.

Todos os URLs, solicitações ou respostas que contêm o padrão da busca serão exibidos na aba
Você pode achar útil acrescentar. \* na sua pesquisa - isto lhe dará mais contexto - por exemplo, password.\*

Você pode usar os botões ![107.png][] próximo e ![108.png][] anterior para ver os termos de pesquisa encontrados nas abas de [Solicitações][Solicita_es] e [respostas][].


Você também pode ir diretamente a uma instância específica, clicando numa linha dentro da lista de resultados.

## Menu do botão direito ##

Clicar com o botão direito em um nó faz aparecer um menu que lhe permitirá:

### Ataque ###

O menu de ataque tem os seguintes submenus:

#### Active Scan... ####

This will launch the [Active Scan dialog][] which allows you to initiate an [active scan][] with the starting point set to the request you selected.


#### Spider... ####

This will launch the [Spider dialog][] which allows you to initiate the [spider][] with the starting point set to the request you selected.


### Incluir no contexto ###

This menu allows you to include the selected nodes and all of their subordinates in the specified [context][].
You also have the option to create a new context.
The [Session Contexts][] dialog will be displayed to allow you to make any additional changes.

### Excluir do contexto ###

This menu allows you to exclude the selected nodes and all of their subordinates from the specified [contexto especificado][context].
The [Contextos da sessão][Session Contexts] dialog will be displayed to allow you to make any additional changes.

### Marcar como contexto ###

This menu has the following submenus for each of the [contexts][context] you have defined:

#### *Context name* Form-based Auth Login request ####

This identifies the specified node as a login request for the specified context.
You may only have one node identified as such in any one context.
The [Session Context Authentication][] screen will be displayed to allow you to make any additional changes.

#### *Context name* Data driven node ####

This identifies the specified node as [Data driven content][] for the specified context.
The [Session Context Structure][] screen will be displayed to allow you to make any additional changes.

### Excluir de ###

This menu has the following submenus:

#### Proxy ####

This will exclude the selected nodes from the proxy. They will still be proxied via ZAP but will not be shown in any of the tabs.
This can be used to ignore URLs that you know are not relevant to the system you are currently testing.
The nodes can be included again via the [Session Properties][] dialog

#### Scanner ####

This will prevent the selected nodes from being actively scanned.
The nodes can be included again via the [Session Properties][] dialog

#### Spider ####

This will prevent the selected nodes from being spidered.
The nodes can be included again via the [Propriedades da Sessão][Session Properties] dialog

### Reenviar... ###

This will bring up the [Resend dialog][] which allows you to resend the request after making any changes to it that you want to.

### Novo Alerta... ###

This will bring up the [Add Alert dialog][] which allows you to manually record a new [alert][] against this request.

### Mostrar no guia histórico ###

This will show the selected node in the [History tab][].

### Mostrar na Aba de Sites ###

This will show the selected message in the [Sites tab][].

### Ver no Navegador ###

This will open the URL of the selected node in your default browser.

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


[049.png]: https://github.com/zaproxy/zap-core-help/wiki/images/16/049.png
[107.png]: https://github.com/zaproxy/zap-core-help/wiki/images/16/107.png
[108.png]: https://github.com/zaproxy/zap-core-help/wiki/images/16/108.png
[Solicita_es]: HelpUiTabsRequest
[respostas]: HelpUiTabsResponse
[Active Scan dialog]: HelpUiDialogsAdvascan
[active scan]: HelpStartConceptsAscan
[Spider dialog]: HelpUiDialogsSpider
[spider]: HelpStartConceptsSpider
[context]: HelpStartConceptsContexts
[Session Contexts]: HelpUiDialogsSessionContexts
[Session Context Authentication]: HelpUiDialogsSessionContext-auth
[Data driven content]: HelpStartConceptsDdc
[Session Context Structure]: HelpUiDialogsSessionContext-struct
[Session Properties]: HelpUiDialogsSessionSessprop
[Resend dialog]: HelpUiDialogsResend
[Add Alert dialog]: HelpUiDialogsAddalert
[alert]: HelpStartConceptsAlerts
[History tab]: HelpUiTabsHistory
[Sites tab]: HelpUiTabsSites