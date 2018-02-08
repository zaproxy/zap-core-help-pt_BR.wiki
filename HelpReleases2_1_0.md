# Release 2.1.0 #

As seguintes alterações foram feitas nesta versão:

## Mudanças menores: ##

### Problema 355: Permitir fuzzing posicional ###

### Problema 475: Valor customizado para cookie de sessões HTTP ###

### Problema 484: Verificar a versão do java em zap.sh ###

### Problema 496: Permitir visualização da solicitação e resposta ao mesmo tempo na janela principal ###

### Problema 505: Implementação da API de Sessão HTTP ###

### Problema 515: Mudar os complementos para fazerem uso de carga automática de mensagens ###

### Problema 516: Mudar as chaves nas mensagens dos complementos para ficarem com prefixo único ###

### Problema 518: Acrescentar suporte a OData ###

### Edição 537: Opção para browse forçado de arquivos/recursos com extensões definidas pelo usuário ###

### Problema 538: Permitir linhas não sequenciais serem selecionadas no log de histórico ###

### Edição 542: browse de api - exibir janela para habilitar ###

### Problema 551: Acrescentar csrfmiddlewaretoken na lista dos tokens Anti csrf padrão/default ###

### Questão 552: Fazer ZapPortNumberSpinner uma subclasse de ZapNumberSpinner ###

### Problema 553: Acrescentar uma opção para filtrar os alertas pelo seu escopo ###

### Problema 561: opção de copiar URLs com clique no botão direito ###

### Problema 566: Classe abstrata para a criação de pop-ups genéricos ###

### Problema 568: Permitir extensões serem executadas na linha de comando ###

### Problema 569: Permitir vadderura do Spider sem visita prévia ###

### Problema 587: Upgrade para JBroFuzz 2.5 ###

### Problema 592: Não mostrar o menu pop-up principal se não houver itens de menu pop-up visíveis ###

### Problema 597: campo "Autor" mostrado nos Complementos disponíveis (aba de "Loja/Marketplace") ###

### Problema 602: Permitir (explicitamente) escolha do tipo de arquivo ao exportar URLs para arquivo. ###

### Edição 605: interceptação forçada via header ###

### Problema 621: Manipular as solicitações para o URL do proxy (e gerar um arquivo PAC) ###

### Problema 638: Persistir and fazer snapshot de sessões ao invés de salvá-las ###

## Consertos de Bugs: ##

### Problema 150: java.io.IOException em org.owasp.jbrofuzz.system.Logger.checkOrCreateDirs ###

### Problema 205: Uma opção salva anteriormente (Toolbar) não está configurada no início quando "Pedir credenciais de proxy ao iniciar" está marcada. ###

### Problema 317: Mudar de lugar (ou proteger) o botão 'Bin' ###

### Problema 452: API - shutdown assincronamente ###

### Edição 488: categorias de Fuzz disponíveis para a categoria padrão não foram atualizadas após a instalação/desinstalação de um add-on (com arquivos de fuzz) ###

### Edição 490: Re-autenticação só funciona com o scanner ativo ###

### Problema 499: NullPointerException ao desinstalar um complemento com um editor de solicitação manual ###

### Edição 500: NullPointerException ao desinstalar um add-on instalado manualmente ###

### Problema 501: ExtensionFactory mantém referências a Complementos desinstalados (com extensões) ###

### Problema 502: Complementos instalados manualmente não permanecem instalados ###

### Problema 504: Tabela de complementos instalados pode não atualizar depois da instalação manual de um add-on ###

### Problema 507: Guia de início rápido não tem um painel de scroll/rolagem ###

### Problema 508: Alguns add-ons não descarregam todos os seus componentes quando desinstalados ###

### Problema 509: Remover complemento ResourceBundle quando um add-on é desinstalado ###

### Problema 510: Remover HelpSet de complemento quando é desinstalado um add-on ###

### Problema 511: Permitir que Complementos removam rótulos de status em rodapés ###

### Problema 512: Permitir a remoção da etiqueta de status do rodapé adicionada pelo ScanPanel ###

### Problema 513: Footer status labels not immediately shown when an add-on is installed ###

### Problema 514: Forced Browse footer status label still uses spanner icon ###

### Problema 517: Add-ons are added to "main" class loader when installed ###

### Problema 520: MissingResourceException when generating "Alerts" report ###

### Problema 524: Host authentication is used even when disabled ###

### Problema 525: "Report / Export all URLs to File ..." fails ###

### Problema 528: Scan progress dialog can show negative progress times ###

### Problema 533: Default ports 80 and 443 are appended to sites in site tree ###

### Problema 540: Maximised work tabs hidden when response tab position changed ###

### Problema 548: Diff messages are appended to the "Diff" dialogue ###

### Problema 549: Diff menu item enabled when "Sites" tree root node and a child node are selected ###

### Problema 550: Fuzzer - Buffer Overflow stops because of java.sql.SQLDataException: data exception: string data, right truncation ###

### Problema 558: Auto tagging broken ###

### Problema 564: Active scanner can hang if dependencies used ###

### Problema 565: Marketplace: Downloads won't use configured upstream Proxy ###

### Problema 567: Spelling mistake ###

### Problema 574: Spider fails when invoked via the API ###

### Problema 579: Some (build) targets are incorrectly relying on the platform default encoding ###

### Problema 582: NullPointerException while opening a session in daemon mode ###

### Problema 583: NullPointerException while managing a session in daemon mode with "WebSockets" add-on installed ###

### Problema 588: ExtensionHistory.historyIdToRef should be cleared when changing session ###

### Problema 593: Quick Start may start the active scan before waiting for the spider to finish ###

### Problema 614: SessionFixation labels wrong ###

### Problema 616: Spider handles incorrectly form actions containing fragments (\#) ###

### Problema 617: NullPointerException when spidering a context ###

### Problema 622: Local proxy unable to correctly detect requests to itself ###

### Problema 626: Scroll bar of alert text areas is always at the bottom ###

### Problema 627: Allow add-ons to remove main tool bar buttons/separators ###

### Problema 628: Allow add-ons to remove the registered API ###

### Problema 632: Manual Request Editor dialogue (HTTP) configurations not saved correctly ###

### Problema 633: Auto tag scanners are shown in passive scanners table ###

### Problema 634: Empty passive scanner shown in the passive scanners table ###

## Veja também ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpIntro" rel="nofollow">Introdu&ccedil;&atilde;o</a></td>
   <td>a introdu&ccedil;&atilde;o ao ZAP</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpReleasesReleases" rel="nofollow">Vers&otilde;es</a></td>
   <td>conjunto completo dos releases</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpCredits" rel="nofollow">Cr&eacute;ditos</a></td>
   <td>as pessoas e grupos que tornaram este release poss&iacute;vel</td>
  </tr> 
 </tbody>
</table>