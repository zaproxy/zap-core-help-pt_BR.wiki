# Conteúdo Orientado a dados #

Conteúdo Orientado a Dados é um tipo de [Modificador estrutural][] que identifica caminhos de URL representando dados.


Em aplicativos 'tradicionais' web, a estrutura do aplicativo normalmente é definida pelos caminhos de URL e os dados estão contidos nos parâmetros de URL e dados de POST.
URLs como:

 *  https://www.example.com/app/aaa?ddd=eee
 *  https://www.example.com/app/aaa?ddd=fff
 *  https://www.example.com/app/bbb?ddd=eee

são representadas na [aba de Sites][] como dois 'nós' na árvore:

 *  Sites
    
     *  https://www.example.com
        
         *  Aplicativo
            
             *  Get:AAA(DDD)
             *  GET:bbb(ddd)

A árvore de Sites é muito importante, pois ela reflete o entendimento do ZAP sobre a estrutura do aplicativo.
Se não for uma boa representação da estrutura, o ZAP não será capaz de atacar o aplicativo eficazmente.

Algumas aplicações incluem dados em suas URLs.
Por exemplo:

 *  https://www.example.com/app/company1/aaa?ddd=eee
 *  https://www.example.com/app/company2/aaa?ddd=fff
 *  https://www.example.com/app/company3/aaa?ddd=ggg

Essas três URLs representam a mesma página, mas com diferentes dados. Porém, por padrão ZAP o vai representá-los como três nós separados:

 *  Sites
    
     *  https://www.example.com
        
         *  Aplicativo
            
             *  Companhia1
                
                 *  GET:aaa(ddd)
             *  Companhia2
                
                 *  GET:aaa(ddd)
             *  Companhia3
                
                 *  GET:aaa(ddd)

Isto é um problema, porque o ZAP agora vai atacar todas as três páginas, quando só precisaria atacar uma delas.
Neste caso, atacar a mesma página três vezes não é um grande problema, mas se você tem centenas ou milhares de páginas assim aumentará significativamente o tempo que leva para fazer a varredura do aplicativo.

No ZAP, os termos "Companhia" nos nós são 'conteúdo orientado a dados' - elementos de URL que contêm dados ao invés de representar parte da estrutura da aplicação.
Você pode definir conteúdo orientado a dados adicionando o aplicativo a um [Contexto][] e, em seguida, configurando-os através da [aba de Sites][] em ' Marcar como contexto -> *Nome do contexto* Nó orientado a dados', item de menu de clique direito
Depois de ter feito isto, as páginas serão representadas corretamente como 1 nó:

 *  Sites
    
     *  https://www.example.com
        
         *  Aplicativo
            
             *  «companhia»
                
                 *  GET:aaa(ddd)

Os caracteres '«' e '»' são usados para indicar que este é um nó 'especial' e o nome do nó (no caso 'companhia') pode ser definido por você para indicar o que representa aquele nó.

## Acessado via ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiTabsSites" rel="nofollow">Aba de Sites</a></td>
   <td>' Marcar como contexto -&gt; <i>Nome de contexto</i> N&oacute; orientado a dados ' item de menu de clique direito</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiTabsHistory" rel="nofollow">Aba de hist&oacute;rico</a></td>
   <td>' Marcar como contexto -&gt; <i>Nome de contexto</i> N&oacute; orientado a dados ' item de menu de clique direito</td>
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
   <td><a href="HelpStartConceptsStructparams" rel="nofollow">Par&acirc;metros estruturais</a></td>
   <td>que identificam par&acirc;metros representando a estrutura da aplica&ccedil;&atilde;o em vez de dados do usu&aacute;rio</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiDialogsSessionContext-struct" rel="nofollow">Tela de estrutura de contexto de sess&atilde;o</a></td>
  </tr> 
 </tbody>
</table>


[Modificador estrutural]: HelpStartConceptsStructmods
[aba de Sites]: HelpUiTabsSites
[Contexto]: HelpStartConceptsContexts