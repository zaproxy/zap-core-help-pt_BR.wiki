# Barra de Ferramentas Superior #

Esta barra de ferramentas fornece um conjunto de controles para as funcionalidades mais usadas.

## Modo suspenso ##

Isso permite que você altere o [modo][] atual.

## ![171.png][] Nova sessão ##

este botão é o mesmo que o item de menu do [menu arquivo][] 'Nova sessão'.

## ![047.png][] Sessão aberta ##

este botão é o mesmo que o item de menu de 'Sessão aberta' do [menu arquivo][].

## ![096.png][] Persistir sessão... ##

Este botão é o mesmo que o item de menu do [menu arquivo][] 'Persistir Sessão...'.

## ![camera.png][]Instantâneo de Sessão ##

este botão é o mesmo que no item de menu de 'Instantâneo de Sessão' do [menu arquivo][].

## ![024.png][] Propriedades da sessão... ##

Este botão é o mesmo que o item de menu de 'Propriedades' do [menu arquivo][].

## ![041.png][] Opções... ##

Este botão é o mesmo de Opções de [Ferramentas][].

## ![ui-tab-show.png][] Mostrar todas as guias ##

Este botão revela todas as guias ocultas.

## ![ui-tab-hide.png][] Ocultar abas sem alfinete ##

este botão oculta todas as guias não estão com 'alfinete '. Guias podem ser fixadas e liberadas por meio dos ícones de 'alfinete' que são mostrados quando a aba é selecionada.

## ![ui_tab_text.png][] Mostrar ícones e nomes de abas ##

Este botão alterna a exibição dos nomes de abas.

## ![expand_sites.png][] Expandir aba de Sites ##

isso altera a exibição para que a janela de 'árvore' que contém a guia Sites estende-se por toda a extensão do lado esquerdo.
Isto reduzirá a quantidade de espaço disponível para a janela de 'informações'.

## ![expand_info.png][]Expandir informações das abas ##

Isso altera a exibição para que a janela de 'informações' ocupe por toda a largura da parte inferior.
Isto reduzirá o espaço disponível para a janela de 'árvore'.

## ![expand_full.png][] Layout completo ##

isso altera a exibição para que a guia selecionada ocupe a tela inteira.
Isso é útil quando usando o ZAP em telas pequenas.

## ![layout_tabbed.png][] Guias de request e resposta ao lado ##

isso altera a exibição para que as guias de solicitação e resposta fiquem lado a lado.
Isto aumenta as informações que podem ser exibidas, mas significa que você não pode ver a solicitação e a resposta ao mesmo tempo.

## ![layout_vertical_split.png][] Request mostrado acima resposta ##

Isso altera a exibição para que o painel de request seja mostrado acima do painel de resposta.
Isso diminui as informações que podem ser exibidas, mas significa que você pode ver a solicitação e a resposta ao mesmo tempo.

## ![layout_horizontal_split.png][] Painéis de solicitação e resposta ao lado ##

isso altera a exibição para que o painel de pedido seja mostrado à esquerda do painel de resposta.
Isso diminui as informações que podem ser exibidas, mas significa que você pode ver a solicitação e a resposta ao mesmo tempo.

## ![152.png][] / ![151.png][] Ligar / Desligar interrupção em todas as solicitações e respostas ##

Isso Liga e Desliga um[ponto de interrupção][ponto de interrup_o]'global' que vai capturar e exibir o próximo request ou resposta na [Aba de Interrupções][Aba de Interrup_es].
Você pode então alterar qualquer parte da solicitação ou resposta e enviá-las para o aplicativo de destino, pressionando qualquer dos botões 'Passo' ou 'Continuar'.
Como alternativa, você pode pressionar o botão 'Drop' para abandonar a solicitação ou resposta.
Você pode escolher entre botões 'combinado' ou separados para as solicitações e respostas através da [tela de opções de pontos de interrupção][tela de op_es de pontos de interrup_o]

