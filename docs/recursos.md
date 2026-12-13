# Recursos

Webs de referencia en ciberseguridad que conviene conocer, organizadas por temática.

> ⭐ = recurso de uso casi diario en pentesting o presente en cualquier formación.<br>
> Las demás son igual de reconocidas, pero más específicas.<br>
> El orden dentro de cada tabla va, aproximadamente, de más a menos uso general.<br>
> Es una **selección orientativa**, no un ranking oficial.

## Índice

- [Metodología y chuletas](#metodología-y-chuletas)
- [Active Directory](#active-directory)
- [Vulnerabilidades y marcos de referencia](#vulnerabilidades-y-marcos-de-referencia)
- [Práctica](#práctica)
- [Writeups](#writeups)
- [Herramientas online y diccionarios](#herramientas-online-y-diccionarios)
- [OSINT](#osint)
- [En español](#en-español)
- [Noticias](#noticias)

## Metodología y chuletas

<table>
  <tr><th width="350">Recurso</th><th width="650">Descripción</th></tr>
  <tr><td>⭐ <a href="https://book.hacktricks.wiki">HackTricks</a></td><td>Enciclopedia del pentesting: técnicas por servicio, puerto y tecnología</td></tr>
  <tr><td>⭐ <a href="https://github.com/swisskyrepo/PayloadsAllTheThings">PayloadsAllTheThings</a></td><td>Payloads para inyecciones, bypass, reverse shells…</td></tr>
  <tr><td>⭐ <a href="https://gtfobins.github.io">GTFOBins</a></td><td>Escalada de privilegios en Linux abusando de binarios legítimos</td></tr>
  <tr><td>⭐ <a href="https://www.revshells.com">revshells.com</a></td><td>Generador de reverse shells en cualquier lenguaje</td></tr>
  <tr><td><a href="https://lolbas-project.github.io">LOLBAS</a></td><td>Como GTFOBins, pero para binarios de Windows</td></tr>
  <tr><td><a href="https://gchq.github.io/CyberChef/">CyberChef</a></td><td>"Navaja suiza" para codificar, decodificar y transformar datos</td></tr>
  <tr><td><a href="https://explainshell.com">explainshell</a></td><td>Explica qué hace cada parte de un comando</td></tr>
</table>

<sub>[↑ Volver al índice](#índice)</sub>

## Active Directory

<table>
  <tr><th width="350">Recurso</th><th width="650">Descripción</th></tr>
  <tr><td>⭐ <a href="https://www.thehacker.recipes">The Hacker Recipes</a></td><td>Referencia de ataques a AD: Kerberos, delegaciones, ADCS, NTLM relay…</td></tr>
  <tr><td>⭐ <a href="https://swisskyrepo.github.io/InternalAllTheThings/">InternalAllTheThings</a></td><td>El "PayloadsAllTheThings" de AD e infraestructura interna (mismo autor)</td></tr>
  <tr><td>⭐ <a href="https://orange-cyberdefense.github.io/ocd-mindmaps/">Orange Cyberdefense AD mindmap</a></td><td>Mapa mental del pentest a AD, desde sin credenciales hasta administrador del dominio</td></tr>
  <tr><td><a href="https://wadcoms.github.io">WADComs</a></td><td>Eliges qué tienes (usuario, hash, ticket…) y te da los comandos de ataque</td></tr>
  <tr><td><a href="https://adsecurity.org">adsecurity.org</a></td><td>Artículos de referencia sobre seguridad de AD, sobre todo Kerberos</td></tr>
  <tr><td><a href="https://www.ired.team">ired.team</a></td><td>Notas de red team con mucho contenido de AD y Windows</td></tr>
  <tr><td><a href="https://github.com/Orange-Cyberdefense/GOAD">GOAD</a></td><td>Laboratorio de AD vulnerable para montar en local</td></tr>
</table>

<sub>[↑ Volver al índice](#índice)</sub>

## Vulnerabilidades y marcos de referencia

<table>
  <tr><th width="350">Recurso</th><th width="650">Descripción</th></tr>
  <tr><td>⭐ <a href="https://www.exploit-db.com">Exploit-DB</a></td><td>Exploits públicos. En Kali, también offline con <code>searchsploit</code></td></tr>
  <tr><td>⭐ <a href="https://owasp.org">OWASP</a></td><td>Top 10, guía de pruebas web (WSTG) y Cheat Sheet Series</td></tr>
  <tr><td><a href="https://www.cvedetails.com">CVE Details</a></td><td>CVE por fabricante, producto y versión, con CVSS y exploits conocidos</td></tr>
  <tr><td><a href="https://vulners.com">Vulners</a></td><td>Buscador que reúne CVE, exploits y avisos. Script de nmap: <code>nmap -sV --script vulners &lt;ip&gt;</code></td></tr>
  <tr><td><a href="https://www.cve.org">CVE</a></td><td>Catálogo oficial de vulnerabilidades</td></tr>
  <tr><td><a href="https://nvd.nist.gov">NVD</a></td><td>Base de datos del NIST con la puntuación CVSS de cada CVE</td></tr>
  <tr><td><a href="https://attack.mitre.org">MITRE ATT&amp;CK</a></td><td>Tácticas y técnicas de atacantes reales; lenguaje común entre red y blue team</td></tr>
  <tr><td><a href="https://www.cisa.gov/known-exploited-vulnerabilities-catalog">CISA KEV</a></td><td>Vulnerabilidades que se están explotando activamente</td></tr>
</table>

<sub>[↑ Volver al índice](#índice)</sub>

## Práctica

<table>
  <tr><th width="350">Recurso</th><th width="650">Descripción</th></tr>
  <tr><td>⭐ <a href="https://www.hackthebox.com">Hack The Box</a></td><td>Máquinas y laboratorios, también de AD</td></tr>
  <tr><td>⭐ <a href="https://portswigger.net/web-security">PortSwigger Web Security Academy</a></td><td>Curso gratuito de hacking web con laboratorios</td></tr>
  <tr><td><a href="https://tryhackme.com">TryHackMe</a></td><td>Más guiado; ideal para empezar</td></tr>
  <tr><td><a href="https://www.vulnhub.com">VulnHub</a></td><td>Máquinas vulnerables para descargar y practicar en local</td></tr>
  <tr><td><a href="https://overthewire.org">OverTheWire</a></td><td>Wargames; <em>Bandit</em> es perfecto para aprender Linux</td></tr>
  <tr><td><a href="https://ctftime.org">CTFtime</a></td><td>Calendario y ranking de competiciones CTF</td></tr>
</table>

<sub>[↑ Volver al índice](#índice)</sub>

## Writeups

<table>
  <tr><th width="350">Recurso</th><th width="650">Descripción</th></tr>
  <tr><td><a href="https://0xdf.gitlab.io">0xdf</a></td><td>Writeups muy detallados de máquinas de Hack The Box</td></tr>
  <tr><td><a href="https://0xdf.gitlab.io/cheatsheets/">0xdf</a></td><td>Cheatsheets para SMB, LDAP y más</td></tr>
  <tr><td><a href="https://ippsec.rocks">ippsec.rocks</a></td><td>Buscador por técnica dentro de los vídeos de IppSec</td></tr>
</table>

<sub>[↑ Volver al índice](#índice)</sub>

## Herramientas online y diccionarios

<table>
  <tr><th width="350">Recurso</th><th width="650">Descripción</th></tr>
  <tr><td>⭐ <a href="https://github.com/danielmiessler/SecLists">SecLists</a></td><td>Diccionarios para fuzzing, contraseñas, usuarios… En Kali: <code>/usr/share/seclists</code></td></tr>
  <tr><td><a href="https://www.shodan.io">Shodan</a></td><td>Buscador de dispositivos y servicios expuestos en Internet</td></tr>
  <tr><td><a href="https://crt.sh">crt.sh</a></td><td>Certificados emitidos para un dominio; útil para encontrar subdominios</td></tr>
  <tr><td><a href="https://www.virustotal.com">VirusTotal</a></td><td>Análisis de archivos y URLs sospechosas</td></tr>
  <tr><td><a href="https://crackstation.net">CrackStation</a></td><td>Comprobar hashes contra tablas precalculadas</td></tr>
</table>

<sub>[↑ Volver al índice](#índice)</sub>

## OSINT

<table>
  <tr><th width="350">Recurso</th><th width="650">Descripción</th></tr>
  <tr><td>⭐ <a href="https://osintframework.com">OSINT Framework</a></td><td>Directorio en árbol de herramientas según lo que buscas: usuario, email, dominio…</td></tr>
  <tr><td><a href="https://inteltechniques.com">IntelTechniques</a></td><td>Herramientas y metodología OSINT de Michael Bazzell</td></tr>
  <tr><td><a href="https://bellingcat.gitbook.io/toolkit">Bellingcat Toolkit</a></td><td>Herramientas que usan los investigadores de Bellingcat</td></tr>
  <tr><td><a href="https://haveibeenpwned.com">Have I Been Pwned</a></td><td>Comprobar si un email aparece en filtraciones</td></tr>
  <tr><td><a href="https://github.com/sherlock-project/sherlock">Sherlock</a></td><td>Busca un nombre de usuario en cientos de redes sociales</td></tr>
  <tr><td><a href="https://github.com/laramies/theHarvester">theHarvester</a></td><td>Recopila emails, subdominios y hosts de un dominio (incluido en Kali)</td></tr>
</table>

<sub>[↑ Volver al índice](#índice)</sub>

## En español

<table>
  <tr><th width="350">Recurso</th><th width="650">Descripción</th></tr>
  <tr><td><a href="https://www.incibe.es">INCIBE</a></td><td>Instituto Nacional de Ciberseguridad: avisos, guías y formación (INCIBE-CERT)</td></tr>
  <tr><td><a href="https://www.ccn-cert.cni.es">CCN-CERT</a></td><td>CERT gubernamental español: guías CCN-STIC y avisos</td></tr>
  <tr><td><a href="https://unaaldia.hispasec.com">Una al día</a></td><td>Noticias de seguridad en español (Hispasec)</td></tr>
</table>

<sub>[↑ Volver al índice](#índice)</sub>

## Noticias

<table>
  <tr><th width="350">Recurso</th><th width="650">Descripción</th></tr>
  <tr><td><a href="https://thehackernews.com">The Hacker News</a></td><td>Noticias de vulnerabilidades, ataques e incidentes</td></tr>
  <tr><td><a href="https://www.bleepingcomputer.com">BleepingComputer</a></td><td>Noticias de seguridad, ransomware y filtraciones</td></tr>
  <tr><td><a href="https://krebsonsecurity.com">Krebs on Security</a></td><td>Investigación periodística sobre cibercrimen</td></tr>
</table>

<sub>[↑ Volver al índice](#índice)</sub>
