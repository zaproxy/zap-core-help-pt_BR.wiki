# Autenticação #

O ZAP trata vários tipos de autenticação (chamadas de **Métodos de autenticação**) que podem ser usadas para sites / webapps. Cada **[contexto][]** tem um método de autenticação definido que dita como a autenticação é manipulada. A autenticação é usada para criar sessões de Web que correspondem aos [usuários][usu_rios] webapp autenticados..

Para detectar quando as mensagens de resposta dos servidores web correspondem às requests, um conjunto de indicadores pode ser configurado. O indicadpr **Logado**, quando presente em uma mensagem de resposta (no cabeçalho ou no corpo) significa que a mensagem de resposta corresponde a uma solicitação autenticada (por exemplo, a presença de um link' logout' ou de um 'Bem-vindo, usuário X'). Da mesma forma, o indicador **Desconectado** indica um request não autenticado (por exemplo, com a presença de um link de' login'). If ZAP detects the logged out indicator it will re-authenticate, otherwise it's assumed that's already authenticated and will continue as usual. Only one (1) of the two (2) indicators is necessary for proper functionality. In the case neither of the indicators has been specified, all messages are considered, by default, authenticated.

Para definir um dos indicadores **Logado/Deslogado**, digite o regex diretamente na *caixa de diálogo [Propriedades da sessão][Propriedades da sess_o]\-> painel de autenticação-> campo Logged in/out*, ou encontre uma mensagem autenticada na árvore de Sites, selecione-a, abra a visualização de resposta e selecione o texto que você deseja definir como o indicador usando o mouse e selecione *Flag como contexto... Indicador Logado/Deslogado* pelo botão direito do mouse.

Para fazer a autenticação de um usuário num Web site ou em uma webapp, o método de autenticação define como a autenticação é feita (o processo), enquanto as credenciais necessárias (os identificadores exatos) são dependentes do usuário, de modo que no ZAP eles são configurados em 'Usuários'.

Os passos principais genéricos **que** são necessários para configurar a autenticação para um aplicativo da web são os seguintes:

1.  configurar corretamente um [contexto][] no ZAP para o aplicativo da web
2.  configurar o [método de gerenciamento de sessão][m_todo de gerenciamento de sess_o] para o contexto que é usado em seu aplicativo
3.  configurar o método de autenticação para o contexto:
    
    1.  configurar pelo menos um dos *Indicador de Login* ou a *Indicador de Logout*, como descrito acima
    2.  configurar o método de autenticação para seu aplicativo, especificando todos os requisitos (como visto abaixo)
4.  configurar um conjunto de [usuários][usu_rios] para o contexto que correspondem diretamente ao método de autenticação para o contexto

Métodos de autenticação podem ser usados em vários lugares ao redor do ZAP. Alguns exemplos incluem:

 *  definição de usuários e login automático
 *  deteção de Estados não-autenticados/autenticados
 *  realizando a re-autenticação automática

Foram implementados vários métodos de autenticação e o sistema suporta fácil acréscimo de novos métodos, de acordo com as necessidades do usuário. Os principal são descritos abaixo.

### Autenticação manual ###

Esse método permite que os usuários executem a autenticação manualmente (por exemplo, autenticar no navegador ao mesmo tempo fazendo proxy através do ZAP) e selecionem a sessão HTTP correspondente. Como a autenticação real está sendo realizada por você, esse método não suporta re-autenticação caso a webapp desconecte um usuário.

Ao usar esse método de autenticação, configurar um usuário para o contexto exige escolha de uma sessão autenticada do HTTP.

### Autenticação baseada em formulário ###

Este método é usado para sites / webapps nos quais a autenticação é feita enviando-se um formulário ou realizando uma solicitaçao GET para uma 'url de logon, usando um par de 'credenciais de autenticação nome de usuário/senha'. Re-autenticação é possível. Configuração pode ser feita usando o [Diálogo de contextos de sessão][Propriedades da sess_o] ou usando o PopupMenu contextual: *Bandeira exibida... Solicitação de logon de autenticação baseada em formulário*.

Quando usar este método de autenticação, configurar um usuário para o contexto requer configurar o par de credenciais *nome de usuário/senha* usado para o formulário de autenticação.

### Autenticação HTTP/NTLM ###

Este método é usado para sites / webapps onde a autenticação é verificada usando os mecanismos que empregam os cabeçalhos HTTP ou autenticação NTLM das mensagens HTTP. Três esquemas de autenticação são suportados: Basic, Digest e NTLM. Re-autenticação é possível, já que os cabeçalhos de autenticação são enviados com cada solicitação autenticada. A configuração pode ser feita usando o [Diálogo de contextos de sessão][Propriedades da sess_o].

Ao usar este método de autenticação, configurar um usuário para o contexto requer configurar o par de credenciais *nome de usuário/senha* usado para o formulário de autenticação.

### Autenticação baseada em script ###

