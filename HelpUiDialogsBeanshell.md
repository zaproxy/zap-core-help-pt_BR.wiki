# Console do BeanShell #

### Introdução / o que é o BeanShell ###

O [BeanShell][] é um shell interativo de Java que pode ser usado para executar scripts BeanShell. Esses scripts são uma forma simplificada de Java que usam muitos elementos de sintaxe Java, mas em um formato mais simples de script. Todo o código Java é também válido como código BeanShell. A integração do BeanShell no OWASP ZAP permite que você escreva scripts usando as funções ZAP e data sets. Isto pode ser um recurso muito poderoso para a análise de aplicações web.

### Console BeanShell ###

O console é iniciado a partir do menu ferramentas e contém uma tela dividida, onde a metade superior é o console BeanShell interativo e a parte inferior metade é um simples editor de texto. Para scripts complexos, sugerimos o uso de um editor de Java. Scripts podem ser carregados, salvos e avaliados a partir do editor.

Quando o BeanShell é aberto, vários objetos do ZAP estão disponível para uso, ou seja:

 *  o *modelo* singleton, através do objeto denominado ***modelo***
 *  a *árvore* de sites atuais através do objeto ***sites***
 *  uma instância de *HttpSender* por meio do objeto ***sender***

Observe que o BeanShell é digitado à vontade. Portanto, não é necessário declarar as variáveis antes de usá-las – isto torna os scripts um pouco mais concisos do que o Java normal. Mas claro, se quiser definir um modelo você pode.

### Usando o mapa do Site ###

Vamos começar com algo útil e típico: percorrer todos os nós do site e verificar a existência de um arquivo. Com um script já criado para isso, escolha *carregar* e selecione o arquivo *example.tree.bsh*.

``````````
import org.apache.commons.httpclient.URI;
import org.parosproxy.paros.network.HttpMessage;
import org.parosproxy.paros.model.*;

Tree () {
	
	find (SiteNode node, String resource) {
		if (node == null) return;
		ref = node.getHistoryReference();
		if ((ref != null) && (!node.isLeaf())) {
			checkExists(ref, resource);    
		}
		for (i=0;i<node.getChildCount();i++) {   
			try {
				find (node.getChildAt(i), resource);
			} catch (Exception e) {
				e.printStackTrace();
			}
		}
	}
	
	checkExists(ref, resource) {
		u = ref.getHttpMessage().getRequestHeader().getURI().toString() + "/" + resource;
		msg = ref.getHttpMessage();
		msg.getRequestHeader().setURI(new URI(u));
		sender.sendAndReceive(msg, true);
		if (msg.getResponseHeader().getStatusCode() == 200) {
			print("Found: "+msg.getRequestHeader().getURI().toString());
		}
	}

	return this;
}
``````````

Antes de clicar em avaliar, primeiro navegue até um site através do ZAP para preencher a árvore:

Agora clique em avaliar para executar o script no editor. Se não houver nenhum erro, você pode começar usando o objeto definido no script emitindo os seguintes comandos:

``````````
t = Tree();
``````````

Isso cria um novo objeto de árvore e atribui uma referência para *t*.

``````````
t.find(sites.getRoot(), "index.html");
``````````

Chame o método *find* em t, o que coloca um *SiteNode* como o primeiro argumento e um recurso para encontrar o segundo. Neste caso, o método irá iterar através de todos os nós na árvore, porque começamos na raiz e irá encontrar arquivos index.html.

Em vez de iteração através de todos os nós, também poderíamos começar por um nó específico usando o método *findChild*.

Isso deve dar a você uma idéia do poder do BeanShell no ZAP. Mas para explorá-lo totalmente, você vai precisar para se familiarizar com a API interna e características do BeanShell. O BeanShell tem sido a configurado de modo a permitir o acesso completo a todos os objetos internos e métodos – até mesmo os privados.

### Simples request de HTTP ###

No próximo exemplo, criamos e enviamos uma solicitação de HTTP diretamente do console:

``````````
[ exemplo a ser construído ]
``````````

Para utilizar plenamente o poder do BeanShell, você deve se familiarizar com aspectos internos do ZAP. O objeto *remetente* é a mesma instância usada pelo [Editor de request Manual][] e, portanto, usará as configurações de proxy estabelecidas na configuração do ZAP.

``````````
[ exemplo a ser construído ]
``````````

### Dicas ###

Use o comando *unset(String)* para desproteger quaisquer variáveis, métodos ou objetos declarados. Isso é útil se você deseja substituir uma declaração de método no namespace atual. Observe que o comando usa um argumento String, não um objeto, então para remover o objeto *t* que usamos acima, deve-se escrever: *unset("t");* e não *unset(t);*

## Acessado via ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiTlmenuTools" rel="nofollow">Menu de ferramentas de n&iacute;vel superior</a></td>
   <td>Console 'BeanShell '</td>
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


[BeanShell]: http://www.beanshell.org/
[Editor de request Manual]: HelpUiDialogsMan_req