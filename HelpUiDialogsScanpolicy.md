# Diálogo da Política de Varredura #

Isso permite a você ativar e desativar as regras que são executadas quando fizer uma [varredura ativa][].
A primeira tela permite que você defina os níveis default, bem como os níveis de todas as regras em uma categoria específica.

As telas de categoria permitem definir os níveis para cada regra individualmente.


Note que regras de [varredura passiva][] não são mais gerenciadas através desta caixa de diálogo, mas em vez disso são gerenciadas por meio das [Opções de regras de varredura passiva][Op_es de regras de varredura passiva].

### Limiar ###

Essa opção controla como o ZAP informará vulnerabilidades potenciais em relatório.


 *  Se você selecionar Off, o scanner não será executado.
 *  Se você selecionar 'Low', mais problemas em potencial serão apontados, o que pode aumentar o número de falsos positivos.
 *  Se você selecionar 'alto', menos problemas potenciais serão apontados, e pode significar que alguns serão perdidos (falsos negativos).

### Força ###

Essa opção controla o número de ataques que o ZAP executará.
Se você selecionar baixo então menos ataques serão usados, o que será rápido, mas pode ignorar alguns problemas.
Se você selecionar alto então mais ataques serão usados, o que pode localizar mais problemas, mas isso vai demorar mais.
O nível "Insano" normalmente deve ser usado apenas para pequenas partes de um aplicativo, porque pode resultar em um grande número de ataques, o que pode levar um tempo considerável.

## Acessado via ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiDialogsScanpolicymgr" rel="nofollow">Pol&iacute;tica de Varredura</a></td>
   <td></td>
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
   <td> <a href="HelpUiDialogsDialogs" rel="nofollow">Caixas de di&aacute;logo</a></td>
   <td>para obter detalhes das caixas de di&aacute;logo ou pop-ups </td>
  </tr> 
 </tbody>
</table>


[varredura ativa]: HelpStartConceptsAscan
[varredura passiva]: HelpStartConceptsPscan
[Op_es de regras de varredura passiva]: HelpUiDialogsOptionsPscanrules