Este método é útil para sites / webapps onde a autenticação é mais complexa e onde alguns scripts personalizados que lidam com o processo de autenticação podem ser uma vantagem. Para usar esse método, você deve primeiro definir um script de autenticação que envia mensagens ou realiza outras ações conforme necessário pelo seu aplicativo da web. Este script é então selecionado para uso para um determinado contexto e é chamado sempre que uma autenticação é realizada. Re-autenticação é possível. A configuração pode ser feita usando o [Diálogo de contextos de sessão][Propriedades da sess_o] e exige que você tenha o complemento Console de Scripts instalado a partir do Marketplace.

Ao usar esse método de autenticação, configurar um usuário para o contexto requer a criação a um conjunto de parâmetros definidos no script. Para mais detalhes, consulte os exemplos de Script de autenticação fornecidos.

## Exemplo de configuração ##

Veja abaixo um exemplo de configuração que mostra como configurar totalmente um webapp que usa *autenticação baseada em formulário* e *gerenciamento de sessão baseada em* cookies:

1.  crie um contexto para o aplicativo da web
2.  defina o método de gerenciamento de sessão para o *Gerenciamento baseado em Cookie de sessão*
3.  Certifique-se de seus navegador faça proxy de tudo através do ZAP e entre em seu aplicativo usando o navegador
4.  Acesse o ZAP e identifique o pedido que foi feito para o login (geralmente é um request HTTP POST que contém o nome de usuário e a senha e, possivelmente, outros elementos)
5.  dê um clique direito sobre o request e ligue a Flag de Contexto... Request de Auth Login baseado em formulário
6.  uma janela se abrirá já contendo a URL da solicitação e os parâmetros (se houver). Use as opções de menu suspenso para selecionar quais dos parâmetros correspondem ao nome de usuário e a senha
7.  em seguida, você precisa dizer ZAP como identificar se uma autenticação foi bem-sucedida ou não. Você pode fazer isso definindo indicadores de logado ou deslogado. Isso são padrões regex que, se encontrados em uma resposta, dizem ao ZAP se ele está autenticado ou não (por exemplo, a presença de um link de http://example.com/logout ou a presença de um 'bem-vindo, usuário X'). Apenas um deles é necessário. Para definir um deles, ou digite o regex diretamente em propriedades da sessão-> autenticação-> indicador de login, ou encontre uma mensagem autenticada na árvore de Sites, selecione-a, abra a visualização de resposta e selecione o texto que você deseja definir como o indicador usando o mouse e selecione Flag como Contexto... no menu direito do mouse, Indicador de Logado.
8.  Defina quantos usuários quiser em Propriedades da sessão-> Seção de usuários.
9.  Após esta etapa, várias ações estão disponíveis no ZAP. Por exemplo, você pode agora selecionar o usuário no [diálogo do spider][di_logo do spider]. Ou, usando o Modo de Usuário Forçado, você pode forçar todas as interacções que passem pelo ZAP para um determinado contexto ser visto na perspectiva de um usuário. O Modo Usuário Forçado é habilitado através do botão 'anterior-último' na barra de ferramentas (aquela com o usuário e trava) e é configurado através de propriedades de sessão-> modo de usuário forçado.

A maioria das etapas acima aplicam-se também para outros métodos de autenticação. As únicas coisas que mudam ao tentar configurar a autenticação usando um método diferente são etapas 3, 4, 5 e 6. No lugar delas, selecione o método de autenticação obrigatório da lista drop-down e configure conforme necessário. Mais detalhes sobre a configuração de cada tipo de autenticação podem ser vistos acima e [aqui][].

## Configurados através ##

<table> 
 <tbody>
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpUiDialogsSessionContexts#auth" rel="nofollow">di&aacute;logo das propriedades de sess&atilde;o</a></td> 
   <td></td> 
  </tr> 
 </tbody>
</table>

## Leia também ##

<table> 
 <tbody>
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="https://youtu.be/cR4gw-cPZOA" rel="nofollow">YouTube-tutorial</a></td> 
   <td>dos recursos de autentica&ccedil;&atilde;o, gerenciamento de sess&atilde;o e gerenciamento de usu&aacute;rios do ZAP [link externo de http://youtu.be/cR4gw-cPZOA].</td> 
  </tr> 
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpUiOverview" rel="nofollow">Vis&atilde;o geral da interface do usu&aacute;rio</a></td> 
   <td>para uma vis&atilde;o geral da interface do usu&aacute;rio</td> 
  </tr> 
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpStartConceptsConcepts" rel="nofollow">Recursos</a></td> 
   <td>fornecidos pelo ZAP</td> 
  </tr> 
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpUiDialogsSessionContexts" rel="nofollow"> Di&aacute;logo de contextos de sess&atilde;o</a></td> 
   <td>para uma vis&atilde;o geral das propriedades de sess&atilde;o</td> 
  </tr> 
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpStartConceptsUsers" rel="nofollow">Usu&aacute;rios</a></td> 
   <td>para uma vis&atilde;o geral de usu&aacute;rios</td> 
  </tr> 
 </tbody>
</table>


[contexto]: HelpStartConceptsContexts
[usu_rios]: HelpStartConceptsUsers
[Propriedades da sess_o]: HelpUiDialogsSessionContexts#auth
[m_todo de gerenciamento de sess_o]: HelpStartConceptsSessionManagement
[di_logo do spider]: HelpUiDialogsSpider
[aqui]: HelpUiDialogsSessionContexts