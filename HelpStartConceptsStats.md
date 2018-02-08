# Estatísticas #

ZAP mantém estatísticas que podem ajudá-lo a entender o que realmente está acontecendo, ao interagir com aplicativos grandes.

As estatísticas estão disponíveis através da [API][] e também podem ser enviadas para um servidor de Statsd quando configurado através da [tela de opções de estatísticas][tela de op_es de estat_sticas].

### Estatísticas baseadas em site ###

Estatísticas mantidas com base em sites incluem:

 *  códigos de resposta, por exemplo:
    
     *  stats.Code.200
     *  stats.Code.200
 *  tempos de resposta em ms (usar uma escala logarítmica), por exemplo:
    
     *  stats.responseTime.1
     *  stats.responseTime.2
     *  stats.responseTime.4
     *  stats.responseTime.8
     *  stats.responseTime.16
 *  tipos de conteúdo, por exemplo:
    
     *  stats.contentType.text/css
     *  stats.contentType.text/html;charset=utf-8
 *  [tags][], por exemplo:
    
     *  stats.tag.Password
     *  stats.tag.Hidden
 *  anticsrf tokens gerados:
    
     *  stats.acsrf.anticsrf
 *  Informações de autenticação:
    
     *  stats.auth.Success (número de sucessos de autenticação)
     *  stats.auth.Failure (número de falhas de autenticação)
     *  stats.auth.State.LoggedIn (número de respostas que parecem ter logado)
     *  stats.auth.State.LoggedOut (número de respostas que parecem ter feito logout)
     *  stats.auth.State.noindicator (número de respostas onde não há indicadores de login ou logout)
     *  stats.auth.State.Unknown (número de respostas que não contêm qualquer registro de login ou logout)

## Ver também ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiOverview" rel="nofollow">Vis&atilde;o geral da interface do usu&aacute;rio</a></td>
   <td>para uma vis&atilde;o geral a interface do usu&aacute;rio</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpStartConceptsConcepts" rel="nofollow">Destaques</a></td>
   <td>fornecidos pelo ZAP</td>
  </tr> 
 </tbody>
</table>


[API]: HelpStartConceptsApi
[tela de op_es de estat_sticas]: HelpUiDialogsOptionsStats
[tags]: HelpStartConceptsTags