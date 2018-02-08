# Spider #

O spider é uma ferramenta usada para detectar automaticamente novos recursos (URLs) em um determinado Site. Começa com uma lista de URLs para visitar, chamadas de sementes, que dependem de como o spider é iniciado. O spider então visita essas URLs, identifica todos os hiperlinks na página e os adiciona à lista de URLs para visitar e assim o processo continua recursivamente, à medida em que novos recursos/URLs são encontrados.

O spider pode ser configurado e iniciado usando-se o [diálogo de spider][di_logo de spider].

Durante o processamento de uma URL, o Spider faz uma solicitação para buscar o recurso e em seguida analisa a resposta, identificando os hiperlinks. Atualmente tem o seguinte comportamento para processar as respostas:

#### HTML ####

Processa as tags específicas, identificando links em direção a novos recursos:

 *  Base - manipulação adequada
 *  A, Link, Area - atributo 'href'
 *  Frame, IFrame, Script, Img - atributo 'src'
 *  Meta - 'http-equiv' para 'location' e 'refresh'
 *  Form - manipulação adequada de formulários com métodos GET e POST. Os valores dos campos são gerados de modo válido, incluindo [tipos de entrada HTML 5.0][].
 *  Comentários - Tags válidas encontradas em comentários também são analisadas, se isso for especificado na [tela de opções do Spider][tela de op_es do Spider]

#### Arquivo robots txt ####

Se definido na [Tela de opções do Spider][tela de op_es do Spider], também analisa o arquivo 'Robots' e tenta identificar novos recursos usando as regras especificadas. Deve ser mencionado que o spider não segue as regras especificadas no arquivo 'Robots'.

#### Formato OData Atom ####

Conteúdo OData usando o formato Atom é suportado atualmente. Todos os links incluídos (relativos ou absolutos) são processados.

#### Resposta em texto não - HTML ####

É feito parsing de texto em busca de padrão de URL

#### Resposta não-texto ####

Atualmente, o spider não processa este tipo de recurso.

## Outros aspectos ##

 *  Ao verificar se uma URL já foi visitada, o comportamento para tratamento dos parâmetros pode ser configurado na tela de opções do spider.
 *  Quando verificar se uma URL já foi visitada, alguns parâmetros comuns são ignorados: jsessionid, phpsessid, aspsessionid, utm\_\*
 *  The Spider's behaviour regarding cookies depends on how the spider is started and which options are enabled. For more details refer to the Spider Options screen.

O spider é configurado usando-se a [tela de opções do spider][tela de op_es do Spider].

## Leia também ##

<table> 
 <tbody>
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpUiOverview" rel="nofollow">Vis&atilde;o geral da interface do usu&aacute;rio</a></td> 
   <td>uma vis&atilde;o geral da interface do usu&aacute;rio</td> 
  </tr> 
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpStartConceptsConcepts" rel="nofollow">Recursos</a></td> 
   <td>fornecidos pelo ZAP</td> 
  </tr> 
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpUiDialogsOptionsSpider" rel="nofollow">Tela de op&ccedil;&otilde;es do Spider</a></td> 
   <td>para uma vis&atilde;o geral das op&ccedil;&otilde;es do Spider</td> 
  </tr> 
 </tbody>
</table>


[di_logo de spider]: HelpUiDialogsSpider
[tipos de entrada HTML 5.0]: http://www.w3schools.com/html5/html5_form_input_types.asp
[tela de op_es do Spider]: HelpUiDialogsOptionsSpider