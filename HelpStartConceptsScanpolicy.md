# Política de varredura #

Uma política de carredura define exatamente quais [regras][] são executadas como parte de uma [varredura ativa][].
Ela também define como essas regras executadas, influenciando quantos requests são feitos e como problemas em potencial devem ser sinalizados.
Você pode definir quantas políticas de varredura queira, e selecionar a mais apropriada quando iniciar a varredura através do [Diálogo de Varredura ativa][Di_logo de Varredura ativa].
Você pode definir a política de varredura padrão a ser usada para varreduras ativas e para o [modo de ataque][], através da [tela de opções de Varredura Ativa][tela de op_es de Varredura Ativa].


A varredura ativa é um ataque a esses alvos.
Você NÃO deve usá-la em aplicativos da web que não sejam seus.

Note-se que a varredura ativa pode encontrar apenas certos tipos de vulnerabilidades.
Vulnerabilidades lógicas, tais como controle de acesso quebrado, não serão encontradas por qualquer varredura de vulnerabilidade ativa ou automatizada.
Testes de penetração manual devem ser realizados além da varredura ativa, para encontrar todos os tipos de vulnerabilidades.

A Varredura ativa é configurada usando-se a [tela de opções Varredura Ativa][tela de op_es de Varredura Ativa].
Você também pode definir quantas políticas quiser - eslas definem exatamente quais regras são executadas e como elas funcionarão.

## Configurados através de ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiDialogsScanpolicymgr" rel="nofollow">Di&aacute;logo de gerenciamento da pol&iacute;tica de varredura</a></td>
   <td>que permite que voc&ecirc; gerencie as pol&iacute;ticas de varredura</td>
  </tr> 
 </tbody>
</table>

## Leia também ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiOverview" rel="nofollow">Vis&atilde;o geral da interface do usu&aacute;rio</a></td>
   <td>para uma vis&atilde;o geral da interface do usu&aacute;rio</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpStartConceptsConcepts" rel="nofollow">Recursos</a></td>
   <td>fornecidos pelo ZAP</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpStartConceptsPscan" rel="nofollow">Varredura passiva</a></td>
   <td></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpStartChecks" rel="nofollow">Regras de varredura</a></td>
   <td>suportadas por padr&atilde;o</td>
  </tr> 
 </tbody>
</table>


[regras]: HelpStartChecks
[varredura ativa]: HelpStartConceptsAscan
[Di_logo de Varredura ativa]: HelpUiDialogsAdvascan
[modo de ataque]: HelpStartConceptsModes
[tela de op_es de Varredura Ativa]: HelpUiDialogsOptionsAscan