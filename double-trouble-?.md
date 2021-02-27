fear no more !

# Brechstangen
### BuildProbleme
```
- project-> clean -> all

- build secure
- build nonsecure
```

---

# Installation
<details>
  <summary>Problemlösungen zeigen</summary>
  
### Ich kann die CubeIDE nicht herunterladen
stell sicher, dass du den Link, der dir per eMail geschickt wurde, in derselben Browserinstanz geöffnet wird, in welcher du den Download angefordert hast. 
</details>


# Building/Compiling/Assembling
<details><summary>Problemlösungen zeigen</summary>
### bei mir klappt alles bei wem anders aber nicht
- Stell sicher, dass, falls neue Dateien hinzugefügt wurden, diese mit relativen Pfaden angegeben sind (in der .project Datei sollte kein C:/ o.Ä. vorkommen, sondern nur Sachen wie $%7BPARENT-2-PROJECT_LOC%7D/)

### "undefined reference to `Secure[...]"
- erst Secure bauen dann nichtsecure, siehe [Brechstange](https://github.com/HannesGitH/SWP_Telematik/wiki/double-trouble-%3F/#buildprobleme)
</details>


# Running/Debugging
<details><summary>Problemlösungen zeigen</summary>

### Es passiert irgendwie nix
### Der Debugger bekommt keine Verbindung
- Stell sicher, dass dein USB-Kabel Datenübertragung unterstützt#

### Der Debugger verliert wieder umgehend seine Verbindung
- Das soll so sein wenn du auf "run" statt auf "debug" drückst

### Der Debugger toggelt keine breakpoints / ist in einer Dauerschleife
- einmal den schwarzen Reset-Knopf drücken 
</details>



# Andere Probleme
<details><summary>Problemlösungen zeigen</summary>


#### Disable TrustZone and Read Out Protection
If TrustZone is enabled it is not possible to disable it without activating the Read Out Protection and boot to RSS (Root Security Service), which boots the core in an unsecure state. However, before one should enable TrustZone and the Read Out Protection there are some important things to be checked:
1. NEVER use Read Out Protection Level 2, once activated, the board will be locked forever
2. Before enabling Read Out Protection Level 0.5 or 1, make sure to check the following options in the STM32CubeProgrammer:
    - The BOOT LOCK Bit has to be set to 0
    - The nSWBOOT0 has to be set to 1
3. Also in the STM32CubeProgrammer, at the adresse 0x0BF97FFE, the Value should not be 0x00D0
Once these options have been checked, you may proceed to set the RDP Level to 0.5 or 1. Once you have raised the Level of the Read Out Protection you will not be able to connect yout device with the STM32CubeProgrammer, at least not until you boot to RSS.
RSS can be booted by connecting Pin 5 and 7 at C11. Once these Pins are connected, you can reset the device. If the blue and red LED are turned on, you have sucessfully bootes to RSS. Now you can connect with the STM32CubeProgrammer and disable the Read Out Protection and TrustZone (TZEN Bit). After another reset, the device should be fully accessible and TrustZone is diabled


</details>

---

Ist hier keine Lösung für euer Problem zu finden, ihr denkt aber wir sind daran schuld, dann meldet euch gerne!
Vielleicht findet ihr ja aber auch schon eine Lösung in den [Issues](https://github.com/HannesGitH/SWP_Telematik/issues?q=is%3Aissue+label%3Atrouble+) denen wir schon begegnet sind.