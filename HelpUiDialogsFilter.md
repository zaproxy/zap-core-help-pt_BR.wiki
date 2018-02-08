# Filtro #

**NOTE: Filters have in effect been replaced by Replacer add-on and scripts which are more powerful and flexible.
Filters will be removed in a future version of ZAP.**

Isso permite que você defina [filtros][] que são aplicados para solicitações e respostas.

Os seguintes filtros são suportados por padrão.

## Modificar o user agent para outros navegadores ##

## Detectar conteúdo inseguro ou potencialmente malicioso em respostas HTTP ##

## Detectar e alertar tentativas de 'Set-cookie' em respostas HTTP por modificação ##

## Burlar cache do navegador (Ignorar IfModifiedSince) ##

## Fazer log dos cookies enviados pelo navegador ##

## Fazer log de queries GET únicas em arquivo ##

## Fazer log de queries POST únicas em arquivo ##

## Fazer log de requests e respostas em arquivo ##

## Substituir o corpo das requisições HTTP utilizando um padrão definido ##

## Substituir o cabeçalho das requisições HTTP utilizando um padrão definido ##

## Substituir o corpo das respostas HTTP utilizando um padrão definido ##

## Substituir o cabeçalho das respostas HTTP utilizando um padrão definido ##

## Enviar ID de requisição de sessão ##

Este filtro irá adicionar uma tag especial de cabeçalho para cada solicitação enviada ao servidor. Assim você pode rastrear as solicitações do ZAP, ao investigar sua própria aplicação web. É útil ter uma identificação distinta para várias solicitações, ao analisar, por exemplo, arquivos de log do servidor HTTP.

O cabeçalho de solicitação é modificado como abaixo (exemplo):

``````````
X-ZAP-RequestID: –
``````````

 *  `sessionName` é o nome da sessão codificado para URL
 *  `number` começa em um; é incrementado em cada request; é válido somente na sessão

## Acessado via ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiTlmenuTools" rel="nofollow">Menu de ferramentas de n&iacute;vel superior</a></td>
   <td>Item de menu 'Filtro...'</td>
  </tr> 
 </tbody>
</table>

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
   <td> <a href="HelpUiDialogsDialogs" rel="nofollow">Caixas de di&aacute;logo</a></td>
   <td>para obter detalhes das caixas de di&aacute;logo ou pop-ups </td>
  </tr> 
 </tbody>
</table>


[filtros]: HelpStartConceptsFilters