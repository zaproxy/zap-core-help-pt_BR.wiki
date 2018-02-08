# Opção de Certificados SSL Dinâmicos #

O OWASP ZAP permite a você desencriptar com transparência conexões SSL. Para fazer isso, o ZAP precisa encriptar cada requisição antes de enviá-la ao servidor e desencriptar cada resposta que retornar. Mas isso já é feito pelo browser. Aí está porque o único jeito de desencriptar ou interceptar a transmissão é fazer uma abordagem 'man in the middle'. . . .

## Visão geral ##

![man in the middle][]

Em poucas palavras, todos os dados enviados ou recebidos do servidor são encriptados/decriptados dentro do ZAP com o certificado original do servidor. Desse modo o ZAP captura o texto. Para estalelecer uma sessão protegida em SSL (do seu browser) o ZAP usa seu próprio certificado. Esse é o que você cria. Todo certificado criado pelo ZAP será assinado para o mesmo nome de servidor. No exemplo acima, o ZAP criará um certificado para o nome de servidor "www.example.com". Desse modo, seu browser fará encriptação SSL normal.

## Certificado CA raiz do ZAP ##

Imagine you're visiting multiple SSL protected sites. Toda vez que o seu browser se conecta a um deles, um novo certificado SSL é criado. Mas esses certificados não são reconhecidos por ninguém (porque foram criados pelo ZAP). Ou seja, nem o seu browser vai aceitar esses certificados. Você pode estar familiarizado com essas situações, mas mesmas que acontecem quando o seu browser reclama de um erro de certificado, mas você manualmente cria uma regra de exceção para aquele servidor.

Todo certificado criado pelo ZAP está na cadeia de confiança direta do certificado "Autoridade Certificadora Raiz ZAP". (Para mais detalhes sobre cadeias de confiança use seu engine de busca favorito ;-) ) Isso significa que você (ou seu browser) só precisam confiar na Autoridade Certificadora Raiz ZAP uma vez, e daí em diante quaisquer certificados são automaticamente considerados confiáveis. Em outras palavras, basta você acrescentar o certificado ZAP Root CA na sua lista de Autoridades Certificadoras Raiz confiáveis que o seu browser não reconhecerá o 'man in the middle'.

### Gerar ###

Se você está rodando o ZAP pela primeira vez, deve primeiro gerar um certificado de Autoridade Certificadora Raiz. Depois disso, tem de instalá-lo no seu browser ou no seu cliente HTTP. Veja a seção [instalação][instala_o] para mais detalhes.

Todo certificado de Autoridade Certificadora Raiz é válido por um ano. Depois desse período você tem de gerar um novo.
Todo certificado de Autoridade Certificadora Raiz tem criptografia forte de 2048 bits (RSA com SHA1).
Todo certificado de Autoridade Certificadora Raiz começa com o número de série '1'. Todo certificado de Autoridade Certificadora Raiz consiste dos seguintes identificadores:

`CN = OWASP Zed Attack Proxy Root CA L = 87b77fe834b0a301 O = OWASP Root CA OU = OWASP ZAP Root CA C = XX`

Como você pode ver, há um identificador de Localização (L) que é um número hexadecimal. Esse número é formado por hashes de 32 bits: o nome do usuário e o nome do diretório. Desse modo você pode identificar seu próprio certificado quando estiver usando muitas instalações. Mas não há modo de alguém descobrir o seu nome a partir do hash.

### Importar ###

É para quando você estiver usando várias instalações do ZAP e quiser utilizar o mesmo certificado de Autoridade Certificadora Raiz, então poderá importá-lo. Simplesmente use uma instalação do OWASP ZAP para gerar um certificado Root CA (de Autoridade Certificadora Raiz).
Copie o arquivo 'OWASP ZAP/config.xml' do seu diretório de usuário para o local do PC onde você pretende utilizar o mesmo certificado e então clique em "importar" para fazer a importação.

