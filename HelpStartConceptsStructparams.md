# Parâmetros estruturais #

Parâmetros estruturais são um tipo de [Modificador estrutural][] que identifica parâmetros representando a estrutura do aplicativo em vez de dados do usuário.


Em aplicativos 'tradicionais' web, a estrutura do aplicativo normalmente é definida pelos caminhos de URL e os dados estão contidos nos parâmetros de URL e dados de POST.
URLs como:

 *  https://www.example.com/app/aaa?ddd=eee
 *  https://www.example.com/app/aaa?ddd=fff
 *  https://www.example.com/app/aaa?ddd=ggg

são representadas na [aba de Sites][] como um 'nó' da árvore:

 *  Sites
    
     *  https://www.example.com
        
         *  app
            
             *  GET:aaa(ddd)

A árvore de Sites é muito importante, pois ela reflete o entendimento do ZAP sobre a estrutura do aplicativo.
Se não for uma boa representação da estrutura, o ZAP não será capaz de atacar o aplicativo eficazmente.

Em aplicações de uma só página, um parâmetro é usado para indicar a página' lógica':

 *  https://www.example.com/app/aaa?page=p1&ddd=eee
 *  https://www.example.com/app/aaa?page=p2&ddd=fff
 *  https://www.example.com/app/aaa?page=p3&ddd=ggg

Estas 3 URLs representam páginas lógicas diferentes, mas por padrão o ZAP ainda as representará como apenas um nó:

 *  Sites
    
     *  https://www.example.com
        
         *  app
            
             *  GET:aaa(ddd,page)

Isto é um problema porque o ZAP agora não atacará toda a funcionalidade do aplicativo.

Em termos de ZAP, o parâmetro URL de 'página' é um 'parâmetro estrutural' - um parâmetro que define parte da estrutura do aplicativo.
Você pode definir parâmetros estruturais adicionando o aplicativo num [Contexto][] e, em seguida, configurando-os através da [Tela de estrutura do contexto de sessão][Tela de estrutura do contexto de sess_o].
Depois de ter feito isto, as páginas serão representadas corretamente como 3 nós:

 *  Sites
    
     *  https://www.example.com
        
         *  app
            
             *  aaa
                
                 *  GET:p1(ddd,page)
                 *  GET:p2(ddd,page)
                 *  GET:p3(ddd,page)

## Acessado via ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiDialogsSessionContext-struct" rel="nofollow">Tela de estrutura do contexto de sess&atilde;o</a></td>
  </tr> 
 </tbody>
</table>

## Veja também ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiOverview" rel="nofollow">Vis&atilde;o geral da IU</a></td>
   <td>para uma vis&atilde;o geral da interface do usu&aacute;rio</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpStartConceptsConcepts" rel="nofollow">Destaques</a></td>
   <td>fornecidos pelo ZAP</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpStartConceptsStructmods" rel="nofollow">Modificadores estruturais</a></td>
   <td>controles que mudam como ZAP representa a estrutura do aplicativo</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpStartConceptsDdc" rel="nofollow">Conte&uacute;do Orientado a dados</a></td>
   <td>que identifica caminhos de URL representando dados</td>
  </tr> 
 </tbody>
</table>


[Modificador estrutural]: HelpStartConceptsStructmods
[aba de Sites]: HelpUiTabsSites
[Contexto]: HelpStartConceptsContexts
[Tela de estrutura do contexto de sess_o]: HelpUiDialogsSessionContext-struct