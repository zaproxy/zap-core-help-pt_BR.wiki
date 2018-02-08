# Modos #

O ZAP tem um 'modo', que pode ser:

 *  Seguro - nenhuma operação potencialmente perigosa é permitidas
 *  Protegido - você só pode executar ações perigosas (potencialmente) em URLs dentro do [escopo][]
 *  Padrão - como nas versões anteriores, você pode fazer qualquer coisa
 *  ATAQUE - novos nós que estão no [escopo][] são [ativamente varridos][] tão logo são descobertos

É recomendável que você use o modo protegido para garantir que só ataque sites que você escolha.

O modo pode ser alterado através da [barra de ferramentas][] (ou a API do ZAP) e é persistente entre as sessões.

Exemplos de coisas que não serão possíveis nem no modo de segurança nem no modo protegido quando não se está agindo nas URLs do escopo:

 *  Spidering
 *  Varredura ativa
 *  Fuzzing/difusão
 *  Navegação forçada
 *  Interrupção (na interceptação)
 *  Reenviar solicitações/requests

Você pode definir as [Políticas de varredura][Pol_ticas de varredura] a serem usadas no modo de ataque pela [Tela de opções da Varredura Ativa][Tela de op_es da Varredura Ativa].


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
   <td> <a href="HelpStartConceptsConcepts" rel="nofollow">Recursos</a></td>
   <td>fornecidos pelo ZAP</td>
  </tr> 
 </tbody>
</table>


[escopo]: HelpStartConceptsScope
[ativamente varridos]: HelpStartConceptsAscan
[barra de ferramentas]: HelpUiTltoolbar
[Pol_ticas de varredura]: HelpStartConceptsScanpolicy
[Tela de op_es da Varredura Ativa]: HelpUiDialogsOptionsAscan