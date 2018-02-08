# Usuários #

Os usuários são as representações de ZAP para os usuários dos sites/webapps. Eles permitem que determinadas ações sejam executada a partir do ponto de vista de um usuário da aplicação. Para cada **[contexto][]**, um conjunto de usuários pode ser definido, podendo ser usado em ações relacionadas ao contexto. Normalmente, durante várias varreduras as mensagens de solicitação podem ser enviadas como sendo do ponto de vista de um usuário.

O conceito de usuário é bem ligado aos conceitos de [autenticação][autentica_o] e [Gerenciamento de sessão][Gerenciamento de sess_o]. Quando um usuário é usado pela primeira vez em algum lugar no ZAP, uma autenticação é realizada (de acordo com o método de autenticação definido para o contexto) e uma sessão é criada e configurada para este usuário (de acordo com o gerenciamento de sessão definido para o contexto). Depois disso, as solicitações enviadas a partir do ponto de vista de um usuário são modificadas (se necessário) e enviadas de forma a que o servidor web os identifica como sendo de um usuário autenticado no webapp/Web site. Se uma mensagem é enviada da perspectiva de um usuário e a resposta recebida parece não autenticada (conforme identificado pelos [indicadores de autenticação ][autentica_o]*logado* e *deslogado*), uma nova autenticação é executada e a sessão é atualizada.

Para fazer a autenticação de um usuário num Web site ou em uma webapp, o método de autenticação define como a autenticação é feita (o processo), enquanto as credenciais necessárias (os identificadores exatos) são dependentes do usuário, de modo que no ZAP eles são configurados em 'Usuários'.

## Configurados através de ##

<table> 
 <tbody>
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpUiDialogsSessionContexts#users" rel="nofollow">Di&aacute;logo de contextos de sess&atilde;o</a></td> 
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
   <td><a href="HelpStartConceptsAuthentication" rel="nofollow">Vis&atilde;o geral da autentica&ccedil;&atilde;o</a></td> 
   <td>para uma vis&atilde;o geral da autentica&ccedil;&atilde;o no ZAP</td> 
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
   <td><a href="HelpUiDialogsSessionContexts" rel="nofollow">Di&aacute;logo de contextos de sess&atilde;o</a></td> 
   <td>para uma vis&atilde;o geral das propriedades de sess&atilde;o</td> 
  </tr> 
 </tbody>
</table>


[contexto]: HelpStartConceptsContexts
[autentica_o]: HelpStartConceptsAuthentication
[Gerenciamento de sess_o]: HelpStartConceptsSessionManagement