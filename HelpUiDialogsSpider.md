# Diálogo do spider #

Esta caixa de diálogo lança o [spider][].


## Alcance ##

A primeira aba permite a você selecionar ou alterar o ponto de partida.
Se o ponto de partida for em um ou mais [Contextos][] então você conseguirá escolher um deles.
Se esse contexto tiver algum [Usuário][Usu_rio] definido, então você conseguirá escolher um deles.
Se você selecionar um dos usuários então a varredura ativa será executada com aquele usuário, e o ZAP o (re) autenticará como o usuário sempre que necessário.

Se você selecionar 'recurse' Então todos os nós debaixo do selecionado serão também usadas pelo spider.

Se você selecionar apenas 'Subárvore Spider' o spider vai acessar somente os recursos que estão naquele ponto de partida (URI). Ao avaliar se um recurso é encontrado dentro da subárvore especificada, o spider considera apenas o esquema, host, porta e componentes de caminho da URI.

Se você selecionar 'Mostrar opções avançadas' então as guias a seguir serão exibidas para proporcionar controle mais preciso sobre o processo de varredura ativa.

Clicar no botão 'Reset' retornará todas as opções a seus valores padrão.

## Avançado ##

Os parâmetros nesta guia correspondem aos mesmos parâmetros da [Tela de opções do spider][Tela de op_es do spider].

## Acessado via ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiTabsSpider" rel="nofollow">Aba Spider</a></td>
   <td>Bot&atilde;o 'Nova Varredura'</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiTabsSites" rel="nofollow">Aba de Sites</a></td>
   <td>Menu de clique direito 'Ataque / Spider... '</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiTabsHistory" rel="nofollow">Aba de hist&oacute;rico</a></td>
   <td>Menu de clique direito 'Ataque / Spider... '</td>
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


[spider]: HelpStartConceptsSpider
[Contextos]: HelpStartConceptsContexts
[Usu_rio]: HelpStartConceptsUsers
[Tela de op_es do spider]: HelpUiDialogsOptionsSpider