Você também pode importar certificados arquivados em arquivos pem desde que contenham tanto o certificado quanto a chave privada não criptografada no seguinte formato:
`-----BEGIN CERTIFICATE----- MIIC9TCCAl6gAwIBAgIJANL8E4epRNznMA0GCSqGSIb3DQEBBQUAMFsxGDAWBgNV BAoTD1N1cGVyZmlzaCwgSW5jLjELMAkGA1UEBxMCU0YxCzAJBgNVBAgTAkNBMQsw CQYDVQQGEwJVUzEYMBYGA1UEAxMPU3VwZXJmaXNoLCBJbmMuMB4XDTE0MDUxMjE2 MjUyNloXDTM0MDUwNzE2MjUyNlowWzEYMBYGA1UEChMPU3VwZXJmaXNoLCBJbmMu MQswCQYDVQQHEwJTRjELMAkGA1UECBMCQ0ExCzAJBgNVBAYTAlVTMRgwFgYDVQQD Ew9TdXBlcmZpc2gsIEluYy4wgZ8wDQYJKoZIhvcNAQEBBQADgY0AMIGJAoGBAOjz Shh2Xxk/sc9Y6X9DBwmVgDXFD/5xMSeBmRImIKXfj2r8QlU57gk4idngNsSsAYJb 1Tnm+Y8HiN/+7vahFM6pdEXY/fAXVyqC4XouEpNarIrXFWPRt5tVgA9YvBxJ7SBi 3bZMpTrrHD2g/3pxptMQeDOuS8Ic/ZJKocPnQaQtAgMBAAGjgcAwgb0wDAYDVR0T BAUwAwEB/zAdBgNVHQ4EFgQU+5izU38URC7o7tUJml4OVoaoNYgwgY0GA1UdIwSB hTCBgoAU+5izU38URC7o7tUJml4OVoaoNYihX6RdMFsxGDAWBgNVBAoTD1N1cGVy ZmlzaCwgSW5jLjELMAkGA1UEBxMCU0YxCzAJBgNVBAgTAkNBMQswCQYDVQQGEwJV UzEYMBYGA1UEAxMPU3VwZXJmaXNoLCBJbmMuggkA0vwTh6lE3OcwDQYJKoZIhvcN AQEFBQADgYEApHyg7ApKx3DEcWjzOyLi3JyN0JL+c35yK1VEmxu0Qusfr76645Oj 1IsYwpTws6a9ZTRMzST4GQvFFQra81eLqYbPbMPuhC+FCxkUF5i0DNSWi+kczJXJ TtCqSwGl9t9JEoFqvtW+znZ9TqyLiOMw7TGEUI+88VAqW0qmXnwPcfo= -----END CERTIFICATE----- -----BEGIN PRIVATE KEY----- MIICXgIBAAKBgQDo80oYdl8ZP7HPWOl/QwcJlYA1xQ/+cTEngZkSJiCl349q/EJV Oe4JOInZ4DbErAGCW9U55vmPB4jf/u72oRTOqXRF2P3wF1cqguF6LhKTWqyK1xVj 0bebVYAPWLwcSe0gYt22TKU66xw9oP96cabTEHgzrkvCHP2SSqHD50GkLQIDAQAB AoGBAKepW14J7F5e0ppa8wvOcUU7neCVafKHA4rcoxBF8t+P7UhiMVfn7uQiFk2D K8gXyKpLcEdRb7K7CI+3i8RkoXTRDEZU5XPMJnZsE5LWgNQ+pi3HwMEdR0vD2Iyv vIH3tq6mNKgDu+vozm8DWsEP96jrhVbo1U1rzyEtX46afo79AkEA/VXanGaqj4ua EsqfY6n/7+MTm4iPOM7qfoyI4EppJXZklc/FbcV2lAjY2Jl9U6X7WnqCPn+/zg44 6lKWTnhAawJBAOtmi6nw8WjY6uyXZosE/0r4SkSSo20EJbBCJcgdofKT+VCGB4hp h6XwGdls0ca+qa5ZE1a196dpwwVre0hm88cCQQDrUm3QbHmw/39uRzOJs6dfYPKc vlwz69jdFpQqrFRBjVlf4/FDx3IfjpxHj0RgiEUUxcnoXmh/8qwh1fdzCrbjAkB4 afg/chTLQUrKw5ecvW2p9+Blu20Fsv1kcDHLb/0LjU4XNrhbuz+8TlmqstOMCrPZ j48o5+RLKvqrpxNlMeS5AkEA6qIdW/yp5N8b1j2OxYZ9u5O//BvspwRITGM60Cps yemZE/ua8wm34SKvDHf5uxcmofShW17PLICrsLJ7P35y/A== -----END PRIVATE KEY-----`
E esse exemplo funciona - é o certificado Superfish!

### Visualizar ###

Nas opções de diálogo do ZAP você realmente vê os bytes (codificados em hexadecimal) do certificado. A opção "ver" tenta utilizar a ferramenta default de visualização do seu sistema para exibir os arquivos ".CER". No Windows, isso é mais ou menos igual, ao se exportar o certificado e clicar duas vezes nele.

### Salvar/Exportar ###

