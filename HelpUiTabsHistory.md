# Aba de histórico #

A aba de histórico mostra uma lista de todas as solicitações/requests, na ordem em que elas foram feitas.
Para cada solicitação, você pode ver:

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td>O &iacute;ndice de solicita&ccedil;&atilde;o - cada solicita&ccedil;&atilde;o &eacute; numerada, come&ccedil;ando em 1</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td>O m&eacute;todo HTML, por exemplo, GET ou POST</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td>A URL solicitada</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td>O c&oacute;digo de resposta HTTP</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td>Um breve resumo do que significa o c&oacute;digo de resposta HTTP</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td>O tempo que levou a toda solicita&ccedil;&atilde;o</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpStartConceptsAlerts" rel="nofollow">Alertas</a> sobre o pedido</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td>Quaisquer <a href="HelpStartConceptsNotes" rel="nofollow">notas</a> que voc&ecirc; tiver adicionado ao request</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td>Qualquer <a href="HelpStartConceptsTags" rel="nofollow">Tag</a> na solicita&ccedil;&atilde;o</td>
  </tr> 
 </tbody>
</table>

Selecionar um pedido irá exibi-lo na [Aba de Request][] e [Aba de Resposta][] acima.


## Barra de ferramentas de filtro ##

Uma barra de ferramentas filtro é fornecida para restringir quais solicitações serão exibidas.
Clicar sobre o ![054.png][] botão de Filtro exibe o [diálogo do histórico de filtro][di_logo do hist_rico de filtro].
Um resumo do filtro usado naquele momento é exibido à direita do botão.

## Menu do botão direito ##

Clicar com o botão direito em um nó faz aparecer um menu que lhe permitirá:

### Ataque ###

O menu de ataque tem os seguintes submenus:

#### Varredura ativa... ####

Isto irá lançar o diálogo de [Varredura Ativa][] que permite a você iniciar uma [Varredura Ativa][Varredura Ativa 1] no ponto de partida definido para a solicitação que você escolheu.


#### Spider... ####

Isto irá lançar o diálogo de [Spider][] que permite a você iniciar o [Spider][Spider 1] no ponto de partida definido para a solicitação que você escolheu.


### Incluir no contexto ###

Este menu permite que você inclua os nós selecionados e todos os seus subordinados no [contexto especificado][].
Você também tem a opção para criar um novo contexto.
O diálogo [Contextos da sessão][Contextos da sess_o] será exibido para que você possa fazer alterações adicionais.

### Excluir do contexto ###

Este menu permite que você exclua os nós selecionados e todos os seus subordinados do [contexto especificado][].
Os diálogos de [Contextos da sessão][Contextos da sess_o] serão exibidos para que você possa fazer alterações adicionais.

### Flag como contexto ###

Este menu tem os seguintes submenus para cada um dos [contextos][contexto especificado] que você definiu:

#### Solicitação de Login de Autenticação baseado em formulário do *Nome do contexto* ####

Isto identifica o nó especificado como uma solicitação de logon para o contexto especificado.
Você pode ter apenas um nó identificado como tal em cada contexto.
A tela do diálogo de [Autenticação de contexto de sessão][Autentica_o de contexto de sess_o] será exibida para que você possa fazer alterações adicionais.

#### Nó baseado em*Nome de contexto* ####

Isto identifica o nó especificado como [Orientado a dados][] para o contexto especificado.
A tela do diálogo de [Estrutura de contexto de sessão][Estrutura de contexto de sess_o] será exibida para que você possa fazer alterações adicionais.

### Excluir de ###

Este menu possui os seguintes submenus:

#### Proxy ####

Isto irá excluir do proxy os nós selecionados. Eles ainda passarão pelo ZAP, mas não serão exibidos em qualquer uma das guias.
Isto pode ser usado para ignorar URLs que você sabe que não são relevantes para o sistema que você está testando.
Os nós podem ser incluídos novamente através do diálogo [Propriedades da Sessão][Propriedades da Sess_o]

#### Scanner ####

Isto irá impedir que os nós selecionados entrem na varredura ativa.
Os nós podem ser incluídos novamente através do diálogo [Propriedades da Sessão][Propriedades da Sess_o]

#### Spider ####

Isto irá impedir que os nós selecionados sejam percorridos pelo spider.
Os nós podem ser incluídos novamente através do diálogo [Propriedades da Sessão][Propriedades da Sess_o]

### Gerenciar Tags... ###

Isso irá abrir o diálogo [Gerenciar Tags][] que permite a você alterar as [tags][] associadas com a solicitação.

### Notas... ###

Isso irá abrir o diálogo [Acrescentar nota][] que permite a você gravar [notas][] relacionadas com o pedido.

### Deletar ###

Isto irá remover o nó e todos os seus 'filhos' do ZAP.
No entanto, eles podem ser adicionados de volta, para impedir que isso aconteça no menu 'Excluir de'.

### Pausa... ###

Isso irá abrir o diálogo [Adicionar ponto de interrupção][Adicionar ponto de interrup_o] que permite a você definir um ponto de interrupção naquela URL.


### Alerts for this node ###

If the URL selected has [alerts][] associated with it then they will be listed under this menu.
Selecting one of the alerts will cause it to be displayed.

### Resend... ###

This will bring up the [Resend dialog][] which allows you to resend the request after making any changes to it that you want to.

### New Alert... ###

Isso irá abrir o [Add Alert dialog][] which allows you to manually record a new [alert][alerts] against this request.

### Show in Sites tab ###

This will show the selected message in the [Sites tab][].

### Open URL in Browser ###

This will open the URL of the selected node in your default browser.

### Generate anti CSRF test form ###

This will open a URL which will give you a generated form for testing for CSRF issues.
It will only be enabled for POST requests, if the API is enabled and if Java supports the opening of URLs in a browser on your platform.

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


[Aba de Request]: HelpUiTabsRequest
[Aba de Resposta]: HelpUiTabsResponse
[054.png]: https://github.com/zaproxy/zap-core-help/wiki/images/16/054.png
[di_logo do hist_rico de filtro]: HelpUiDialogsHist_filter
[Varredura Ativa]: HelpUiDialogsAdvascan
[Varredura Ativa 1]: HelpStartConceptsAscan
[Spider]: HelpUiDialogsSpider
[Spider 1]: HelpStartConceptsSpider
[contexto especificado]: HelpStartConceptsContexts
[Contextos da sess_o]: HelpUiDialogsSessionContexts
[Autentica_o de contexto de sess_o]: HelpUiDialogsSessionContext-auth
[Orientado a dados]: HelpStartConceptsDdc
[Estrutura de contexto de sess_o]: HelpUiDialogsSessionContext-struct
[Propriedades da Sess_o]: HelpUiDialogsSessionSessprop
[Gerenciar Tags]: HelpUiDialogsManagetags
[tags]: HelpStartConceptsTags
[Acrescentar nota]: HelpUiDialogsAddnote
[notas]: HelpStartConceptsNotes
[Adicionar ponto de interrup_o]: HelpUiDialogsAddbreak
[alerts]: HelpStartConceptsAlerts
[Resend dialog]: HelpUiDialogsResend
[Add Alert dialog]: HelpUiDialogsAddalert
[Sites tab]: HelpUiTabsSites