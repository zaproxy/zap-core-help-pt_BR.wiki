# Tela das opções de Extensões #

This screen allows you to enable/disable extensions that are available to ZAP, either core or added by [add-ons][].

### Habilitar/desabilitar Extensões ###

Extensões habilitadas serão carregadas pelo ZAP, ampliando assim as funcionalidades que elas proporcionam. As extensões desabilitadas não serão carregadas.

### Extensões do núcleo ###

Extensões do núcleo são aquelas que se forem desabilitadas impedirão o ZAP de ter um mínimo de funcionalidade. As extensões marcadas como de núcleo não podem ser desabilitadas.

*Nota: extensões do núcleo podem ser desabilitadas pelo arquivo de configuração, embora isso não seja recomendável.*

### Dependências das extensões ###

Algumas extensões podem depender de outras para funcionar. Quando uma dessas extensões (dependências) estiver desabilitada, fará com que o ZAP automaticamente desabilite todas as extensões que dependem dela. Então pode acontecer que ao desabilitar uma extensão várias outras (que dependem dela) também ficarão desabilitadas. Extensões que foram automaticamente desabilitadas não poderão ser habilitadas até que as dependências estejam habilitadas.

*Nota: você precisa reiniciar o ZAP para que as mudanças tenham efeito.*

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
   <td><a href="HelpUiDialogsOptionsOptions" rel="nofollow">Di&aacute;logos de op&ccedil;&otilde;es</a></td> 
   <td>para detalhes das telas de di&aacute;logo de outras Op&ccedil;&otilde;es</td> 
  </tr> 
 </tbody>
</table>


[add-ons]: HelpStartConceptsAddons