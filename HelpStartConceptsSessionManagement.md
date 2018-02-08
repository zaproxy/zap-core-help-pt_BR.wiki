# Gerenciamento de sessão #

O ZAP trata vários tipos de gerenciamento de sessão (chamados de **Métodos de gerenciamento de sessão**) que podem ser usados para sites / webapps. Cada **[contexto][]** tem um método de gerenciamento de sessão definido, que determina como as sessões são mantidas.

Até agora, apenas um método de gerenciamento de sessão baseado em cookie foi implementado, mas o sistema oferece suporte para fácil acréscimo de novos métodos, de acordo com as necessidades do usuário.

### Gerenciamento de sessão baseado em cookies ###

No caso deste método, a sessão está sendo monitorada através de cookies. Atualmente, os tokens de sessão usados são importados da extensão [Sessões Http][Sess_es Http].

### Gerenciamento de sessão de autenticação HTTP ###

No caso deste método, a sessão é gerenciada com o cabeçalho de solicitação HTTP `autorização`.

## Configurados através de ##

<table> 
 <tbody>
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpUiDialogsSessionContexts#sm" rel="nofollow">Di&aacute;logo de contextos de sess&atilde;o</a></td> 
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
   <td><a href="HelpUiDialogsSessionContexts" rel="nofollow">Di&aacute;logo de contextos de sess&atilde;o</a></td> 
   <td>para uma vis&atilde;o geral das propriedades de sess&atilde;o</td> 
  </tr> 
 </tbody>
</table>


[contexto]: HelpStartConceptsContexts
[Sess_es Http]: HelpStartConceptsHttpsessions