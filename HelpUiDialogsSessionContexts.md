# Telas de Contexto de Sessão #

Estas telas permitem que você gerencie [contextos][].

Há um conjunto de telas para cada contexto que você definir.

### Parte superior ###

Isso permite que você defina o nome do contexto e a sua descrição.

### Incluir no contexto ###

Isso permite que você gerencie as URLs que serão incluídas no contexto.
URLs que não correspondem a nenhum do regexs não serão incluídas no contexto.

### Excluir do contexto ###

Isso permite que você gerencie as URLs que serão excluídas do contexto.
Você só precisa especificar regexs para URLs que você não deseja incluir, mas que combinem com uma ou mais das regexes de 'incluir'.

### Estrutura ###

Consulte a [Tela de estrutura do contexto de sessão][Tela de estrutura do contexto de sess_o].

### Tecnologia ###

Isso permite que você especifique as tecnologias utilizadas no contexto, se conhecidas.
Por padrão, todas as tecnologias são incluídas.
Se você excluir tecnologias que você sabe que não são usadas, então isto pode acelerar a [varredura ativa][] já que as regras específicas para as tecnologias excluídas podem ser ignoradas.

### Autenticação ###

Consulte a [Tela de autenticação de contexto de sessão][Tela de autentica_o de contexto de sess_o].

### Gerenciamento de sessão ###

Isso permite a você gerenciar a maneira pela qual o gerenciamento de sessão está sendo feito para o contexto. Depois de selecionar o tipo de método de gerenciamento de sessão, as opções que precisam ser configuradas dependem desse método de gerenciamento de sessão.

#### Gerenciamento de sessão baseado em cookies ####

Nenhuma configuração é necessária para este método de gerenciamento de sessão. Leia [mais][]...

#### Gerenciamento de sessão de autenticação HTTP ####

Nenhuma configuração é necessária para este método de gerenciamento de sessão. Leia [mais][mais 1]...

### Usuários ###

Isso permite a você configurar um conjunto de usuários que podem ser utilizados para várias outras ações em todo o aplicativo.

A seção de credenciais dos usuários depende do método de autenticação configurado para o contexto.

## Regex de URL ##

Nos paineis *Incluir em \**, *Excluir de \** e nos *indicadores de login/logout* do *painel de Autenticação* você pode digitar expressões regulares para definir URLs excluídas. Além de poder dar escape em determinados metacaracteres com uma barra invertida, também pode usar **a sequência \\Q...\\E** de escape. Todos os caracteres entre o **\\Q** e o **\\E** são interpretados como caracteres literais. Por exemplo, o \\Q\*\\d+\*\\E coincidem com o texto literal \* \\d+\*. Esta sequência de escape é usada no ZAP quando você exclui URLs através de alguns menus de contexto.
**Nota:** Se sua URL contém um "\\E", então você tem que dar os seguintes passos ao usar a **a sequência \\Q...\\E** para escape:

 *  Abra a seqüência de escape
 *  Feche a seqüência de escape antes do "caractere" \\E
 *  Escape a barra invertida
 *  Abra depois do "\\E" outra seqüência de escape;
 *  Feche a seqüência de escape como normalmente faria.


Exemplo: subdomain.example.com/path?a=**\\E**&moredata=2 deve aparecer como *\\Qsubdomain.example.com/path?a=\\E***\\\\E***\\Q&moredata=2\\E*

## Acessado via ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiTlmenuFile" rel="nofollow">Menu de arquivo de n&iacute;vel superior</a></td>
   <td>Item de menu 'Propriedades...'</td>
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
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpStartConceptsAuthentication" rel="nofollow">Autentica&ccedil;&atilde;o</a></td>
   <td>para uma vis&atilde;o geral da autentica&ccedil;&atilde;o </td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpStartConceptsSessionManagement" rel="nofollow">Gerenciamento de sess&atilde;o</a></td>
   <td>para uma vis&atilde;o geral do gerenciamento de sess&atilde;o </td>
  </tr> 
 </tbody>
</table>


[contextos]: HelpStartConceptsContexts
[Tela de estrutura do contexto de sess_o]: HelpUiDialogsSessionContext-struct
[varredura ativa]: HelpStartConceptsAscan
[Tela de autentica_o de contexto de sess_o]: HelpUiDialogsSessionContext-auth
[mais]: HelpStartConceptsSessionManagement#cbsm
[mais 1]: HelpStartConceptsAuthentication#httpAuth