## ![105.png][] / ![105r.png][] Ligar / Desligar interrupções em todos os requests ##

Isso liga e desliga um [ponto de interrupção][ponto de interrup_o]'global' que vai capturar e exibir a próxima solicitação/request na [aba de interrupções][Aba de Interrup_es].
Em seguida, você pode alterar qualquer parte da solicitação e enviá-la para o aplicativo de destino, pressionando qualquer dos botões 'Passo' ou 'Continuar'.
Alternativamente você pode pressionar o botão de 'Drop' para abandonar o request.
Você pode alternar entre um único botão 'combinado' oui dois separados para as solicitações e respostas, através da [tela de opções de pontos de interrupção][tela de op_es de pontos de interrup_o]

## ![106.png][] / ![106r.png][] Ligar / Desligar interrupção em todas as respostas ##

Isso liga e desliga um [ponto de interrupção][ponto de interrup_o]'global' que irá interceptar e exibir a próxima resposta na [Aba de Interrupções][Aba de Interrup_es].
Você então pode alterar qualquer parte da resposta que quiser e enviá-la para seu navegador pressionando qualquer dos botões 'Passo' ou 'Continuar'.
Alternativamente você pode pressionar o botão de 'Drop' para abandonar a request.
Você pode alternar entre um botão 'combinado' ou dois separados para as solicitações e respostas através da [tela de opções de pontos de interrupção][tela de op_es de pontos de interrup_o]

## ![143.png][] Passo ##

isso permite que a request ou resposta retidos continuem seu caminho para o aplicativo ou para o seu navegador com quaisquer alterações que você tenha feito.
O [ponto de interrupção][ponto de interrup_o]'global' permanecerá definido para que a próxima solicitação ou resposta também seja capturada.
Este botão é habilitado somente quando uma solicitação ou resposta são capturados.

## ![131.png][] Continuar ##

o [ponto de interrupção][ponto de interrup_o]'global' será desligado para que as solicitações e respostas seguintes não sejam mais capturadas pelo ZAP - a menos que você tenha definido pontos de interrupção em URLs específicas.
Este botão é habilitado somente quando uma solicitação ou resposta é capturada.

## ![150.png][] Drop ##

isso descarta solicitação ou resposta retida para que não seja passada para o aplicativo ou seu navegador.
Este botão é habilitado somente quando uma solicitação ou resposta é capturada.

## ![break_add.png][] Adicionar um ponto de interrupção HTTP personalizado ##

isso exibe a caixa de diálogo [Adicionar ponto de interrupção][Adicionar ponto de interrup_o] que permite a você especificar os critérios para um [ponto de interrupção][ponto de interrup_o].

## ![equalizer.png][]  Scan Policy Manager... ##

Shows the [Scan Policy Manager][] dialog which allows configuration of [scan policies][].

## ![block.png][]  Manage Add-ons ##

This shows the [Manage Add-ons][] dialog which allows you to discover, install and update add-ons from the online marketplace.
It also allows you to uninstall add-ons.

## ![forcedUserOff.png][] /  ![forcedUserOn.png][]  Forced User Mode On / Off ##

This switches forced user mode on and off.
The button is only enabled when you have defined a forced user for at least one [context][], which can be done via the [Session Contexts][] dialog.

Observe que [Complementos][] pode inserir botões adicionais.

## Leia também ##

    [Visão geral da interface do usuário][Vis_o geral da interface do usu_rio]


<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpStartStart" rel="nofollow">Iniciando</a></td>
   <td>para detalhes sobre como come&ccedil;ar a usar o ZAP</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiDialogsDialogs" rel="nofollow">Caixas de di&aacute;logo</a></td>
   <td>para detalhes das caixas de di&aacute;logo ou pop-ups </td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpIntro" rel="nofollow">Introdu&ccedil;&atilde;o</a></td>
   <td>Introdu&ccedil;&atilde;o ao ZAP</td>
  </tr> 
 </tbody>
</table>


