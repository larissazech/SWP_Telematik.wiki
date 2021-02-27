fear no more !

# Brechstangen
### Flashing/Running etc
alles via CubeProgrammer Löschen (siehe [hier](https://github.com/HannesGitH/SWP_Telematik/wiki/STM32CubeProgrammer#other-useful-options))

### BuildProbleme
```
- project-> clean -> all

- build secure
- build nonsecure
```

---

# Installation
<details open>
  <summary>Problemlösungen</summary>
  
### Ich kann die CubeIDE nicht herunterladen
stell sicher, dass du den Link, der dir per eMail geschickt wurde, in derselben Browserinstanz geöffnet wird, in welcher du den Download angefordert hast. 
</details>

### Meine CubeProgrammer Installation verschwindet andauernd
- nein tut sie nicht, sie registriert sich bloß in keiner der Windows entries für Apps o.Ä. 
- Einfach "C:\Program Files\STMicroelectronics\STM32Cube\STM32CubeProgrammer\bin\" oder deinen Installationspfad öffnen

# Building/Compiling/Assembling
<details open><summary>Problemlösungen</summary>

### bei mir klappt alles bei wem anders aber nicht
- Stell sicher, dass, falls neue Dateien hinzugefügt wurden, diese mit relativen Pfaden angegeben sind (in der .project Datei sollte kein C:/ o.Ä. vorkommen, sondern nur Sachen wie $%7BPARENT-2-PROJECT_LOC%7D/)

### "undefined reference to `Secure[...]"
- erst Secure bauen dann nichtsecure, siehe [Brechstange](https://github.com/HannesGitH/SWP_Telematik/wiki/double-trouble-%3F/#buildprobleme)
</details>


# Flashing
<details open><summary>Problemlösungen</summary>

## Siehe hierzu auch unter [Programmer](https://github.com/HannesGitH/SWP_Telematik/wiki/STM32CubeProgrammer)
- disconnect cubeprogrammer when flashing a new sketch

### "Data mismatch found at [...]"
- Stelle sicher, dass die Trustzone-Configuration, die momentan auf dem Board vorhanden ist mit der des Projektes übereinstimmt

### "target not halted"
- boot into rss-mode as described [here](https://github.com/HannesGitH/SWP_Telematik/issues/56#issuecomment-774201041)

### "Error in STM32CubeProgrammer"
- Stelle sicher, dass die Board-Configuration korrekt ist, z.b. dass die watermark-Region korrekt gesetzt sind, siehe dazu auch [hier](https://github.com/HannesGitH/SWP_Telematik/wiki/STM32CubeProgrammer#board-configuration)


</details>


# Running/Debugging
<details open><summary>Problemlösungen</summary>

### Probleme mit dem OS? z.B. dass ein thread nicht ordentlich ausgeführt wird, oder `osDelay` in einer Dauerschleife hängt?
- liegt wahrscheinlich daran, dass der entsprechende Thread einen größeren Thread braucht.
    - gehe dazu in die .ioc-Datei unter freeRTOS -> tasks und queues -> entsprechender Thread und erhöhe die Stack-Size

### Es passiert irgendwie nix
### Der Debugger bekommt keine Verbindung
- Stell sicher, dass dein USB-Kabel Datenübertragung unterstützt#

### Der Debugger verliert wieder umgehend seine Verbindung
- Das soll so sein wenn du auf "run" statt auf "debug" drückst

### Der Debugger toggelt keine breakpoints / ist in einer Dauerschleife
- einmal den schwarzen Reset-Knopf drücken 
</details>



# Andere Probleme
<details open><summary>Problemlösungen</summary>


### Disable TrustZone and Read Out Protection

1. connect CubeProgrammer
2. set RDP to 0.5 (aka 0x55) but **keep nBOOT0 and nSWBOOT0 OB activated as this is the only way to get the Board into RSS-mode from which the regression can be done**
3. Apply
4. get Device into RSS mode
    - connect Boot0 pin to vdd
    - push reset button (the black one on the board itself)
    - blue and red should light up
5. connect CubeProgrammer via HotPlug mode
6. set RDP to 0 and TZEN also 
7. Apply and done TZ is now disabled


</details>

---

Ist hier keine Lösung für euer Problem zu finden, ihr denkt aber wir sind daran schuld, dann meldet euch gerne!
Vielleicht findet ihr ja aber auch schon eine Lösung in den [Issues](https://github.com/HannesGitH/SWP_Telematik/issues?q=is%3Aissue+label%3Atrouble+) denen wir schon begegnet sind.