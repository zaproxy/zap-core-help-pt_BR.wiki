# Opções, tela de Varredura Ativa #

Esta tela permite a você configurar as opções de [Varredura Ativa][] .

### Número de hosts examinados simultaneamente ###

É o número máximo de hosts que podem ser escaneados ao mesmo tempo. Aumentá-lo vai acrescentar carga ao computados onde o ZAP está rodando.

### Número de varreduras simultâneas em cada host ###

Número de subdivisões de varreduras (threads) que o ZAP vai fazer em cada host.
Aumentar o número de subdivisões vai acelerar o escaneamento mas pode sobrecarregar tanto o computador onde o ZAP está rodando quando o host alvo.

### Número máximo de resultados na lista ###

Número de resultados que será exibido na aba Varredura Ativa.
Exibir um grande número de resultados pode aumentar bastante o tempo que a varredura vai levar.

### Duração máxima da regra (min, 0 é ilimitado) ###

O tempo máximo que qualquer regra individual pode rodar, em minutos. Zero significa sem limite. Isto pode ser usado para evitar as regras que estão tomando uma quantidade excessiva de tempo.

### Duração máxima da varredura (min, 0 é ilimitado) ###

O tempo máximo que a varredura inteira pode rodar, em minutos. Zero significa sem limite. Isso pode ser usado para garantir que uma verificação seja concluída em torno de um tempo definido.

### Atraso da varredura em milissegundos ###

O intervalo em milissegundos entre dois requests sucessivos.
Deixar esta variável com um valor diferente de zero vai elevar o tempo da varredura ativa mas aliviará a carga no host-alvo.

### Injetar o plugin ID no cabeçalho para todas as solicitações de varredura ativa ###

Se esta opção for selecionada o scanner ativo vai injetar o cabeçalho de solicitação `X-ZAP-Scan-ID` com o ID do scanner que está enviando as solicitações HTTP.

### Manipular tokens anti CSRF ###

Se esta opção estiver selecionada, a varredura ativa tentará automaticamente solicitar tokens [anti CSRF][] .
Observe que isto é uma funcionalidade experimental e vai desacelerar o processo de varredura porque ele não será subdividido em threads para garantir que os tokens anti CSRF não se percam.

### Prompt em modo de ataque para examinar nós quando alterado o escopo ###

Se esta opção estiver selecionada, quando você utilizar o [modo][] de ataque você será convidado a decidir se vai reescanear nós no nesse escopo.
Se a opção não estiver selecionada então essa decisão (se os nós serão reescaneados) fica para a próxima opção.

### No modo de Ataque, sempre reescaneie nós quando o escopo mudar ###

Se esta opção estiver selecionada, então quando for selecionado o [modo][] de ataque todos os nós no escopo serão reescaneados se o escopo mudar.
Isso não é recomendável para sites grandes porque pode tomar muito tempo.

### Política padrão de varredura ativa ###

A [política de varredura][pol_tica de varredura] utilizada por padrão quando você inicia uma varredura ativa.

### Política de varredura do modo Ataque ###

A [Política de Varredura][pol_tica de varredura] utilizada para escaneamento no modo de [Ataque][modo].

### Gráfico de progresso em minutos ###

O tempo máximo em minutos, para o qual os códigos de resposta vão ser grafados no [Diálogo de progresso da Varredura][Di_logo de progresso da Varredura].
Para desabilitar o gráfico a opção deve ser definida como zero minutos.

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
   <td>para detalhes de outras telas de di&aacute;logo de op&ccedil;&otilde;es</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiDialogsOptionsAscan" rel="nofollow">Op&ccedil;&otilde;es da Varredura Ativa</a></td>
   <td></td>
  </tr> 
 </tbody>
</table>


[Varredura Ativa]: HelpStartConceptsAscan
[anti CSRF]: HelpStartConceptsAnticsrf
[modo]: HelpStartConceptsModes
[pol_tica de varredura]: HelpStartConceptsScanpolicy
[Di_logo de progresso da Varredura]: HelpUiDialogsScanprogress