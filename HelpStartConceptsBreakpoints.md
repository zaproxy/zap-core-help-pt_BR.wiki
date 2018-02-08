# Pontos de interrupção #

Um ponto de interrupção permite interceptar um pedido do seu navegador e mudá-lo antes de ser enviado ao aplicativo da web que você está testando.
Você também pode alterar as respostas que recebeu do aplicativo
A solicitação ou resposta será exibida na [Aba de Interrupção][Aba de Interrup_o] que permite a você alterar os campos desabilitados ou ocultos e permitirá que você ignore a validação do lado do cliente (muitas vezes imposta usando javascript).
É uma técnica de teste de penetração essencial.

Você pode definir um ponto de interrupção 'global' em pedidos e/ou respostas utilizando os botões na [barra de ferramentas superior][].
Todas as solicitações e/ou respostas então vão ser interceptadas pelo ZAP, permitindo que você altere qualquer coisa antes de permitir que a solicitação ou resposta continue.

Você também pode definir pontos de interrupção com critérios específicos utilizando..."Pausa" no menu de botão direito sobre as abas [Sites][] e [Histórico][Hist_rico] e também usando o botão 'Adicionar ponto de interrupção HTTP personalizado' na [barra de ferramentas superior][].
Somente as solicitações e respostas que correspondem aos critérios vão ser interceptadas pelo ZAP.
Pontos de interrupção personalizados são mostrados na aba [pontos de interrupção][pontos de interrup_o]

As opções de ponto de interrupção são configuradas na [tela de opções de pontos de interrupção][tela de op_es de pontos de interrup_o].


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
   <td>fornecidos pelo interface do usu&aacute;rio</td>
  </tr> 
 </tbody>
</table>


[Aba de Interrup_o]: HelpUiTabsBreak
[barra de ferramentas superior]: HelpUiTltoolbar
[Sites]: HelpUiTabsSites
[Hist_rico]: HelpUiTabsHistory
[pontos de interrup_o]: HelpUiTabsBreakpoints
[tela de op_es de pontos de interrup_o]: HelpUiDialogsOptionsBreakpoints