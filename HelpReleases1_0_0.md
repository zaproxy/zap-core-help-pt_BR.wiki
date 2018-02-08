# Release 1.0.0 #

Este release trouxe as seguintes mudanças:

## Alterações significativas: ##

### Telas de ajuda ###

As telas de ajuda foram acrescentadas para todas as funcionalidades proporcionadas pelo ZAP.
Foi também implementada ajuda sensível a contexto, de modo que quando você aperta a tecla F1 aparecerá a tela de ajuda associada justamente à aba que você selecionou para trabalhar.

### Pontos de interrupção ###

A implementação de [Break Points (pontos de interrupção ou pausa)][Break Points _pontos de interrup_o ou pausa] foi alterada para aproximar-se mais daquela proporcionada pelos Ambientes Integrados de Desenvolvimento de software.
Os controles de break point foram movidos para a nova [Barra de Ferramentas Superior][].
Os break points agora também podem ser criados clicando-se com o botão direito nas abas de [Sites][] e [Histórico][Hist_rico].

### Menu de Relatório ###

O [Menu de Relatório][Menu de Relat_rio] foi bastante alterado e agora inclui os seguintes itens:

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Gerar Relat&oacute;rio...</td>
   <td>Que agora gera os relat&oacute;rios solicitados</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Exportar Mensagens para o Arquivo...</td>
   <td>Movido do Menu <a href="HelpUiTlmenuFile" rel="nofollow">Arquivos</a></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Exportar Respostas para o Arquivo...</td>
   <td>Movido do Menu <a href="HelpUiTlmenuFile" rel="nofollow">Arquivos</a></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Exportar TODAS as URLs para o Arquivo...</td>
   <td>Nova funcionalidade</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Comparar com outra sess&atilde;o...</td>
   <td>Nova funcionalidade</td>
  </tr> 
 </tbody>
</table>

### Busca de histórico aperfeiçoada ###

A nova [Aba de Busca][] permite que você busque expressões regulares em todas as URLs, solicitações e respostas.
Os botões Seguinte e Anterior permitem a você visualizar os termos localizados nas Abas de [Solicitações][Solicita_es] e [Respostas][].


### Filtro de Histórico ###

[A Barra de Ferramentas do Filtro de Histórico][Hist_rico] foi acrescentada para permitir que você restrinja as requests (solicitações) a serem exibidas.
As requests podem ser filtradas com base nos métodos HTTP, códigos de resultados HTTP e também em quaisquer [tags][], [alertas][]ou [notas][] que tenham sido aplicadas.

### Notas ###

Você pode associar [notas][] com qualquer request.

### Tags múltiplas ###

Agora você pode associar múltiplas [tags][] com qualquer request.

### Mais controle sobre os alertas ###

O [diálogo Acrescentar Alerta][di_logo Acrescentar Alerta] permite a você acrescentar ou alterar um alerta manualmente.

### Novo encoder/decoder ###

Um novo [diálogo de Codificar/Decodificar/Hash][di_logo de Codificar_Decodificar_Hash] substituiu o Encoder/decoder anterior.

### Varredura passiva ###

[A varredura passiva][] foi incluída.
Neste release o ZAP usará apenas varredura passiva para acrescentar automaticamente [tags][].
Em futuros releases ela poderá também levantar [alertas][] para problemas em potencial.

## Pequenas mudanças: ##

### Barra de Ferramentas do Nível Superior ###

[A Barra de Ferramentas do Nível Superior][Barra de Ferramentas Superior] foi acrescentada, oferecendo um conjunto de botões de setup para funcionalidades de uso frequente.

### Rodapé com sumário de alertas ###

Alertas Altos, Médios, Baixos e Informacionais [agora][alertas] são exibidos no [rodapé][rodap].

### Novo 'look & feel' ###

Foi utilizado um novo look & feel 'Nimbus'.

### Manipulação de password de proxy ###

[A tela de Opções de Conexão][A tela de Op_es de Conex_o] tem uma nova opção que é 'Pedir credenciais do proxy no start up'.
Se esta opção estiver selecionada, então a sua senha de proxy não será armazenada em disco.

### Reenviar da aba de Sites ###

A [Aba de Sites][Sites] tem um novo item de menu no botão direito do mouse. Ele permite a você reenviar o request depois de fazer alguma modificação que deseje.

### Diretório de usuário mantido entre sessões ###

O último diretório utilizado pelo usuário agora é armazenado no arquivo de config, de modo que fica preservado entre uma sessão e outra.

## Leia também ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpIntro" rel="nofollow">Introdu&ccedil;&atilde;o</a></td>
   <td>a introdu&ccedil;&atilde;o ao ZAP</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpReleasesReleases" rel="nofollow">Releases</a></td>
   <td>o conjunto completo dos releases</td>
  </tr> 
 </tbody>
</table>


[Break Points _pontos de interrup_o ou pausa]: HelpStartConceptsBreakpoints
[Barra de Ferramentas Superior]: HelpUiTltoolbar
[Sites]: HelpUiTabsSites
[Hist_rico]: HelpUiTabsHistory
[Menu de Relat_rio]: HelpUiTlmenuReport
[Aba de Busca]: HelpUiTabsSearch
[Solicita_es]: HelpUiTabsRequest
[Respostas]: HelpUiTabsResponse
[tags]: HelpStartConceptsTags
[alertas]: HelpStartConceptsAlerts
[notas]: HelpStartConceptsNotes
[di_logo Acrescentar Alerta]: HelpUiDialogsAddalert
[di_logo de Codificar_Decodificar_Hash]: HelpUiDialogsEnc_dec
[A varredura passiva]: HelpStartConceptsPscan
[rodap]: HelpUiFooter
[A tela de Op_es de Conex_o]: HelpUiDialogsOptionsConnection