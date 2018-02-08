# Persistência de Sessão #

Esta caixa de diálogo é mostrada por padrão sempre que você inicia uma nova sessão, o que sempre acontece quando o ZAP começa a rodar.
Ele permite que você especifique como você gostaria que esta sessão continuasse; você também pode definir a opção padrão para que você não será solicitado novamente.

Persistir numa sessão significa que ela será armazenada em um banco de dados local que você poderá acessar em outro momento.
Você não precisa ficar 'salvando' uma sessão, porque tudo o que acontece no transcurso dela é registrado continuamente.
É muito mais prático fazer a persistência da sessão logo no início, mas você sempre pode fazer isso mais tarde, caso precise.
Se você fechar o ZAP sem fazer a persistência da sua sessão, não conseguirá acessá-la novamente.

### Sim, eu quero persistir nesta sessão com seu nome baseado no timestamp atual ###

Escolha esta opção se quiser que o ZAP armazene a sessão no diretório padrão, com o nome baseado no timestamp daquele momento.

### Sim, eu quero persistência desta sessão mas quero especificar seu nome e localização ###

Escolha esta opção se você quiser especificar exatamente onde ZAP deve armazenar a sessão.

### Não, eu não quero persistência desta sessão agora ###

Escolha esta opção se você não quiser que o ZAP armazene a sessão.
Você pode decidir armazená-la depois, usando o item de menu [Persistir sessão...][Persistir sess_o...] .

### Lembrar minha escolha e não me perguntar de novo. ###

Marque esta caixa para o ZAP lembrar da sua decisão e não solicitá-la novamente.
Você pode alterar sua decisão através da tela [Banco de dados de opções][Banco de dados de op_es] .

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


[Persistir sess_o...]: HelpUiTlmenuFile
[Banco de dados de op_es]: HelpUiDialogsOptionsDatabase