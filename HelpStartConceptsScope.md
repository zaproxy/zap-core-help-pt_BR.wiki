# Escopo #

O escopo é o conjunto de URLs que você está testando e é definido pelos [contextos][] especificados.

Por padrão, nada está no escopo.

O escopo potencialmente altera:

 *  O que pode fazer, quando você está no [modo][] protegido
 *  O que é mostrado na [aba histórico][aba hist_rico]
 *  Protegido - usuário só pode realizar ações perigosas (potencialmente) em URLs no escopo
 *  Padrão - como nas versões anteriores, você pode fazer qualquer coisa
 *  ATAQUE - novos nós que estão no escopo são [ativamente escaneados][] tão logo eles são descobertos

É recomendável que você defina um novo [Contexto][contextos] para cada aplicativo web que compõe o sistema que você está testando e configurá-los no escopo ao testar cada um.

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
 </tbody>
</table>


[contextos]: HelpStartConceptsContexts
[modo]: HelpStartConceptsModes
[aba hist_rico]: HelpUiTabsHistory
[ativamente escaneados]: HelpStartConceptsAscan