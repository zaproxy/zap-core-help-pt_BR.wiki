# Menu Editar #

Este menu serve para encontrar seqüências de caracteres (strings) em abas específicas, e também em todas as solicitações e respostas e faz gerenciamento do acompanhamento de sessão.

### Procurar... ###

Isso abre o [diálogo de Localizar][di_logo de Localizar] que lhe permite encontrar uma seqüência de caracteres na janela em uso.


### Habilitiar o Rastreamento da Sessão (Cookie) ###

Isso permite que detalhes de sessão armazenados em cookies a sejam localizados.
Esta opção deve ser selecionada para ativar a caixa de seleção "Usar a atual sessão de rastreamento" nos diálogos [Reenviar][] e [Editor de Request Manual][].
O rastreamento de Sessão garante que quaisquer pedidos sejam enviados com os mais recentes detalhes da sessão.
Por exemplo, você pode gravar uma sessão quando estiver logado como um usuário e, em seguida, fazer logout e então logon como outro usuário.
Se você reenviar um request durante a primeira sessão sem o rastreamento, então usará os cookies da primeira sessão.
Se você reenviar o mesmo pedido rastreamento de sessão, então irá utilizar os cookies da segunda sessão.

### Resetar o Estado da Sessão ###

Isso limpará o rastreamento de sessão.


### Procurar... ###

Seleciona a [Aba de Busca][] que permite a busca de expressões regulares em todas as URLs, solicitações e respostas...

### Próximo ###

Seleciona a próxima ocorrência da última seqüência de caracteres buscada.
O texto de interesse será selecionado na guia Buscar, e a seqüência de caracteres será mostrada e destacada nas abas de [Requisição][Requisi_o] ou [Resposta][] conforme o caso.

### Anterior ###

Seleciona a ocorrência anterior da última cadeia de caracteres procurada.
O texto de interesse será selecionado na guia Buscar, e a seqüência de caracteres será mostrada e destacada nas abas de [Requisição][Requisi_o] ou [Resposta][] conforme o caso.

Observe que [Complementos][] podem acrescentar outros itens de menu.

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


[di_logo de Localizar]: HelpUiDialogsFind
[Reenviar]: HelpUiDialogsResend
[Editor de Request Manual]: HelpUiDialogsMan_req
[Aba de Busca]: HelpUiTabsSearch
[Requisi_o]: HelpUiTabsRequest
[Resposta]: HelpUiTabsResponse
[Complementos]: HelpStartConceptsAddons