# Aba de Break #

A aba de Break permite a você alterar uma request ou resposta quando elas são retidas pelo ZAP através de um [ponto de interrupção][ponto de interrup_o].
Ela permite que você altere os elementos, coisa que você não seria capaz de mudar através do seu navegador, incluindo:

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td>O cabe&ccedil;alho</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td>Campos ocultos</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td>Campos desativados</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td>Campos que usam javascript para filtrar caracteres ilegais</td>
  </tr> 
 </tbody>
</table>

Esta funcionalidade é uma chave para efetivamente fazer pentest do seu aplicativo.

Os 2 painéis conterão apenas aquilo que o ZAP pegar numa solicitação ou resposta.
Você pode mudar alguma coisa nestes dois painéis e em seguida, encaminhar a solicitação ou resposta usando os botões sobre a [Barra de ferramentas de nível superior][Barra de ferramentas de n_vel superior].

Pull-downs permitem que você selecione diferentes [visualizações][visualiza_es] para o cabeçalho e corpo de solicitação ou resposta.

Quando a Aba de Break não estiver em uso seu ícone é uma cruz cinza: ![101grey.png][].
Quando um [ponto de interrupção][ponto de interrup_o] é atingido, o ícone guia é alterado para uma cruz vermelha: ![101.png][]


## Menu do botão direito ##

Clicar com o botão direito em um nó faz aparecer um menu que lhe permitirá:

### Procurar... ###

Isso irá abrir o [diálogo Localizar][di_logo Localizar].

### Codificar/Decodificar/Hash... ###

Isso irá abrir o [diálogo de Codificar/Decodificar/Hash][di_logo de Codificar_Decodificar_Hash].
Se você tem algum texto realçado, ele será automaticamente incluído na caixa de diálogo.

### Copiar ###

Isso irá copiar a seqüência de caracteres selecionada para a área de transferência.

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
   <td> <a href="HelpUiTabsBreakpoints" rel="nofollow">Aba dos pontos de interrup&ccedil;&atilde;o</a></td>
   <td>para obter detalhes sobre como alterar ou excluir pontos de interrup&ccedil;&atilde;o</td>
  </tr> 
 </tbody>
</table>


[ponto de interrup_o]: HelpStartConceptsBreakpoints
[Barra de ferramentas de n_vel superior]: HelpUiTltoolbar
[visualiza_es]: HelpUiViews
[101grey.png]: https://github.com/zaproxy/zap-core-help/wiki/images/16/101grey.png
[101.png]: https://github.com/zaproxy/zap-core-help/wiki/images/16/101.png
[di_logo Localizar]: HelpUiDialogsFind
[di_logo de Codificar_Decodificar_Hash]: HelpUiDialogsEnc_dec