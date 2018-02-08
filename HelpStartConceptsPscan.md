# Varredura Passiva #

O ZAP verifica passivamente, por padrão, todas as mensagens HTTP (pedidos e respostas), enviadas para o aplicativo da web que está sendo testado.
Varredura passiva não altera os pedidos, nem as respostas de forma alguma e, portanto, é seguro para uso.
A varredura é executada em um thread de segundo plano para garantir que isso não diminua a exploração de um aplicativo.

O comportamento (principal) do scanner passivo pode ser configurado usando a [Tela de opções de Scanner passivo][Tela de op_es de Scanner passivo].

Varredura passiva também pode ser usada para automaticamente adicionar [tags][] e criar [alertas][] para potenciais problemas.
Um conjunto de regras para a marcação automática é fornecida por padrão. Elas podem ser alteradas, excluídas ou adicionadas através da [tela de opções de Tags de varredura passiva][tela de op_es de Tags de varredura passiva].

Os alertas gerados por varredura passiva podem ser configurados usando-se a [tela de opções de regras de varredura passiva][tela de op_es de regras de varredura passiva].


## Leia também ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiOverview" rel="nofollow">Vis&atilde;o geral da interface do usu&aacute;rio</a></td>
   <td>uma vis&atilde;o geral da interface do usu&aacute;rio</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpStartConceptsConcepts" rel="nofollow">Recursos</a></td>
   <td>fornecidos pelo ZAP</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpStartConceptsAscan" rel="nofollow">Varredura ativa</a></td>
   <td></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpStartChecks" rel="nofollow">Regras de varredura</a></td>
   <td>suportados por padr&atilde;o</td>
  </tr> 
 </tbody>
</table>


[Tela de op_es de Scanner passivo]: HelpUiDialogsOptionsPscanner
[tags]: HelpStartConceptsTags
[alertas]: HelpStartConceptsAlerts
[tela de op_es de Tags de varredura passiva]: HelpUiDialogsOptionsPscan
[tela de op_es de regras de varredura passiva]: HelpUiDialogsOptionsPscanrules