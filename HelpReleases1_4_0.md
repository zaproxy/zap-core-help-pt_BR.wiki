# Release 1.4.0 #

Este release trouxe as seguintes mudanças:

## Alterações significativas: ##

### Problema 133: Fazer realce de sintaxe no painel de resposta ###

Os painéis HTML agora oferecem realce alternável da sintaxe.

### Problema 153: integração fuzzdb ###

O difusor inclui arquivos de difusão fuzzdb (https://github.com/fuzzdb-project/fuzzdb)
Note que alguns arquivos de fuzzdb foram ignorados porque os scanners de vírus indicam que eles contêm vírus.
Você pode substituí-los (e atualizar o fuzzdb) baixando a versão mais recente do fuzzdb para a biblioteca 'fuzzers'.

### Problema 212: Análise de parâmetro ###

Uma nova aba Params mostra um resumo de todos os parâmetros que um site usou.

### Problema 228: varredura de XSS aperfeiçoada ###

O scanner ativo de Cross Site Scripting foi reescrito do zero para encontrar mais problemas potenciais de XSS e apontar menos falsos positivos.

### Problema 244: transferir as checagens passivas do Watcher ###

As seguintes verificações foram transferidas do Watcher (graças a Chris Weber por resolver isso):

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Check.Pasv.CrossDomain.ScriptReference.cs</td>
   <td>checar a inclus&atilde;o de arquivos javascript entre dom&iacute;nios.</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Check.Pasv.Header.CacheControl.cs</td>
   <td>verifica o cabe&ccedil;alho de cache-control HTTP nas p&aacute;ginas SSL.</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Check.Pasv.Header.ContentTypeMissing.cs</td>
   <td>verifica-se se o cabe&ccedil;alho HTTP Content-Type est&aacute; presente.</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Check.Pasv.Header.FrameOptions.cs</td>
   <td>verifica-se que o X-FRAME-OPTIONS n&atilde;o est&aacute; ausente ou setado de modo inseguro.</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Check.Pasv.Header.IeXssProtection.cs</td>
   <td>verifica se o X-XSS-Protection n&atilde;o foi ajustado para desativar a protec&ccedil;&atilde;o de XSS do IE.</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Check.Pasv.Header.MimeSniff.cs</td>
   <td>checa se o X-CONTENT-TYPE-OPTIONS foi definido.</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Check.Pasv.InformationDisclosure.DatabaseErrors.cs</td>
   <td>verifica se h&aacute; mensagens de erro de banco de dados.</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Check.Pasv.InformationDisclosure.DebugErrors.cs</td>
   <td>verifica se h&aacute; mensagens de erro de depura&ccedil;&atilde;o.</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Check.Pasv.InformationDisclosure.InUrl.cs</td>
   <td>verifica se h&aacute; vazamento de informa&ccedil;&otilde;es nos par&acirc;metros da URL.</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Check.Pasv.InformationDisclosure.ReferrerLeak.cs</td>
   <td>verifica se h&aacute; vazamento de informa&ccedil;&otilde;es no cabe&ccedil;alho HTTP Referer.</td>
  </tr> 
 </tbody>
</table>

### Problema 253: Extensões Plugáveis ###

Extensões inteira podem agora ser plugadas no ZAP dinamicamente, com acesso total a todos os recursos do ZAP.

## Pequenas mudanças: ##

### Problema 54: shutdown limpo ###

### Problema 90: adicionar interface gráfica para renegociação de TLS/SSL insegura ###

### Problema 102: Salvar a solicitação e resposta na íntegra, e salvar o corpo de resposta e de request ###

### Problema 126: Permitir que se escolha diretório de trabalho e arquivo de configuração pela linha de comando ###

### Problema 154: Incluir Param ID em relatórios ###

### Problema 164: Botão de configuração de barra de ferramentas ###

### Problema 168: Revelar campos ocultos nas páginas da web ###

### Problema 192: habilitar/desabilitar pontos de interrupção ###

### Problema 193: Detectar vulnerabilidades transversais de diretório ###

### Problema 194: Aperfeiçoamento: mostrar ID do request no painel de Busca ###

### Problema 200: Detectar vulnerabilidades CSRF ###

### Problema 230: Melhorar o zap.sh para lidar com links simbólicos ###

### Problema 236: Opção para alternar URLencoding ###

### Problema 242: Exportar nó e request/resposta através do botão direito ###

### Problema 248: Apagar alertas / retestar recurso de request ###

### Problema 251: Reestruturar código de alertas ###

### Problema 253: Permitir que extensões definam dependências ###

### Problema 270: mudança de Ícone ###

### Problema 277: Racionalizar menus de botão direito ###

### Problema 279: Extensões do núcleo ###

### Problema 282: Adicionar autor, descrição e URL para extensões ###

## Consertos de bugs: ##

### Problema 42: Redirecionamento arbitrário ###

### Problema 94: driver PKCS \#11 ###

### Problema 107: A última request/resposta interceptada permanece na janela de interrupções ###

### Problema 135: URLs quebradas no painel de Sites ###

### Problema 148: Novo painel HTTP derrubou o gerenciador de desfazer/refazer ###

### Problema 180: Exibição Tabular para solicitação GET ###

### Problema 187: problemas de codificação ###

### Problema 197: o Decodificador não consegue processar entrada base64 sem quebras de linha ###

### Problema 198: O relatório não é gerado quando existe um alerta de "Manipulação de parâmetro" com o caractere "NULL" ###

### Problema 210: Exceção ao usar a opção "Path Traversal" na varredura ativa ###

### Problema 223: Exceção na aba "Sites" ao escolher uma opção de pop-up, "Excluir (da visualização)" ou "Purgar (do DB)", quando nenhuma árvore foi selecionada ###

### problema 224: demora muito tempo para se recuperar quando é dado um número de porta do proxy fora do intervalo válido ###

### Problema 225: o ZAP fecha logo na inicialização, se um valor de opção contém caracteres estendidos como å, ä, ö ###

### Problema 226: caixa de edição para número porta do proxy não deve permitir milhões de caracteres ###

### Problema 227: Ferramentas, opções deve ir para a mesma guia como da última vez ###

### Problema 237: Bug: - problemas com painéis HTTP ###

### Problema 238: Exceção ao se usar um arquivo personalizado de fuzz ###

### Problema 241: valor Xmx para o zap.sh ter desempenho estável ###

### Problema 243: Quando o DynamicLoader carrega do jar local, não leva em conta o nome do pacote ###

### Problema 246: o cabeçalho Pragma precisa do o cabeçalho Cache-Control para requests HTTP/1.1 ###

### Problema 255: Exceção na API quando ha' caráter ilegal no contexto XML ###

### Problema 256: perde-se a porta ao se chamar HttpMessage.setGetParams ###

### Problema 260: Exceção ao excluir entradas da aba "Histórico" ("Purge (de DB)") ###

### Problema 261: match parcial de Idioma parcial não está funcionando ###

### Problema 262: Alertas de "Autenticação fraca" não aparecem com o spider ###

### Problema 263: Alertas de "Cookie sem flag de seguro" não aparecem com o spider ###

### Problema 264: Exceção nos diálogos "Manual de solicitação Editor" / "Reenviar" ###

### Problema 268: Alterar relatório XML ###

### Problema 269: Parâmetro de profundidade do Spider ###

### Problema 274: Consertar as opções apagar / remover ###

### Problema 280: Fazer escape de URLs na árvore de sites ###

### Problema 283: RFE: suavização de fonte não está habilitada por padrão em request/resposta ###

### Problema 284: cabeçalho dos painéis de request/resposta etc muito pequenos ###

### Problema 286: Seqüência de pesquisa não fica realçada em resultados de fuzz ###

### Problema 287: Scanner passivo não pega novos tokens anticsrf ###

### Problema 289: arquivos do fuzzdb provocam alertas de vírus ###

### Problema 291: Path Tranversal vem com 'param' vazio, mas no 'ataque' vem com o nome ###

## Leia também ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpIntro" rel="nofollow">Introdu&ccedil;&atilde;o</a></td>
   <td>Introdu&ccedil;&atilde;o ao ZAP</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpReleasesReleases" rel="nofollow">Releases</a></td>
   <td>o conjunto completo dos releases</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpCredits" rel="nofollow">Cr&eacute;ditos</a></td>
   <td>pessoas e grupos que tornaram este release poss&iacute;vel</td>
  </tr> 
 </tbody>
</table>