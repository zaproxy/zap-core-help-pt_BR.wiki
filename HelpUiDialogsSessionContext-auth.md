# Tela de autenticação de contexto de sessão #

Esta é uma das [Telas de Contexto de Sessão][Telas de Contexto de Sess_o] que permite a você gerenciar o modo pelo qual [a Autenticação][a Autentica_o] está sendo feita para o contexto. Note-se que mudar o método de autenticação depois que os usuários foram definidos fará com que eles sejam deletados, porque o tipo de credencial do usuário precisa coincidir com o esquema de autenticação. Depois de selecionar o tipo de método de autenticação, as opções que precisam ser configuradas dependem do método de autenticação.

#### Autenticação manual ####

Nenhuma configuração é necessária para este método de autenticação. Leia [mais][]...

#### Autenticação baseada em formulário ####

Para configurar este método de autenticação, você precisa fornecer a **url de login**, para a qual a requisição de login é enviada, o **corpo da solicitação/requisição** (Dados do POST), se necessário e identificar os **parâmetros** usados no fornecimento do 'username' e 'senha'. Não se for fornecido nenhum corpo de solicitação (request), a solicitação de logon é executada como um HTTP GET, caso contrário será usado um HTTP POST. As credenciais na verdade são configuradas na [aba de ][aba de] usuários. Leia [mais][mais 1]...

#### Autenticação HTTP/NTLM ####

Para configurar este método de autenticação, você precisa fornecer o **hostname** e a **porta** do servidor onde a autenticação é feita e o **alcance** que essas credenciais têm. Elas são configuradas na [aba de][] usuários. Leia [mais][mais 2]...

#### Autenticação baseada em script ####

Para usar esse método de autenticação, você **primeiro** precisa escrever (e salvar) um **Script de autenticação** usando a **Aba de** scripts (consulte os exemplos fornecidos e templates para este tipo de script na aba Scripts). Em seguida, você precisa fornecer o nome do script na lista drop down. Depois de selecionar o script, você precisa pressionar o **botão** Carregar, para carregar todos os requisitos do script. Quaisquer parâmetros que você especificou, tais como *Obrigatório* ou *opcional* no script serão mostrados na interface a ser definida. Os valores desses parâmetros estarão disponíveis para serem usados no script, durante a autenticação, como visto nos exemplos fornecidos de Scripts de autenticação. Depois de fazer quaisquer alterações nos parâmetros exigidos pelo script de autenticação você terá de recarregá-lo. Caso contrário, os parâmetros mostrados na interface podem não ser aqueles usados na autenticação, e assim erros poderão ocorrer. As *credenciais* utilizadas para cada usuário durante o processo de autenticação também podem ser especificadas no Script de autenticação e ser configuradas na [aba de][] usuários. Leia [mais][mais 3]...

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
   <td><a href="HelpUiDialogsDialogs" rel="nofollow">Di&aacute;logos</a></td>
   <td>para detalhes das caixas de di&aacute;logo ou pop-ups </td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiDialogsSessionContexts" rel="nofollow">Telas de Contexto de Sess&atilde;o</a></td>
   <td>para obter detalhes das outras telas do contexto</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpStartConceptsAuthentication" rel="nofollow">Autentica&ccedil;&atilde;o</a></td>
   <td>para uma vis&atilde;o geral da autentica&ccedil;&atilde;o </td>
  </tr> 
 </tbody>
</table>


[Telas de Contexto de Sess_o]: HelpUiDialogsSessionContexts
[a Autentica_o]: HelpStartConceptsAuthentication
[mais]: HelpStartConceptsAuthentication#httpAuth
[aba de]: HelpUiDialogsSessionContexts#users
[mais 1]: HelpStartConceptsAuthentication#scriptBased
[mais 2]: HelpStartConceptsAuthentication#manual
[mais 3]: HelpStartConceptsAuthentication#formBased