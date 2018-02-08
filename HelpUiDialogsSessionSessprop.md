# Caixa de diálogo Propriedades de sessão #

Aqui você define as propriedades da sessão por meio das seguintes telas:

### General ###

Defina o nome da sessão e a descrição.

### Exclude from Proxy ###

This allows you to manage the URLs which will be ignored by the local proxies.

### Exclude from Scanner ###

Gerencie as URLs que serão ignoradas na varredura.

### Exclude from Spider ###

This allows you to manage the URLs which will be ignored by the spiders (standard and AJAX).

### Contextos ###

Um conjunto de telas para o gerenciamento de [contextos][]

## Regex de URL ##

Nos diálogos *Excluir de \** você pode digitar expressões regulares para definir URLs excluídas. Você pode escapar um único metacaractere com uma barra invertida, e também pode usar a sequência de escape **\\Q...\\E.** Todos os caracteres entre o **\\Q** e o **\\E** são interpretados como caracteres literais. Por exemplo, o \\Q\*\\d+\*\\E coincide com o texto literal \* \\d+\*. Esta sequência de escape é usada no ZAP quando você exclui URLs através de alguns menus de contexto.
**Nota:** Se sua URL contém um "\\E", então você tem que dar os seguintes passos ao usar a **sequência \\Q...\\E** para escape:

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
   <td>para detalhes das caixas de di&aacute;logo ou pop-ups </td>
  </tr> 
 </tbody>
</table>


[contextos]: HelpStartConceptsContexts