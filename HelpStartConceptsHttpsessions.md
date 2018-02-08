# Sessões Http #

Esta ferramenta acompanha as sessões Http existentes em um determinado Site e permite que o usuário ZAP force todas as solicitações para que fiquem em uma só sessão. Basicamente ela permite que se possa alternar facilmente entre as sessões de usuário em um Site e criar uma nova sessão sem "destruir" as já existentes.

É baseada no conceito de Tokens de sessão - parâmetros de mensagem HTTP (agora apenas Cookies), que permitem a um servidor HTTP conectar uma mensagem de request com quaisquer requests ou dados armazenados anteriormente. No caso do Zaproxy, tokens de sessão foram classificados em 2 categorias: tokens de sessão default/padrão e tokens de sessão do site. Os tokens de sessão padrão são aquelas que o usuário pode definir na [tela de opções][tela de op_es] e que são automaticamente considerados tokens de sessão para qualquer site (por exemplo PHPSESSID, jsessionid, etc). Os tokens de sessão de sites são um conjunto de tokens para um determinado site e geralmente são criados usando-se os menus pop-up disponíveis na [Aba Params][].

Esta ferramenta detecta automaticamente qualquer sessão HTTP que existe na comunicação, usando os tokens de sessão definida ou os tokens de sessão padrão automaticamente detectados. As sessões detectadas são mostradas na [Guia de sessões Http][Guia de sess_es Http].

O usuário pode, usando o botão disponível na [guia sessões HTTP][Guia de sess_es Http], criar uma nova sessão sem destruir a existente, ou pode forçar uma das sessões como 'ativa'. Quando uma sessão está 'ativa', todas as solicitações de saída enviadas para o Site correspondente são modificadas, os tokens de sessão sendo configurados para corresponder à sessão ativa. Desta forma, o usuário pode facilmente forçar algumas mensagens para ser 'parte' de uma sessão e depois alternar e enviar mensagens em outra sessão.

A ferramenta de sessões Http é configurada usando a [tela de opções de sessões Http][tela de op_es].

## Acessado via ##

<table> 
 <tbody>
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpUiTabsHttpsessions" rel="nofollow">Aba de sess&otilde;es HTTP</a></td> 
   <td></td> 
  </tr> 
 </tbody>
</table>

## Leia também ##

<table> 
 <tbody>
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
   <td><a href="HelpUiDialogsOptionsHttpsessions" rel="nofollow">Tela de op&ccedil;&otilde;es de sess&otilde;es http</a></td> 
   <td>para uma vis&atilde;o geral das op&ccedil;&otilde;es da ferramenta</td> 
  </tr> 
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpUiTabsParams" rel="nofollow">Aba de par&acirc;metros</a></td> 
   <td>para uma vis&atilde;o geral da aba Params</td> 
  </tr> 
 </tbody>
</table>


[tela de op_es]: HelpUiDialogsOptionsHttpsessions
[Aba Params]: HelpUiTabsParams
[Guia de sess_es Http]: HelpUiTabsHttpsessions