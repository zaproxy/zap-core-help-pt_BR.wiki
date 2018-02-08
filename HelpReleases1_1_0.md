# Release 1.1.0 #

Eis as mudanças incorporadas com este release:

## Mudanças significativas: ##

### Remarcado na OWASP ###

O ZAP foi aceito como projeto da OWASP.
Sua home page agora é: http://www.owasp.org/index.php/OWASP\_Zed\_Attack\_Proxy\_Project

### Força Bruta ###

Possibilidade de fazer brute force em arquivos e diretórios baseados em código do projeto OWASP DirBuster.
A nova aba Brute Force mostra arquivos e diretórios encontrados.

### Varredura de Portas ###

Possibilidade de fazer varredura em portas de sites.
A nova aba Port Scan mostra as portas encontradas.

### Aba Active Scan ###

A nova [Aba Active Scan][] mostra as requests e respostas resultantes de varredura ativa de um site.

### Aba Spider ###

A [Aba Spider][] agora permite que você continue utilizando o ZAP ao mesmo tempo em que o spider percorre um site.
Você pode também pausar e reiniciar o spider.

### Sporte a smartcard ###

Foi acrescentado suporte de smart card relacionado ao projeto Andiparos.
Foram testados no Windows os smartcards seguintes:

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Safeguard</td>
   <td>Aladdin eToken</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td></td>
   <td>Aladdin eToken Pro</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Omnikey</td>
   <td>Omnikey 3121</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td></td>
   <td>CardMan 6121</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Gemalto</td>
   <td>Reflex 20 V2</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td></td>
   <td>Swiss Stick</td>
  </tr> 
 </tbody>
</table>

Está informado que estes smartcards funcionam:

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Omnikey</td>
   <td>CardMan 4040</td>
  </tr> 
 </tbody>
</table>

### Menu de Ataque ###

O menu 'Ataque' - botão direito do mouse, na nova [Aba de Sites][] \- permite a você fazer várias varreduras.

### Mais internacionalização ###

Todas as principais abas e menus foram agora internacionalizados.

### Localização ###

Esta versão tem o suporte das seguintes línguas:

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Ingl&ecirc;s</td>
   <td>L&iacute;ngua padr&atilde;o</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Portugu&ecirc;s do Brasil</td>
   <td></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Alem&atilde;o</td>
   <td></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Polon&ecirc;s</td>
   <td></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Espanhol</td>
   <td></td>
  </tr> 
 </tbody>
</table>

### Seleção de linguagem ###

No startup você será convidado a escolher uma linguagem para utilizar.
Novas linguagens são automaticamednte detectadas pela presença de arquivos com nomes do formulário Messages\_<locale>.properties no diretório ZAP.

## Mudanças menores: ##

### Plugins 'default file' desabilitados ###

Os plugins que detectam arquivos padrão (default files) se tornaram redundantes com o novo brute force scanner.
Por causa disso foram desabilitados.

### Sumários de varreduras ###

A contagem do número e tipo de varreduras em ação agora é exibida no [rodapé][rodap].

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
   <td>conjunto completo dos releases</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpCredits" rel="nofollow">Cr&eacute;ditos</a></td>
   <td>pessoas e grupos que tornaram este release poss&iacute;vel</td>
  </tr> 
 </tbody>
</table>


[Aba Active Scan]: HelpUiTabsAscan
[Aba Spider]: HelpUiTabsSpider
[Aba de Sites]: HelpUiTabsSites
[rodap]: HelpUiFooter