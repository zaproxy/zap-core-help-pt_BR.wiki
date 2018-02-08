# Varredura ativa #

Esta caixa de diálogo lança a [varredura ativa][].


### Alcance ###

A primeira aba permite a você selecionar ou alterar o ponto de partida.
Se você tiver mais que uma [política de varredura][pol_tica de varredura] então você conseguirá selecionar uma para usar.
Se o ponto de partida for em um ou mais [Contextos][] então você conseguirá escolher um deles.
Se esse contexto tiver algum [Usuário][Usu_rio] definido, então você conseguirá escolher um deles.
Se você selecionar um dos usuários então a varredura ativa será executada com aquele usuário, e o ZAP o (re) autenticará como o usuário sempre que necessário.

Se você selecionar 'recursar' então todos os nós abaixo do selecionado serão também escaneados.
Vetores de entrada personalizados são suportados apenas se esta opção não estiver selecionada.

Se você selecionar 'Mostrar opções avançadas' então as guias a seguir serão exibidas para proporcionar controle mais preciso sobre o processo de varredura ativa.

Clicar no botão 'Reset' retornará todas as opções a seus valores padrão.

### Vetores de entrada ###

A aba de vetores de entrada permite que você substitua os vetores de entrada padrão que estão definidos nas [Tela de Entrada de opções para Vetores de Varredura Ativa][Tela de Entrada de op_es para Vetores de Varredura Ativa].
Clicar no botão 'Reset' retornará todas as opções a seus valores padrão.

### Vetores personalizados ###

A aba Vetores Personalizados permite a você indicar locais específicos na solicitação para atacar.
Vetores personalizados só estão disponíveis se a opção 'recursar' na primeira guia não estiver selecionada.
Para adicionar vetores de entrada personalizados destaque (highlight/ilumine) os caracteres que você deseja atacar na request e clique no botão 'Adicionar'.
Você pode adicionar quantos vetores de entrada personalizados quiser.
Para remover vetores de entrada personalizados realce (highlight/iluminar) os caracteres selecionados e clique no botão 'Remover'.
Marcando a caixa 'Desabilitar vetores de entrada não personalizados' desabilita todos os vetores de entrada, exceto aqueles que você definir manualmente nesta guia.

### Tecnologia ###

A aba de Tecnologia permite que você especifique quais tipos de tecnologias irá procurar no alvo.
Desmarcando tecnologias que com certeza não estão presentes na aplicação-alvo pode acelerar a varredura, já que as regras destinadas àquela tecnologia podem ser ignoradas.

### Política ###

A aba Política permite substituir qualquer das configurações especificadas na [política de varredura selecionada][pol_tica de varredura].



## Acessado via ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiTabsAscan" rel="nofollow">Aba de varredura ativa</a></td>
   <td>Bot&atilde;o 'Nova Varredura'</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiTlmenuTools" rel="nofollow">Menu de ferramentas de n&iacute;vel superior</a></td>
   <td>Item de menu 'Varredura Ativa...'</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiTabsSites" rel="nofollow">Aba de Sites</a></td>
   <td>' Ataque / Varredura Ativa ... menu no bot&atilde;o direito do mouse</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiTabsHistory" rel="nofollow">Aba de hist&oacute;rico</a></td>
   <td>' Ataque / Varredura Ativa ... menu no bot&atilde;o direito do mouse</td>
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
   <td> <a href="HelpUiDialogsDialogs" rel="nofollow">Di&aacute;logos</a></td>
   <td>para detalhes das caixas de di&aacute;logo ou pop-ups </td>
  </tr> 
 </tbody>
</table>


[varredura ativa]: HelpStartConceptsAscan
[pol_tica de varredura]: HelpStartConceptsScanpolicy
[Contextos]: HelpStartConceptsContexts
[Usu_rio]: HelpStartConceptsUsers
[Tela de Entrada de op_es para Vetores de Varredura Ativa]: HelpUiDialogsOptionsAscaninput