# Release 2.3.0 #

Este release trouxe as seguintes mudanças:

## Alterações significativas: ##

### ZAP versão 'lite' ###

Para este release estamos fornecendo uma versão *'lite'* do ZAP, além da *‘full’* . Ela contém exatamente o mesmo código do núcleo, mas tem menos Complementos. Claro que depois você pode baixar do Marketplace todos os complementos 'ausentes', fazendo assim upgrade para o ZAP 'full'.
A versão *'lite'* é destinada a pessoas novas em segurança que precisam de menos funcionalidade inicial e que tenham, assim esperamos, mais facilidade para começar. Também será apropriada para pessoas à procura de um download mais rápido ou para aquelas que desejam personalizar com complementos que escolham.

### Suporte a eventos do lado do cliente (navegador) ###

Você agora pode ver, interceptar, manipular, reenviar e fazer fuzzing **de eventos no lado do cliente**. Isso inclui postMessages, de modo que você pode agora detectar vulnerabilidades XSS naseadas em DOM nos postMessages. Esta é a primeira fase de uma série de alterações planejadas para suportar os testes de aplicativos AJAX e HTML5 ainda mais eficazmente.

### Suporte de autenticação melhorado ###

O suporte do ZAP para autenticação foi completamente renovado, para lidar facilmente com tipos complexos de **cenários e métodos de autenticação**. Também foi adicionado suporte para os scripts definidos pelo usuário que permitem a você manipular esquemas de autenticação personalizada. Além disso, agora ZAP entende e permite que você configure **os usuários dos aplicativos da Web** Então várias ações do ZAP podem ser executadas do ponto de vista de usuários definidos. Para começar, confira os novos painéis *Autenticação* e *Usuários* nas propriedades de sessão de cada um dos contextos definidos.

### Suporte para aplicaçoes não-padronizadas ###

Esta versão inclui suporte para **aplicações de 'página única'** e **separadores de chave/valor não-padrão**. Agora você pode controlar essas configurações através do novo painel *Estrutura* nas propriedades da sessão.

### Novos vetores de entrada, incluindo scripts definidos pelo usuário ###

ZAP suporta novas opções para definir **vetores de entrada** ou seja, os elementos de uma request que ZAP usará para atacar. As novas opções estão disponíveis no painel *Vetores de Entrada da varredura ativa* em opções. Também foi adicionado suporte para a definição de scripts personalizados que definem novos vetores de entrada.

### Política de varredura - controle detalhado ###

A política de varredura agora tem um **controle detalhado**, permitindo a você ajustar as regras individuais de varredura. Você também pode definir, carregar e salvar políticas de varredura, para manter um conjunto de políticas que funcionam bem em circunstâncias diferentes.
Além disso, por padrão ZAP agora varrerá parâmetros de serviço conhecidos (por exemplo, ViewState) acelerando o processo geral de varredura. Isso é completamente configurável pelo usuário, permitindo-lhe especificar exatamente quais parâmetros o ZAP deve ignorar.

### Diálogo avançado de Varredura Ativa ###

Um novo diálogo de *'Varredura Ativa Avançada'* permite que você especifique exatamente como você quer que o scanner ativo funcione. Ele permite a você especificar **'vetores personalizados'** que explicitamente definem quais string você quer para atacar. Ele também suporta a opção para escanear como qualquer um dos usuários que você definiu para o aplicativo sob teste. Inicie uma *'Varredura Ativa Avançada'* via *menu de Ferramentas* ou via seção de *Ataque* no menu do botão direito.

### Opções estendidas de linha de comando ###

Agora você pode executar ZAP 'inline', ou seja, **sem iniciar a interface do usuário do ZAP ou um daemon**. Neste modo, você pode executar ataques simples ou executar scripts que podem acessar toda a funcionalidade do ZAP. Você agora também pode substituir qualquer uma das opções definidas no arquivo de configuração através de parâmetros inseridos pela linha de comando.

### Mais suporte à API ###

A API foi estendida para apoiar ainda mais as funcionalidades do ZAP.

### Arquivo de help internacionalizado ###

