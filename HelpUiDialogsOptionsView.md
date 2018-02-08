# Tela de opções de Display #

A tela de Display permite que você configure:

### Imagens ###

Se o ZAP processa imagens.

### Visualizar solicitações de conexão (locais) ###

Se as solicitações HTTP CONNECT recebidas pelo [Local Proxies][] devem persistir na atual [sessão][sess_o] e exibidas na [aba de Histórico][aba de Hist_rico]. O padrão é não mostrar esses pedidos. Eles acontecem com frequência (em preparação para conexões TLS/SSL, WebSockets... ) e, a menos que se inspecione o comportamento do aplicativo cliente, não são (normalmente) de muito interesse.

### Tela ###

O layout das três janelas principais.
As seguintes opções estão disponíveis:

 *  Maximizar a aba esquerda (Sites) - O painel 'árvore' contendo a aba de Sites estende-se por toda a extensão do lado esquerdo. Isto irá reduzir a quantidade de espaço disponível para o painel 'informações'.
 *  Maximizar as guias inferiores (história etc) - o painel 'informações' estende-se por todo o comprimento da parte inferior. Isto irá reduzir a quantidade de espaço disponível para o painel 'árvore'.
 *  Layout completo - a aba selecionada ocupa a tela inteira. Isso é útil quando usando o ZAP em telas pequenas.

### Posição do painel de resposta ###

Permite configurar a posição da aba de Resposta em relação à de solicitação/request.
As seguintes opções estão disponíveis:

 *  Abas lado-a-lado - As abas de Request e Response ficam lado-a-lado. Isto aumenta o volume de informação que pode ser exibida, mas significa que você não pode ver o Request e a Resposta ao mesmo tempo.
 *  Painéis lado-a-lado - o painel de Request é mostrado à esquerda do painel de Resposta. Isso diminui as informações que podem ser exibidas, mas significa que você pode ver a solicitação e a resposta ao mesmo tempo.
 *  Request mostrado acima da resposta - o painel de Request é mostrado acima do painel de Resposta. Isso diminui as informações que podem ser exibidas, mas significa que você pode ver a solicitação e a resposta ao mesmo tempo.

A opção de posições para o painel de Resposta não se aplica quando a opção de exibição é definida como Layout Completo.

### Mostrar botões de interrupção ###

A localização dos botões de interrupção.

### Visualização de Request grande e tamanho mínimo ###

O tamanho mínimo em bytes de um corpo/body de Request, a partir do qual será exibida a mensagem 'corpo da Request muito grande' em vez do próprio corpo.
Isso é para evitar que grandes corpos tornem lenta a interface do usuário.
Definir esse valor como -1 resultará na exibição do request, não importando o seu tamanho.

### Visualização de Response grande e tamanho mínimo ###

O tamanho mínimo, em bytes, de um corpo de resposta, a partir do qual será exibida uma mensagem de 'Corpo de resposta muito grande' em vez do próprio corpo.
Isso é para evitar que grandes corpos tornem lenta a interface do usuário.
Definir esse valor como -1 resultará na exibição da reposta, não importando o seu tamanho.

### Opções de time stamp da Aba de saída ###

Ao habilitar time stamps na aba de saída, você pode configurar o formato em que gostaria de utilizá-los. Selecione um formato predefinido na lista drop down ou digite um de sua preferência. O formato é baseado em Java SimpleDateFormat. Depois de escolher ou digitar um formato de time stamp, se você pressionar enter o exemplo à direita será atualizado para refletir a sua escolha. Se o ZAP for incapaz de usar um formato que você digitou, o exemplo exibido será baseado no formato padrão.

<table> 
 <tbody>
  <tr> 
   <td> Longo e padr&atilde;o </td> 
   <td> yyyy-MM-dd HH:mm:ss </td> 
  </tr> 
  <tr> 
   <td> ISO8601 </td> 
   <td> yyyy-MM-dd'T'HH:mm:ssZ </td> 
  </tr> 
  <tr> 
   <td> Apenas Hora </td> 
   <td> HH:mm:ss </td> 
  </tr> 
 </tbody>
</table>

### Tamanho da fonte ###

O tamanho do texto padrão usado pelo ZAP. Se você definí-lo como -1 então o tamanho padrão do sistema será usado.
O campo 'Exemplo de fonte' irá mostrar-lhe em que tamanho o texto padrão será exibido.
Essa configuração só terá efeito quando o ZAP for reiniciado.

## Leia também ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiOverview" rel="nofollow">Vis&atilde;o geral da interface do usu&aacute;rio</a></td>
   <td>para uma vis&atilde;o geral da interface do usu&aacute;rio.</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiDialogsOptionsOptions" rel="nofollow">Di&aacute;logos de op&ccedil;&otilde;es</a></td>
   <td>para detalhes das telas de di&aacute;logo de outras Op&ccedil;&otilde;es.</td>
  </tr> 
 </tbody>
</table>

## Links externos ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="https://docs.oracle.com/javase/8/docs/api/java/text/SimpleDateFormat.html" rel="nofollow">Details of Java's SimpleDateFormat</a></td>
  </tr> 
 </tbody>
</table>


[Local Proxies]: HelpUiDialogsOptionsLocalproxy
[sess_o]: HelpUiTlmenuFile
[aba de Hist_rico]: HelpUiTabsHistory