[modo]: HelpStartConceptsModes
[171.png]: https://github.com/zaproxy/zap-core-help/wiki/images/16/171.png
[menu arquivo]: HelpUiTlmenuFile
[047.png]: https://github.com/zaproxy/zap-core-help/wiki/images/16/047.png
[096.png]: https://github.com/zaproxy/zap-core-help/wiki/images/16/096.png
[camera.png]: https://github.com/zaproxy/zap-core-help/wiki/images/fugue/camera.png
[024.png]: https://github.com/zaproxy/zap-core-help/wiki/images/16/024.png
[041.png]: https://github.com/zaproxy/zap-core-help/wiki/images/16/041.png
[Ferramentas]: HelpUiTlmenuTools
[ui-tab-show.png]: https://github.com/zaproxy/zap-core-help/wiki/images/fugue/ui-tab-show.png
[ui-tab-hide.png]: https://github.com/zaproxy/zap-core-help/wiki/images/fugue/ui-tab-hide.png
[ui_tab_text.png]: https://github.com/zaproxy/zap-core-help/wiki/images/ui_tab_text.png
[expand_sites.png]: https://github.com/zaproxy/zap-core-help/wiki/images/expand_sites.png
[expand_info.png]: https://github.com/zaproxy/zap-core-help/wiki/images/expand_info.png
[expand_full.png]: https://github.com/zaproxy/zap-core-help/wiki/images/expand_full.png
[layout_tabbed.png]: https://github.com/zaproxy/zap-core-help/wiki/images/layout_tabbed.png
[layout_vertical_split.png]: https://github.com/zaproxy/zap-core-help/wiki/images/layout_vertical_split.png
[layout_horizontal_split.png]: https://github.com/zaproxy/zap-core-help/wiki/images/layout_horizontal_split.png
[152.png]: https://github.com/zaproxy/zap-core-help/wiki/images/16/152.png
[151.png]: https://github.com/zaproxy/zap-core-help/wiki/images/16/151.png
[ponto de interrup_o]: HelpStartConceptsBreakpoints
[Aba de Interrup_es]: HelpUiTabsBreak
[tela de op_es de pontos de interrup_o]: HelpUiDialogsOptionsBreakpoints
[105.png]: https://github.com/zaproxy/zap-core-help/wiki/images/16/105.png
[105r.png]: https://github.com/zaproxy/zap-core-help/wiki/images/16/105r.png
[106.png]: https://github.com/zaproxy/zap-core-help/wiki/images/16/106.png
[106r.png]: https://github.com/zaproxy/zap-core-help/wiki/images/16/106r.png
[143.png]: https://github.com/zaproxy/zap-core-help/wiki/images/16/143.png
[131.png]: https://github.com/zaproxy/zap-core-help/wiki/images/16/131.png
[150.png]: https://github.com/zaproxy/zap-core-help/wiki/images/16/150.png
[break_add.png]: https://github.com/zaproxy/zap-core-help/wiki/images/16/break_add.png
[Adicionar ponto de interrup_o]: HelpUiDialogsAddbreak
[equalizer.png]: https://github.com/zaproxy/zap-core-help/wiki/images/fugue/equalizer.png
[Scan Policy Manager]: HelpUiDialogsScanpolicymgr
[scan policies]: HelpStartConceptsScanpolicy
[block.png]: https://github.com/zaproxy/zap-core-help/wiki/images/fugue/block.png
[Manage Add-ons]: HelpUiDialogsManageaddons
[forcedUserOff.png]: https://github.com/zaproxy/zap-core-help/wiki/images/fugue/forcedUserOff.png
[forcedUserOn.png]: https://github.com/zaproxy/zap-core-help/wiki/images/fugue/forcedUserOn.png
[context]: HelpStartConceptsContexts
[Session Contexts]: HelpUiDialogsSessionContexts
[Complementos]: HelpStartConceptsAddons
[Vis_o geral da interface do usu_rio]: HelpUiOverview