O arquivo de ajuda foi internacionalizado e está sendo traduzido para diversos idiomas através da plataforma https://crowdin.net/project/owasp-zap-help. Se você usa o ZAP em uma das muitas línguas que apoiamos e, então os arquivos de ajuda incluirão todas as traduções disponíveis para esse idioma, enquanto as frases em inglês aparecerão nos trechos que ainda não foram traduzidos.
Línguas com uma quantidade significativa de páginas de ajuda traduzidas incluem:

 *  Português do Brasil
 *  Francês
 *  Japonês
 *  Espanhol

### Atalhos de teclado ###

Todos os itens de menu agora podem ser invocados através de atalhos de teclado. Há atalhos são definidos para praticamente todos os casos, mas você pode configurar suas preferências no painel de opções do *Teclado* .

### Novas opções de interface do usuário ###

Há uma nova opção para alterar a exibição, para que a aba selecionada ocupe a **tela toda**. Isso é útil usando o ZAP em telas pequenas. Há também uma opção para **alternar a visibilidade dos nomes das abas** em ligado e desligado para economizar mais espaço.

A maioria das listas na interface do usuário também foram convertida em tabelas, que permitem a você alterar as larguras de coluna e definir exatamente quais colunas são exibidas e como as tabelas são classificadas.

### Mais funcionalidades para os Complementos ###

Mais um pouco da funcionalidade do núcleo do ZAM foi movida para os complementos, o que nos permite entregar atualizações dinamicamente via ZAP Marketplace, em vez de exigir novos releases completos.
Isso inclui os pacotes de idioma, para que traduções feitas para a interface de usuário via https://crowdin.net/project/owasp-zap ZAP possam ser baixadas no ZAP ou mesmo automaticamente instaladas.

### Regras de varredura ativa e passiva novas e melhoradas ###

Muito das regras qualificadas nos releases de varredura ativa e passiva foi melhorado. Existem nova regras qualificadas alfa e beta e muitas foram promovidas de alfa para beta e de beta para "qualidade de release".

