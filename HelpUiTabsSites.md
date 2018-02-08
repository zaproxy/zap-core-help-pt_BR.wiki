# Aba de Sites #

A aba de Sites mostra todas as URLs visitadas em uma estrutura de árvore.
Você pode selecionar qualquer um dos nós da árvore para exibir a solicitação e a resposta para esse URL nas abas relevantes.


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
O diálogo de [Contextos da sessão][Contextos da sess_o] será exibido para que você possa fazer alterações adicionais.

### Excluir do contexto ###

Este menu permite que você exclua os nós selecionados e todos os seus subordinados do [contexto especificado][].
O diálogo [Contextos da sessão][Contextos da sess_o] será exibido para que você possa fazer alterações adicionais.

### Marcar como contexto ###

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

### Deletar ###

Isto irá remover o nó e todos os seus 'filhos' do ZAP.
No entanto, eles podem ser adicionados de volta, para impedir que isso aconteça no menu 'Excluir de'.

### Pausa... ###

Isso irá abrir uma nova janela que irá permitir que você defina um [ponto de interrupção][ponto de interrup_o] naquela URL.
O ponto de interrupção é definido através de uma expressão regex.
Se você visitar uma URL que corresponde a esta expressão, o ZAP vai interceptá-la e permitir que você altere a solicitação e/ou a resposta.

### Alertas para este alvo ###

Se a URL selecionada tem [alertas][] associadas a ela, então eles serão listados aqui neste menu.
Selecionar um dos alertas fará com que ele seja exibido.

### Reenviar... ###

Isso irá abrir o [Diálogo de reenvio][Di_logo de reenvio] que lhe permite reenviar o request depois de fazer quaisquer alterações que você deseja.

### Novo Alerta... ###

Isso irá abrir o [Diálogo Acrescentar Alerta][Di_logo Acrescentar Alerta] que permite a você registrar manualmente um novo [alerta][alertas] para um request.

### Mostrar no guia histórico ###

Isto irá mostrar o nó selecionado na [Aba de histórico][Aba de hist_rico].

### Ver no Navegador ###

Isto irá abrir a URL do nó selecionado em seu navegador padrão.

### Gerar formulário de teste anti CSRF ###

Isto irá abrir a URL de um formulário destinado à detecção de problemas de CSRF.
Ele só vai ser habilitado para solicitações POST - caso a API esteja habilitada e se o Java suportar a abertura de URLs em um navegador na sua plataforma.

### Atualizar árvore de Sites ###

Ocasionalmente a árvore de Sites pode ser exibida incorretamente - esta opção irá atualizá-la.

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
[ponto de interrup_o]: HelpStartConceptsBreakpoints
[alertas]: HelpStartConceptsAlerts
[Di_logo de reenvio]: HelpUiDialogsResend
[Di_logo Acrescentar Alerta]: HelpUiDialogsAddalert
[Aba de hist_rico]: HelpUiTabsHistory