# Aba de parâmetros #

This shows a summary of the parameters and response header fields a site uses.

Sites podem ser selecionados através da barra de ferramentas ou pela [Aba de Sites][].

Em cada parâmetro, você pode ver:

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td>The type - Cookie, FORM, URL, or Header</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td>The name of the parameter (or response header)</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td>O n&uacute;mero de vezes que foi usado</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td>O n&uacute;mero de valores exclusivos/&uacute;nicos</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td>A porcentagem de mudan&ccedil;as, onde 0 significa que apenas um valor foi usado e 100 significa que todos os valores s&atilde;o &uacute;nicos</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td>As flags - incluindo sinalizadores de cookie, anticsrf e sess&atilde;o</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td>Alguns dos valores - o conjunto completo de valores pode n&atilde;o ser vis&iacute;vel</td>
  </tr> 
 </tbody>
</table>

## Menu do botão direito ##

Clicar com o botão direito em um nó faz aparecer um menu que lhe permitirá:

### Localizar ###

Isto irá mostrar todos os exemplos do parâmetro selecionado na [Aba de Busca][].

### Sinalizar como token Anti CSRF ###

Isto sinalizará o parâmetro como um [token Anti CSRF][].

### Remover o sinalizador como token Anti CSRF ###

Isto irá remover o sinalizador de token Anti CSRF do parâmetro.


### Sinalizar como token de sessão ###

Isto marcará o parâmetro como um token de sessão para o Site atual e irá notificar a ferramenta de [Sessões HTTP][Sess_es HTTP] nesse sentido.


### Remover o sinalizador de token de sessão ###

Isto marcará o parâmetro como um token de sessão para o Site atual e irá notificar a ferramenta de [Sessões HTTP][Sess_es HTTP] nesse sentido.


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


[Aba de Sites]: HelpUiTabsSites
[Aba de Busca]: HelpUiTabsSearch
[token Anti CSRF]: HelpStartConceptsAnticsrf
[Sess_es HTTP]: HelpStartConceptsHttpsessions