Nas opções de diálogo do ZAP você realmente vê os bytes (codificados em hexadecimal) do certificado. Muitos programas utilizam este formato simples para importar/exportar funções. Quando se clica "exportar", esses bytes são gravados no disco. Isso é igual a selecionar e depois copoiar com CTRL+C (copiar para a área de transferência) e guardar num novo arquivo .CER (que é puro texto, conforme você vê no diálogo).

## Certificados dinâmicos ##

Cada instância do ZAP utiliza seu próprio certificado raiz. Claro que você pode importar certificados raiz para utilizá-los em diversas máquinas. Durante a operação, haverá criação de subcertificados, a cada vez que um recurso de HTTPS for requisitado. Isso significa que o certificado da Autoridade Certificadora Raiz é utilizado como um emissor de certificados.

Todo certificados gerado dinamicamente é válido por 1000 dias.
Todo certificado gerado dinamicamente tem força de 2048 bits (RSA com SHA1).
Todo certificado gerado dinamicamente tem um número de série aleatório. Todo certificado gerado dinamicamente consiste dos seguintes identificadores:

`CN = www.example.com E = owasp-zed-attack-proxy@lists.owasp.org C = XX O = OWASP OU = Zed Attack Proxy Project`

*Nota: cada vez que você inicia o ZAP um número de série aleatório de offset é gerado. Todo certificado gerado dinamicamente usará esse offset mais um contador de incremento. Por exemplo: o primeiro certificado criado dinamicamente tem o número de série 2314, o segundo 2315, o terceiro 2316 e assim por diante. A razão para isso é simples: os browsers também fazem cache de certificados. Quando você reinicia o ZAP mas não reinicia o seu browser, pode ser que o browser veja o mesmo certificado, mas com um número de série diferente. Por causa disso, o browser vai reclamar e rejeitar o certificado. Usando o offset aleatório (número aleatório de 48 bits), haverá uma chance em 281.474.976.710.656 de que ao reiniciar o ZAP o número de série offset seja um diferente.
Nesse raro caso você descobrirá que o seu browser reclama de um número de série quebrado dentro do certificado, e então é só reiniciar o browser ;-)* .

## Instalar certificado de Autoridade Certificadora Raiz ##

Qualquer cliente HTTP tem de reconhecer o certificado OWASP Root CA como 'cerfiticado raiz confiável'. Geralmente você tem de instalar manualmente o certificado do ZAP na lista de certificados raiz confiáveis.

### Windows / Internet Explorer ###

O jeito mais fácil é clicar em [ver][] e selecionar 'Instalar certificado'. Outro jeito é salvar/exportar o certificado gerado (copie para o computador-alvo) e clique no arquivo .CER. Quando fizer isso o Wizard de ajuda à instalação de certificados do Windows aparecerá. In this wizard manually choose the certificate store. Não deixe o Windows eseolher automaticamente o armazenamento. Escolha 'certificados raiz confiáveis' ou 'trusted root certificates' como local de armazenamento e finalize o wizard.

Após a instalação, você pode conferir o certificado.

1.  Vá em Opções da Internet
2.  Aba Conteúdo
3.  Clique em Certificados
4.  Clique na aba de certificados raiz confiáveis
5.  O OWASP ZAP Root CA tem de estar lá

### Mozilla Firefox ###

O Firefox usa seu próprio armazenamento de certificado. Por isso você tem de importá-lo duas vezes, quando estiver utilizando o ZAP e o browser no Windows. Installação e depois validação acontecem no mesmo diálogo de preferências:

1.  Entre em Preferências
2.  Aba Avançado
3.  Aba Criptografia/Certificados
4.  Click View Certificates
5.  Click Authorities tab
6.  Clique Importar e escolha o arquivo owasp\_zap\_root\_ca.cer salvo anteriormente
7.  No wizard escolha utilizar este certificado para identificar sites (deixe checadas as caixas de diálogo)
8.  Encerre o wizard

## Riscos ##

**Atenção, existem riscos!**
Ao instalar certificados Root CA gerados pelo ZAP na sua lista de root certificates confiáveis, todo mundo que tiver aquele certificado raiz pode contrabandear dados para o seu sistema (via browser). Significa que quando você não estiver fazendo testes em ambiente seguro mas em máquinas de produção poderá estar abrindo um novo vetor de ataque ao seu próprio sistema.

## Leia também ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiDialogsOptionsCertificate" rel="nofollow">Certificados</a></td>
   <td>para certificados SSL de clientes</td>
  </tr> 
 </tbody>
</table>


[man in the middle]: https://github.com/zaproxy/zap-core-help/wiki/images/maninthemiddle.png
[instala_o]: HelpUiDialogsOptionsDynsslcert#install
[ver]: HelpUiDialogsOptionsDynsslcert#view