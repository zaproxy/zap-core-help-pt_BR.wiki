# Diálogo de progresso da Varredura #

Isto mostra-lhe o status de uma [Varredura Ativa][].


### Aba de progresso ###

Isso mostra quais regras estão em uso para cada host que está sendo escaneado, bem como outros detalhes como o tempo decorrido de varredura e o número de requests feitas por regra.
Aqui você pode também abandonar a regra que está sendo executada, clicando no botão 'Saltar varredura ativa em execução' ![137.png][] na coluna Status.

### Aba de Gráfico de respostas ###

Isto mostra o número de respostas por segundo recebidas pelo ZAP durante varredura ativa de um site.
As respostas são grafadas em 'Grupos de códigos de status de resposta HTTP':

 *  1xx informacional
 *  2xx sucesso
 *  3xx redirecionamento
 *  4 xx Erro do cliente
 *  5xx Erro de servidor

Você pode ampliar qualquer área selecionada com o uso do mouse.
Você também pode clicar no gráfico com o botão direito para obter mais opções.
Barras verticais indicam, aproximadamente, quando começa cada regra de varredura (é muito difícil ser mais preciso).
O gráfico será atualizado somente enquanto estiver aberto. Se você fechar e reabrir, os dados anteriores serão perdidos.
Por padrão, o tempo máximo que o gráfico irá cobrir é 10 minutos, mas você pode mudar isso através da [Tela de opções da Varredura Ativa][Tela de op_es da Varredura Ativa].

## Acessado via ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiTabsAscan" rel="nofollow">Aba de Varredura ativa</a></td>
   <td></td>
  </tr> 
 </tbody>
</table>

## Veja também ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiOverview" rel="nofollow">Vis&atilde;o geral da interface do usu&aacute;rio</a></td>
   <td>para uma vis&atilde;o geral da interface do usu&aacute;rio.</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiDialogsDialogs" rel="nofollow">Di&aacute;logos</a></td>
   <td>para detalhes das caixas de di&aacute;logo ou pop-ups </td>
  </tr> 
 </tbody>
</table>

## Links externos ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="https://en.wikipedia.org/wiki/List_of_HTTP_status_codes" rel="nofollow">https://en.wikipedia.org/wiki/List_of_HTTP_status_codes</a></td>
   <td></td>
  </tr> 
 </tbody>
</table>


[Varredura Ativa]: HelpStartConceptsAscan
[137.png]: https://github.com/zaproxy/zap-core-help/wiki/images/10/137.png
[Tela de op_es da Varredura Ativa]: HelpUiDialogsOptionsAscan