### Outras variadas alterações e acréscimos ###

 *  Uma nova opção de parar as regras de verificação individualmente sem parar a varredura toda
 *  Um novo botão na barra de ferramentas que permite a você rapidamente e facilmente gravar scripts do Zest.
 *  A new group for sharing ZAP scripts (https://groups.google.com/group/zaproxy-scripts) has been created.
 *  Capacidade de fazer spider de aplicações com base em metadados de controle de fonte (SVN e Git) expostos através de um servidor web
 *  Capacidade de forçar interrupções de dentro de scripts de Proxy

## Lista completa de alterações: ##

 *  Problema 122: registros de timeout no log do ProxyThread traz mensagem incorreta (URL)
 *  Problema 207: Aperfeiçoamento: teclas de atalho
 *  Problema 362: Permitir listas de alertas serem filtradas por seleção no painel de Sites
 *  Problema 399: manipulação de diretório com o zap.sh
 *  Problema 412: Ativar opção de renegociação não-segura SSL/TLS não é salva
 *  Problema 416: Usabilidade - normalizar como várias opções relacionadas são gerenciadas em todo o ZAP e melhorar a usabilidade de algumas opções
 *  Problema 485: Fazer pacotes de idiomas em Complementos
 *  Problema 503: Usabilidade - mudar as abas de rodapé para exibir os dados com tabelas em vez de listas
 *  Problema 572: Altere a propriedade generate\_root\_ca para uma função na API do Python
 *  Problema 575: Retornar a lista de alertas na API do Python em vez de um dicionário com uma entrada
 *  Problema 585: Proxy - erros "502 Bad Gateway" respondendo como "504 Gateway Timeout"
 *  Problema 589: Levar a extensão Revelar para o projeto de extensões do ZAP
 *  Problema 590: Navegação forçada usa esquema errado quando "ataca" um site acessado através de uma conexão segura (HTTPS) em uma porta não-padrão
 *  Problema 591: Sites/hosts disponíveis (nos painéis de rodapé) desaparecem quando o modo é alterado para "Safe"
 *  Problema 595: o Spider não inicia (painel de rodapé) sobre um site acessado através de uma conexão segura (HTTPS) em uma porta não-padrão
 *  Problema 606: Desabilitar o botão de "Iniciar" varredura quando é acionada a opção "- Selecione Site"
 *  Problema 607: sites solicitados manualmente aparecem como escaneados em painéis de rodapé quando selecionados na aba "Sites"
 *  Problema 609: Proporcionar uma interface comum para consultar o estado e acessar os dados (HttpMessage e HistoryReference) exibidos nas guias
 *  Problema 613: Levar a extensão "Salvar HttpMessage na Íntegra" para o projeto de extensões do ZAP
 *  Problema 619: Levar a extensão Navegação Forçada para o projeto de extensões do ZAP
 *  Problema 620: Levar a extensão Navegação Forçada para o projeto de extensões do ZAP
 *  Problema 783: shut down deverá ser um método no zap.core api python
 *  Problema 788: Atualizar Java para o release do Mac
 *  Problema 793: carga dinâmica em API de métodos de Autenticação / SessionManagement não confiável
 *  Problema 799: Adicionar HttpAuthentication como um método de autenticação
 *  Problema 803: Patch para /trunk/src/help/zaphelp/zaphelp/credits.html
 *  Problema 804: Adicionar suporte para vários tipos de autenticação para um contexto
 *  Problema 805: Adicionar suporte para vários tipos de gerenciamento de sessão para um contexto
 *  Problema 806: Adicionar suporte para usuários de webapp
 *  Problema 807: Erro ao carregar o ZAP quando a guia de início rápido está fechada
 *  Problema 816: Adicionar copiar/colar ao botão direito do mouse e opções de Localizar na caixa de diálogo Encode/Decode/Hash
 *  Problema 817: API Python não lida com "outras" operações corretamente
 *  Problema 822: Java API: ApiResponseSet.getAttributes() não está funcionando
 *  Problema 825: Versão antiga do Rhino incluída no diretório lib
 *  Problema 827: tokens default de sessão não ficaram com minúsculas quando adicionadas através do diálogo de opções
 *  Problema 828: NullPointerException ao acessar visualização de "sessionTokens" da HttpSessions na API vista, quando um site não existe ou não tem tokens
 *  Problema 829: JSONException ao chamar um visualização da API sem o(s) parâmetro(S) exigido (s)
 *  Problema 830: Java Client API não codifica parâmetros de query ao enviar solicitações para a API do ZAP
 *  Problema 832: Aba de sessões Http devem estar limpas quando uma nova sessão é criada
 *  Problema 837: Atualizar, sempre, a request HTTP enviada/encaminhada pelo proxy do ZAP
 *  Problema 838: API de busca - adicionar visualizações de pesquisa que retornam mensagens HTTP
 *  Problema 839: Search API - API de busca - adicionar visualizações de pesquisa que retornam mensagens no formato de Archive HTTP
 *  Problema 840: API Central - permitir recebimento de mensagens em formato de arquivo/archive HTTP
 *  Problema 841: NullPointerException depois de enviar um request de HTTP manual com ExtensionHistory desabilitado
 *  Problema 842: NullPointerException durante varredura ativo com ExtensionAntiCSRF desligado
 *  Problema 843: NullPointerException após enviar/proxyar um request HTTP com ExtensionAntiCSRF desabilitado
 *  Problema 844: NullPointerException ao invocar o diálogo "Política de Varredura" com ExtensionPassiveScan desabilitado
 *  Problema 845: AbstractPanel adicionado duas vezes ao TabbedPanel2 do ExtensionLoader \#addTabPanel
 *  Problema 842: NullPointerException durante varredura ativa com ExtensionAntiCSRF desligado
 *  Problema 849: NullPointerException ao autenticar com ExtensionHistory desligado
 *  Problema 852: API de busca - visualizações de URLs retorna a mesma URL várias vezes
 *  Problema 853: Core API - permitir obtnção do número de alertas
 *  Problema 854: Core API - permitir obtenção do número de mensagens
 *  Problema 855: Core API - permitir obtenção de mensagem pelo ID
 *  Problema 856: Core API - permitir obtenção de alertas pelo ID
 *  Problema 857: Core API - exibição de "alertas" pode retornar alertas inesperados quando se usa paginação
 *  Problema 858: Core API - exibição de "mensagens" pode retornar mensagens inesperadas quando se usa paginação
 *  Problema 859: PScan API - permitir ativar/desativar a varredura passiva
 *  Problema 860: PScan API - permitir listagem/obtenção das varreduras passivas
 *  Problema 861: PScan API - permitir habilitar/desabilitar todas as varreduras passivas
 *  Problema 862: PScan API - permitir habilitar/desabilitar determinada varredura passiva
 *  Problema 863: PScan API - permitir listagem/obtenção das varreduras ativas
 *  Problema 864: PScan API - permitir habilitar/desabilitar todas as varreduras ativas
 *  Problema 865: PScan API - permitir habilitar/desabilitar determinada varredura ativa
 *  Problema 866: Alerta mantém HttpMessage mais tempo do que o necessário quando HistoryReference está disponível ou ligado
 *  Problema 867: HttpMessage \#getFormParams deve retornar um TreeSet vazio se o corpo da request não for "x-www-form-urlencoded"
 *  Problema 868: Core API - exibição de "mensagens" não deveria retornar mensagens internas/temporárias
 *  Problema 869: Diferenciar solicitações de proxy (ZAP) de solicitações de usuários
 *  Problema 870: Mudar botões de expansão do MainToolbarPanel para uso de ButtonGroup e Ação
 *  Problema 871: Título não atualizado quando o nome de sessão é alterado através do botão de barra de ferramenta principal "Propriedades de Sessão"
 *  Problema 872: Core API - permitir envio de request manual
 *  Problema 873: Core API - permitir envio de request manual em formato HAR
 *  Problema 874: Mudar BreakPanelToolbarFactory para usar Ações
 *  Problema 875: Remover diretório i18n
 *  Problema 876: Desativar FuzzerPanel \#PANEL\_NAME
 *  Problema 877: ExtensionPopupMenuItem \#isEnableForComponent é chamado duas vezes em alguns menus pop-up cada vez que é mostrado pelo MainPopupMenu
 *  Problema 878: ExtensionPopupMenuItem\#getMenuIndex() não tem efeito no MainPopupMenu
 *  Problema 879: Pop-up menu "Aranha contexto...." é habilitado mesmo com ExtensionSpider desabilitado
 *  Problema 880: Guardar o último diretório selecionado ao adicionar arquivos personalizados de fuzzing
 *  Problema 881: parar imediatamente (Fail!) se não for encontrado o arquivo zapdb.script
 *  Problema 882: Remover o item de menu pop up "Cópia" mostrado na aba "Navegação Forçada"
 *  Problema 884: Plug-n-Hack fase 2
 *  Problema 885: Resposta da API Actions não é mostrada quando usado o formato HTML
 *  Problema 886: Menu pop-up principal chamado duas vezes em alguns componentes
 *  Problema 887: Botão de pausa dos Scanners com estado inconsistente selecionado/habilitado
 *  Problema 888: Search API - visualização de URLs pode retornar URLs inesperados quando a paginação é usada
 *  Problema 829: JSONException ao chamar um visualização da API sem o(s) parâmetro(S) exigido (s)
 *  Problema 890: Permitir limpeza da aba "Saída"
 *  Problema 891: "gerar javadocs" construído no alvo deve ter a propriedade de tipo mime SVN em todos os arquivos gerados
 *  Problema 892: Tamanho do corpo do cache de resposta no HistoryReference pode estar correto
 *  Problema 896: PnH: sinalizar qualquer ataque de fuzz que atinja o oracle DOM XSS
 *  Problema 897: Adicionar um JToggleButton que permita definir um texto de dica de ferramenta com base no estado do botão
 *  Problema 898: Substituir com o ZapToggleButton todos os botões de alternância que definem um texto de dica de ferramenta com base no estado de um botão
 *  Problema 899: Remover atualização "manual" do ícone dos botões ativar/desativar com base no estado do botão
 *  Problema 900: IllegalArgumentException ao chamar o principal menu pop-up com menus ou menus super com índice elevado de menu
 *  Problema 901: Separador "Sucesso" do menu Pop-up não aparece ao se usar o submenu em MainPopupMenu
 *  Problema 902: Mudar todos os métodos de substituição de ExtensionAdaptor\#hook(ExtensionHook) para chamar a implementação base
 *  Problema 903: Alterar as opções de thread sliders para usarem o mesmo componente
 *  Problema 904: Adicionar um grupo de botões que permite desmarcar o botão selecionado
 *  Problema 905: link incorreto nas páginas de ajuda da "Aba de Interrupção"
 *  Problema 910: Usuário forçado não pode ser alterado
 *  Problema 911: AScan API - alterar a exibição de "scanners" para incluir o estado do scanner ativo
 *  Problema 912: PScan API - alterar a visualização de "varreduras" para incluir o estado do scanner ativo
 *  Problema 913: AScan API - permitir listar/pegar as políticas de varredura ativa
 *  Problema 914: AScan API - permitir habilitação das políticas de varredura ativa
 *  Problema 915: Filtrar dinamicamente o histórico com base em seleção na janela de sites
 *  Problema 919: Permitir que vulnerabilities.xml possam ser localizadas IdealFirstBug
 *  Problema 920: Adicionar inclusão/exclusão de padrões de url para filtro de histórico
 *  Problema 921: PnH2: abrir como url monitorada
 *  Problema 923: Permitir limiares e força de regras individuais serem definidas através da interface do usuário / GUI
 *  Problema 925: questões com relatórios HTML
 *  Problema 929: AScan API - permitir definição da força do ataque e do limiar das políticas de varreduras ativas
 *  Problema 930: AScan API - permitir listar/obter as varreduras pelo ID de políticas
 *  Problema 931: Permitir que extensões peguem argumentos de linha de comando no modo GUI/gráfico
 *  Problema 932: Permitir que os scripts sejam especificadas na linha de comando
 *  Problema 933: Automaticamente determinar o diretório de instalação
 *  Probema 934: Manipular arquivos na linha de comando via extensão
 *  Problema 935: Melhorar a identificação da versão do Java
 *  Problema 939: ZAP deve aceitar conexões SSL em portas não-padrão automaticamente
 *  Problema 947: Spider falha em URLs com caracteres ilegais
 *  Problema 950: Lidar com os Complementos que contêm arquivos copiados diretamente para o diretório de plugins
 *  Problema 951: As versões dos TLS 1.1 e 1.2 não estão habilitadas como padrão
 *  Problema 954: Alterações em certos campos na GUI não são salvas depois de clicar em OK/continuar
 *  Problema 955: foco do teclado perdido quando encontra body/corpo "grande"
 *  Problema 956: Copiar URLs não copia várias de uma vez
 *  Problema 957: Faltando referência para alerta "Cabeçalho X-Content-Type-Options ausente"
 *  Problema 963: Complemento adicionado à lista de bloqueios se não pode ser apagado na atualização
 *  Problema 965: Suporte para separadores de parâmetros de apps 'página única' e 'não-padrão'
 *  Problema 966: Opção de Quickstart em linha de comando
 *  Problema 967: InvalidParameterException ao atualizar o complemento "Console de Script"
 *  Problema 968: Permitir escolha dos protocolos SSL/TLS habilitados
 *  Problema 969: Proxy - não inclui o corpo de resposta ao responder a solicitações de header mal sucedidas
 *  Problema 970: Corpo de solicitações de exclusão/delete deve ser passado adiante
 *  Problema 974: elementos do caminho de URL da varredura
 *  Problema 975: resultados com problemas no fuzz de Busca Inversa
 *  Problema 976: Contexto de ataque do spider provoca varredura fora do contexto
 *  Problema 979: Sites e árvores de alertas podem ficar corrompidos
 *  Problema 981: Internacionalizar arquivo de ajuda
 *  Problema 982: Chave da API
 *  Problema 986: Nova implementação e plugin do diálogo ScanProgress ignoram funcionalidades
 *  Problema 987: Permitir que valores arbitrários do arquivo config sejam definidos via linha de comando
 *  Problema 988: ZAP cai antes de começar
 *  Problema 989: Adicionar uma opção de clique direito "Adicionar usuário" durante sessão HTTP
 *  Problema 991: XSS persistente - pedido de revisão de regra de Complemento/Varredura
 *  Problema 996: Garantir que todas as caixas de diálogo se fechem quando for pressionada a tecla escape
 *  Problema 997: Session.open reclama de uso indevido de addPath
 *  Problema 998: busca de Regexp sem sentido derruba o ZAP
 *  Problema 999: Histórico carregada na ordem errada
 *  Problema 1002: Adicionar suporte para autenticação via Scripts
 *  Problema 1003: Vulnerabilidade XXE no teste de Plugin
 *  Problema 1004: revelação de código-fonte usando meta-dados Git
 *  Problema 1005: revelação de código-fonte usando meta-dados de Subversion
 *  Problema 1006: varredura de aplicações web usando usando meta-dados Git
 *  Problema 1007: navegação (com spider) em aplicativos web usando meta-dados Subversion (SVN)
 *  Problema 1010: Permitir classificação de resultados do fuzz
 *  Problema 1012: Codificar / decodificar diálogo - suporte HTML e codificação JavaScript de IdealFirstBug
 *  Problema 1016: codificação HTML com problema de exibição em credits.html
 *  Problema 1017: Proxy definido como 0.0.0.0 causa geração incorreto do arquivo PAC
 *  Problema 1018: Dar a implementações de AbstractAppParamPlugin acesso para mudar o tipo de parâmetro
 *  Problema 1019: inicialização do ZAP com JAVA\_HOME ruim mostra mensagem de erro confusa
 *  Problema 1020: Duplicar visualização "Body:Table" nas guias de solicitação/interrupção
 *  Problema 1021: OutOutOfMemoryError ao executar varredura ativa
 *  Problema 1022: Proxy - permitir substituir uma mensagem
 *  Problema 1023, Script Console: botões Run/Stop com estado inconsistente
 *  Problema 1024: visualização de Resposta grande aparece mesmo se não houver um corpo de resposta
 *  Problema 1025: NullPointerException ao pressionar tecla com áreas de texto selecionadas em "Script Console"
 *  Problema 1030: Carregar e salvarpolíticas de varredura
 *  Problema 1031: Adicionando recursos de exclusão de parâmetro ao Scanner ativo
 *  Problema 1032: Adicionar suporte de API para autenticação baseada em Script
 *  Problema 1033: org.zaproxy.clientapi.core.Alert não substitui o método equals()
 *  Problema 1037: Parâmetros de JSON RPC não estão definidos corretamente
 *  Problema 1039: Melhorar precisão de plugin de redirecionamento externo
 *  Problema 1041: Plugins de Varredura Ativa não rodam se o site for local em 127.0.0.1
 *  Problema 1042: problemas significativos ao abrir uma sessão anterior
 *  Problema 1043: Diálogo específico de Varredura Ativa
 *  Problema 1044: Modo de usuário forçado não é mantido nas sessão salvas/carregadas
 *  Problema 1046: O método de getHttpCookies() no HttpResponseHeader não define corretamente o domínio
 *  Problema 1047: Arquivos de Backup não detectados pelo Zap
 *  Problema 1049: Componente para padrão múltiplo de busca rápida
 *  Problema 1050: Vetores de entrada baseados em scripting
 *  Problema 1051: O Zap pode limitar serviços apara todas as interfaces de rede
 *  Problema 1052: API de Callback para plugins de varredura ativa
 *  Problema 1053: Similaridade de strings e componente de algoritmo LCS
 *  Probema 1055: Carregar extensões antes dos plugins
 *  Problema 1057: Adicionar um método Extension.postInstall() para ações pós-instalação
 *  Problema 1059: Adicionar suporte Jython para autenticação baseada em Script
 *  Problema 1060: Adicionar suporte JRuby para autenticação baseada em Script
 *  Problema 1061: Selecionar tipo de Script adequado, engine/motor e modelo ao criar novo script
 *  Problema 1063: Opção para decodificar conteúdo adicionado via gZip (usado na compressão de scripts)
 *  Problema 1065: Renomear ExtensionScripts para ExtensionScriptsConsole Maintainability
 *  Problema 1066: Adicionar suporte para rapidamente configurar autenticação com base em Script pelos scripts de interface do usuário
 *  Problema 1068: Zap não detecta código fonte nas respostas
 *  Problema 1069: Suporte.-: em nomes de variáveis do Zest
 *  Problema 1071: Usando Zest-Script "Replace in response-body" gera cabeçalho de Content-Length errado
 *  Problema 1072: SQLDataException: data exception: na truncagem à direita em strings de dados
 *  Problema 1074: Adicionar a opção para mostrar saída somente do script exibido
 *  Problema 1075: Mudar TableHistory para excluir registros em lotes (desempenho)
 *  Problema 1076: Mudar a varredura ativa para não excluir as mensagens temporárias - desempenho
 *  Problema 1077: Mudar o fuzzer (HTTP) para que não apague as mensagens temporárias - desempenho
 *  Problema 1078: Mudar ExtensionBreak para voltar ao tipo de mensagem base (implementação do gerenciador de ponto de interrupção)
 *  Problema 1079: Remover separadores mal posicionados do menu pop up principal
 *  Problema 1080: Páginas do Guia do Usuário HTML baseadas na codificação padrão da plataforma
 *  Problema 1081: ExtensionPopupMenu deve "informar" o child ExtensionPopupMenu (e ExtensionPopupMenuItem) quando o pop up é invocado
 *  Problema 1082: busca de URL pega texto em posição incorreta
 *  Pproblema 1083: Substituir o método ExtensionPopupMenuItem\#isSuperMenu()
 *  Problema 1084: NullPointerException ao selecionar um nó na aba "Sites"
 *  Problema 1085: Não adicionar ou remover itens de menu pop-up através do método View\#getPopupMenu()
 *  Problema 1086: Permitir adicionar/remover varreduras passivas dinamicamente
 *  Problema 1087: Mudar extensões para adicionar dinamicamente varreduras passivas
 *  Problema 1088: Substituir o método ExtensionPopupMenu \#prepareShow
 *  Problema 1089: Mudar ExtensionPopupMenu para atender aos métodos de extensão pop-up
 *  Probema 1090: Não adicionar pop-up menus se a extensão de destino não está habilitada
 *  Problema 1091: CoreAPI - não pega as identificações dos registros históricos temporários
 *  Problema 1092: SearchThread - não pega os IDs das mensagens descartadas
 *  Problema 1093: Adicionar uma visualização de corpo de request HTTP que avise se o corpo for grande
 *  Problema 1094: Mudar ExtensionManualRequestEditor para adicionar componentes de exibição apenas no modo GUI
 *  Problema 1095: Substituir menus secundários do principal pop-up com ExtensionPopupMenu quando apropriado
 *  Problema 1096: Chamadas do AddOnLoader notificam incorretamente o método depois de desinstalar arquivos de complementos
 *  Problema 1097: Mudar a extensão "Executar aplicativos" (chamar) para o projeto zap-extensões
 *  Problema 1098: Mudar as páginas de ajuda do AJAX spider para o complemento "Ajax spider" (e atualizá-las)
 *  Problema 1099: Permitir anotar os métodos da opção ignorados pela ZAP API
 *  Problema 1100: Anotar os métodos opcionais que não devem ser expostos na API do ZAP
 *  Problema 1101: Alterar varreduras passivas para exibirem seus IDs
 *  Problema 1102: Spider Ajax - substituir o proxy do spider ajax pelo proxy do núcleo
 *  Problema 1103: Script Console - Permitir limpar a saída, mesmo que "limpar na execução" esteja ativado
 *  Problema 1104: Substituir com ZapToggleButton (Complementos) todos os botões de alternância que tenham texto de dica com base no estado do botão
 *  Problema 1105: Remover atualização "manual" do ícone ativar/desativar nos botões
 *  Problema 1106: Mapeamento de HistoryList do ID de histórico para índices de lista não atualizado quando o histórico é deletado
 *  Problema 1110: API do Spider - não é possível definir como parâmetros são manipulados usando API
 *  Problema 1111: Verificação de atualizações na inicialização (automaticamente) fica desabilitado quando se acessa o diálogo "Opções"
 *  Problema 1112: Mudar ZAP (núcleo) para suportar a nova estrutura de diretório de complemento
 *  Problema 1113: Alterar estrutura de dir do complemento (ajuda e recursos)
 *  Problema 1118: Aba de alertas pode ficar fora de sincronismo
 *  Issue 1119 : Spider doesn't detect multiple forms on the same URL
 *  Issue 1120 : Uninstall add-on fails if rules use message bundle in uninstall
 *  Issue 1121 : Scan progress dialog can cause UI freezes
 *  Issue 1122 : Add-on additional info
 *  Issue 1125 : Can't re-import jython script as a proxy script
 *  Issue 1126 : Bugs in breakpoint filters
 *  Issue 1127 : Feature request: Allow scripts to generate breaks
 *  Issue 1131 : Support Zest Intercept actions in add-on
 *  Issue 1132 : HttpSender ignores the "Send single cookie request header" option
 *  Issue 1134 : Passive Scan Rule regexes not validated
 *  Issue 1135 : Marketplace tab cant be updated if cfu runs on start
 *  Issue 1137 : ZAP locks up when deleting nodes
 *  Issue 1138 : Passive Scan Rule changes not saved
 *  Issue 1145 : Cookie parsing error if a comma is used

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