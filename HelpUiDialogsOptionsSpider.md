# Tela de opções do spider #

Esta tela permite que você configure as opções do  href="../../../start/concepts/spider.html">spider.

Note-se que modificar a maioria dessas opções também afeta a execução do spider.

### Profundidade máxima de busca ###

O parâmetro define a profundidade máxima no processo de busca, no qual uma página deva ser encontrada para ser processada. Recursos encontrados mais abaixo deste nível não são buscados nem analisados pelo spider.

A profundidade é calculada a partir de 'sementes' (pontos de partida), então, se uma varredura do spider começa com apenas uma única URL (por exemplo, qualquer URL para o spider), a profundidade é calculada a partir deste nível. No entanto, se o exame começa com várias sementes (pontos de partida) um recurso é processado se a sua profundidade em relação a *qualquer* das sementes é menor do que aquele definido.

### Número de segmentos (threads) usados ###

O spider é multi-threaded e este é o número que define o número máximo de threads de trabalho utilizados no processo de rastreamento. Alterar este parâmetro não tem efeito sobre qualquer rastreamento já em andamento.

### Duração máxima ###

A extensão máxima de tempo que o spider deve ser executado, medido em minutos. Zero (o padrão) significa que o spider irá rodar até encontrar todos os links que conseguir.

### Número máximo de nós "filhos" a percorrer ###

Este parâmetro limita o número de "filhos" que serão rastreados em cada nó na árvore.
Isso é útil para aplicativos baseados em dados, que têm um grande número de 'páginas' contendo exatamente o mesmo código, mas com dados diferentes - por exemplo, de um banco de dados.
Por padrão, o número é definido como zero, o que significa que não há limites aplicados ao número de "filhos" rastreados.

### Maximum parse size ###

Defines the maximum size, in bytes, that a response might have to be parsed. This allows the spider to skip big responses/files.

### Domains Always in Scope ###

Allows to manage the domains, string literals or regular expressions, that are in the spider's scope. The normal behavior of the spider is to only follow links to resources found on the same domain as the page where the scan started. However, this option allows you to define additional domains that are considered "in scope" during the crawling process. Pages on these domains are processed during the scan.

### Query parameters handling ###

When crawling, the Spider has an internal mechanism that marks which pages were already visited, so they are not processed again. When this check is made, the way the URIs parameters are handled is set using this option. There are three available options:

 *  **Ignorar parâmetros completamente** \- se www.example.org/? barra = 456 é visitado, em seguida www.example.org/? foo = 123 não será visitado
 *  **Considerar apenas o nome do parâmetro** (ignorar o valor do parâmetro) - se www.example.org/? foo = 123 é visitado, em seguida www.example.org/? foo = 456 não ser visitado, mas www.example.org/? barra = 789 ou www.example.org/? foo = 456 & barra = 123 serão visitados
 *  **Considerar tanto o nome quanto o valor do parâmetro** \- se www.example.org/? 123 é visitada, algum outra URI diferente (incluindo, por exemplo, www.example.org/? foo = 456 ou www.example.org/? barra = abc) serão visitados

### Send "Referer" header ###

If the spider requests should be sent with the "Referer" header.

### Accept Cookies ###

If the spider scans should accept cookies while spidering. If enabled the Spider will properly handle any cookies received from the server and will send them back accordingly. If the option is disabled, the Spider will not send any cookies in its requests. For example, this might control whether or not the Spider uses the same session throughout a spidering scan.
When accepting cookies the cookies are not shared between spider scans, each scan has its own cookie jar.
This option has low priority, the Spider will respect other (global) options related to the HTTP state. This option is ignored if, for example, the option [Enable Session Tracking (Cookie)][Enable Session Tracking _Cookie] is enabled, when spidering as a [User][] or when a [HTTP Session][] is active.

### Process forms ###

During the crawling process, the behaviour of the spider when it encounters HTML forms is defined by this option. If disabled, the HTML forms will not be processed at all. If enabled, the HTML forms with the method defined as HTTP GET will be submitted with some generated values. The behaviour when encountering forms with the method defined as HTTP POST is configured by the next option.

### POST forms ###

As briefly described in the previous paragraph (Process Forms), this option configures the behaviour of the spider when *Processar formulários* is enabled and when encountering HTML forms that have to be POSTed.

### Parse HTML Comments ###

This option defines whether the spider should also spider the HTML comments searching for links to resources. Only the resources found in commented valid HTML tags will be processed.

### Parse 'robots.txt' files ###

This option defines whether the spider should also spider the robots.txt files found on websites, searching for links to resources. This option does not define whether the spider should follow the rules imposed by the robots.txt file.

### Handle OData-specific parameters ###

This options defines whether the spider should try to detect OData-specific parameters (i.e. resources identifiers) in order to properly process them according to the rule defined by the "Query parameters handling" option.

## Ver também ##

<table> 
 <tbody>
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpUiOverview" rel="nofollow">Vis&atilde;o geral da interface do usu&aacute;rio</a></td> 
   <td>para uma vis&atilde;o geral da interface do usu&aacute;rio</td> 
  </tr> 
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpStartConceptsSpider" rel="nofollow">Spider</a></td> 
   <td>para uma vis&atilde;o geral do spider</td> 
  </tr> 
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpUiTabsSpider" rel="nofollow">Aba Spider</a></td> 
   <td>para uma vis&atilde;o geral do guia do spider</td> 
  </tr> 
 </tbody>
</table>


[Enable Session Tracking _Cookie]: HelpUiTlmenuEdit
[User]: HelpStartConceptsUsers
[HTTP Session]: HelpStartConceptsHttpsessions