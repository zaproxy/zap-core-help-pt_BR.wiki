# Aba Spider #

A aba Spider mostra o conjunto de URIs únicas encontradas pelo [Spider][] durante as varreduras.

O botão 'Nova Varredura' lança o [diálogo do Spider][di_logo do Spider], para permitir que você especifique exatamente o que deve ser escaneado.
O Spider pode ser executado em vários Sites ao mesmo tempo e os resultados de cada verificação são mostrados selecionando-se a varredura através do menu suspenso 'Progresso'.

A barra de ferramentas mostra informações sobre uma varredura e permite controlá-la. Ela fornece um conjunto de botões que permite:

 *  ![botão de pausa][bot_o de pausa] Pausar (e reiniciar) a varredura de spider selecionada ![botão de reinício][bot_o de rein_cio];
 *  ![botão de parada/Stop][bot_o de parada_Stop] Interromper a varredura de spider selecionada;
 *  ![botão 'limpar varreduras'][bot_o _limpar varreduras] Limpar varreduras concluídas;
 *  ![botão 'mostrar mensagens'][bot_o _mostrar mensagens] Mostrar/ocultar mensagens - Mostra/oculta uma aba (Mensagens chamadas) que exibe todas as mensagens HTTP enviadas pela varredura de spider selecionada;
 *  ![botão 'opções de spider'][bot_o _op_es de spider] Abrir a [Tela de Opções de Spider][Tela de Op_es de Spider].

A barra de progresso mostra o quanto progrediu a varredura de spider selecionada. Também é mostrado o número de varreduras de spider ativas e o número de URIs encontrado para a varredura selecionada.

Para cada URI encontrada você pode ver:

 *  Processdo - se a URI foi processada pelo Spider ou foi ignorada dessa busca por causa de uma regra (por exemplo, estar fora do escopo)
 *  Método - o método HTTP, por exemplo GET ou POST, através do qual o recurso deve ser acessado
 *  URI - o recurso encontrado
 *  Flags - qualquer informação sobre a URI (por exemplo, se é uma semente/seed ou porque não foi processada)

For each spider message, shown under the Messages tab, you can see details of the request sent and response received, moreover it's indicated, in the column `Processed`, whether or not the message was processed (that is, the response was successfully received and parsed).

## See also ##

<table> 
 <tbody>
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpUiOverview" rel="nofollow">UI Overview</a></td> 
   <td>for an overview of the user interface</td> 
  </tr> 
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpStartConceptsSpider" rel="nofollow">Spider</a></td> 
   <td>for an overview of the Spider</td> 
  </tr> 
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpUiDialogsOptionsSpider" rel="nofollow">Spider Options screen</a></td> 
   <td>for an overview of the Spider Options</td> 
  </tr> 
 </tbody>
</table>


[Spider]: HelpStartConceptsSpider
[di_logo do Spider]: HelpUiDialogsSpider
[bot_o de pausa]: https://github.com/zaproxy/zap-core-help/wiki/images/16/141.png
[bot_o de rein_cio]: https://github.com/zaproxy/zap-core-help/wiki/images/16/131.png
[bot_o de parada_Stop]: https://github.com/zaproxy/zap-core-help/wiki/images/16/142.png
[bot_o _limpar varreduras]: https://github.com/zaproxy/zap-core-help/wiki/images/fugue/broom.png
[bot_o _mostrar mensagens]: https://github.com/zaproxy/zap-core-help/wiki/images/16/178.png
[bot_o _op_es de spider]: https://github.com/zaproxy/zap-core-help/wiki/images/16/041.png
[Tela de Op_es de Spider]: HelpUiDialogsOptionsSpider