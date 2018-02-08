# Aba de Varredura Ativa #

A aba de Varredura Ativa permite a você executar uma Varredura Ativa (Active Scan) [ ][Link 1].

The 'Scan Policy Manager' button ![equalizer.png][] shows the [Scan Policy Manager][] dialog which allows configuration of [scan policies][].

The 'New Scan' button launches the [Active Scan dialog][] which allows you to specify exactly what should be scanned.

The toolbar provides a set of buttons which allow you to start, stop, pause and resume the scan selected.
A progress bar shows how far the scan of the selected site has progressed.
The 'Current scans' value shows how many scans are currently active - hovering over this value will show a list of the sites being scanned in a popup.
The 'Show scan progress details' button ![system-monitor.png][] launches the [Scan Progress dialog][] which allows you to see details about which rules are running, skip individual rules and see a chart of the responses.

## Menu do botão direito ##

Right clicking on a node will bring up a menu which will allow you to:

### Excluir de ###

This menu has the following submenus:

#### Proxy ####

This will exclude the selected nodes from the proxy. They will still be proxied via ZAP but will not be shown in any of the tabs.
This can be used to ignore URLs that you know are not relevant to the system you are currently testing.
The nodes can be included again via the [diálogo de][di_logo de] dialog

#### Scanner ####

This will prevent the selected nodes from being actively scanned.
The nodes can be included again via the [Session Properties][di_logo de] dialog

#### Spider ####

This will prevent the selected nodes from being spidered.
The nodes can be included again via the [Session Properties][di_logo de] dialog

### Reenviar... ###

This will bring up the [Resend dialog][] which allows you to resend the request after making any changes to it that you want to.

### Novo Alerta... ###

This will bring up the [Add Alert dialog][] which allows you to manually record a new [alert][] against this request.

### Mostrar na Aba de Sites ###

This will show the selected message in the [Sites tab][].

### Ver no Navegador ###

This will open the URL of the selected node in your default browser.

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
   <td> <a href="HelpUiDialogsOptionsAscan" rel="nofollow">Op&ccedil;&otilde;es, tela de Varredura Ativa</a></td>
   <td>para obter detalhes sobre a configura&ccedil;&atilde;o de digitaliza&ccedil;&atilde;o ativo</td>
  </tr> 
 </tbody>
</table>


[Link 1]: HelpStartConceptsAscan
[equalizer.png]: https://github.com/zaproxy/zap-core-help/wiki/images/fugue/equalizer.png
[Scan Policy Manager]: HelpUiDialogsScanpolicymgr
[scan policies]: HelpStartConceptsScanpolicy
[Active Scan dialog]: HelpUiDialogsAdvascan
[system-monitor.png]: https://github.com/zaproxy/zap-core-help/wiki/images/fugue/system-monitor.png
[Scan Progress dialog]: HelpUiDialogsScanprogress
[di_logo de]: HelpUiDialogsSessionSessprop
[Resend dialog]: HelpUiDialogsResend
[Add Alert dialog]: HelpUiDialogsAddalert
[alert]: HelpStartConceptsAlerts
[Sites tab]: HelpUiTabsSites