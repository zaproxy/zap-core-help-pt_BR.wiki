# Aba do fuzzer (difusor) #

A aba do difusor guia mostra as solicitações e respostas realizadas quando você [faz difusão][faz difus_o] de uma string.
Selecione uma linha e veja todas as solicitações e respostas. Você também pode pesquisar strings nos resultados do fuzz usando a [Aba de Busca][].


## Resultados de difusor de HTTP ##

Os resultados têm de ser avaliados manualmente para saber se alguma vulnerabilidade foi encontrada.
Significado dos valores na coluna "Estado":

 *  "Sucesso" - a mensagem foi enviada/recebida com sucesso;
 *  "Erro" - ocorreu um erro ao criar, enviar ou receber a mensagem (por exemplo: mensagem HTTP malformada, oui timeout na espera da resposta);
 *  "Refletido" - a seqüência de caracteres de fuzz (difusão) injetada (valor da coluna "Fuzz") foi encontrada no corpo da resposta.

## Menu do botão direito ##

Clicar com o botão direito em um nó faz aparecer um menu que lhe permitirá:

### Excluir de ###

Este menu possui os seguintes submenus:

#### Proxy ####

Isto irá excluir do proxy os nós selecionados. Eles ainda passarão pelo ZAP, mas não serão exibidos em qualquer uma das guias.
Isto pode ser usado para ignorar URLs que você sabe que não são relevantes para o sistema que você está testando.
Os nós podem ser incluídos novamente através do diálogo [Propriedades da Sessão][Propriedades da Sess_o] em caixa de diálogo

#### Scanner ####

Isto irá impedir que os nós selecionados entrem na varredura ativa.
Os nós podem ser incluídos novamente através do diálogo [Propriedades da Sessão][Propriedades da Sess_o] .

#### Spider ####

Isto irá impedir que os nós selecionados sejam percorridos pelo spider.
Os nós podem ser incluídos novamente através do diálogo [Propriedades da Sessão][Propriedades da Sess_o] .

### Reenviar... ###

Isso irá abrir o [Diálogo de reenvio][Di_logo de reenvio] que lhe permite reenviar o request depois de fazer quaisquer alterações que você deseja.

### Novo Alerta... ###

Isso irá abrir o [diálogo Acrescentar Alerta][di_logo Acrescentar Alerta] que permite a você registrar manualmente um novo [alerta][] para este request.

### Ver no Navegador ###

Isto irá abrir a URL do nó selecionado em seu navegador padrão.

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
   <td> <a href="HelpUiDialogsOptionsFuzz" rel="nofollow">Tela de op&ccedil;&otilde;es de Fuzz</a></td>
   <td>para obter detalhes da configura&ccedil;&atilde;o do fuzz</td>
  </tr> 
 </tbody>
</table>


[faz difus_o]: HelpStartConceptsFuzz
[Aba de Busca]: HelpUiTabsSearch
[Propriedades da Sess_o]: HelpUiDialogsSessionSessprop
[Di_logo de reenvio]: HelpUiDialogsResend
[di_logo Acrescentar Alerta]: HelpUiDialogsAddalert
[alerta]: HelpStartConceptsAlerts