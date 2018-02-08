# Release 1.2.0 #

Este release trouxe as seguintes mudanças:

## Alterações significativas: ##

### Vazamentos de memória ###

Vazamentos de memória foram corrigidos para a [varredura ativa][] e [spider][].

### Invocar aplicações ###

Aplicações externas agora podem ser chamadas das abas de site e histórico.

### Varredura passiva ###

A [Varredura passiva][] agora procura por vulnerabilidades, tais como:

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Formul&aacute;rios autoComplet&aacute;veis com campos de senha</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Cookies sem o sinalizador 'HttpOnly'</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Cookies de SSL sem o sinalizador 'seguro'</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Autentica&ccedil;&atilde;o fraca</td>
  </tr> 
 </tbody>
</table>

## Pequenas mudanças: ##

### Relatórios XML ###

Um novo item de menu 'Gerar relatório XML...' está agora incluído no menu superior [Relatórios][Relat_rios] .

### Editor de requests manuais e diálogo de reenvio ###

Requests submetidos pelo [Editor Manual de Requests][] e [Diálogos de Reenvio][Di_logos de Reenvio] agora são mostrados nas abas [Sites][] e [Histórico][Hist_rico] .
Um novo menu suspenso de 'Método' permite que você alterne entre os métodos HTTP, movendo automaticamente parâmetros entre a URL e o corpo quando um método POST é selecionado ou desselecionado.

### Interface de Alertas ###

A aba de [Sites][] mostra agora quaisquer alertas como sinalizadores (bandeirinhas) à direita dos nomes de nós.
Os totais de alertas no [rodapé][rodap] agora mostram o total de diferentes tipos de alertas, em vez do número total de ocorrências.

### Opção de retardo de varredura ativa ###

O atraso em milissegundos entre cada solicitação de [varredura ativa][] agora pode ser definido através da [Tela de opções da Varredura Ativa][Tela de op_es da Varredura Ativa]. Isto irá aumentar o tempo que leva uma varredura ativa, mas irá reduzir a carga no alvo.

### Alterações de interface do usuário ###

A aba de [Sites][] agora ocupa todo o lado esquerdo - isto pode ser mudado através da tela [Opções de Exibição,][Tela de op_es da Varredura Ativa] se for necessário.

A 'barra de ferramentas' nas abas de [Request][], [Resposta][] e [Encerrar][] e o [Editor Manual de Requisições][Editor Manual de Requests] e o diálogo [de Reenvio][Di_logos de Reenvio] agora ficam na parte superior, ao invés de ficar embaixo.

A contagem de varreduras no [rodapé][rodap] agora é exibida no lado direito da tela.



## Leia também ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpIntro" rel="nofollow">Introdu&ccedil;&atilde;o</a></td>
   <td>Introdu&ccedil;&atilde;o ao ZAP</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpReleasesReleases" rel="nofollow">Releases</a></td>
   <td>o conjunto completo dos releases</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpCredits" rel="nofollow">Cr&eacute;ditos</a></td>
   <td>pessoas e grupos que tornaram este release poss&iacute;vel</td>
  </tr> 
 </tbody>
</table>


[varredura ativa]: HelpStartConceptsAscan
[spider]: HelpStartConceptsSpider
[Varredura passiva]: HelpStartConceptsPscan
[Relat_rios]: HelpUiTlmenuReport
[Editor Manual de Requests]: HelpUiDialogsMan_req
[Di_logos de Reenvio]: HelpUiDialogsResend
[Sites]: HelpUiTabsSites
[Hist_rico]: HelpUiTabsHistory
[rodap]: HelpUiFooter
[Tela de op_es da Varredura Ativa]: HelpUiDialogsOptionsAscan
[Request]: HelpUiTabsRequest
[Resposta]: HelpUiTabsResponse
[Encerrar]: HelpUiTabsBreak