[weiteres](https://github.com/HannesGitH/SWP_Telematik/wiki/getting_started#%C3%9Cbernahme)
# Startup des Projektes
- [hard-/software](https://github.com/HannesGitH/SWP_Telematik/wiki/getting_started#ben%C3%B6tigte-hard--software)
- [erstes Ausführen](https://github.com/HannesGitH/SWP_Telematik/wiki/getting_started#erstes-ausf%C3%BChren)

## Benötigte Hard-/ Software
### Dringend
##### Hard
- Nucleo L552ze-q (theoretisch erweiterbar auf alle Boards mit TrustZone)
- micro-USB Datenkabel
- euer PC
##### Soft
- [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html)
- git 
### Optional
##### Hard (zur verwendung von LED-Streifen)
- RGB-LED-Streifen (non Addressable, common plus), 12v (maximal 8m)
- Entsprechendes Netzteil (12v DC, >6A)
- LED-Controller auf Basis des P9813: [hier](https://www.aliexpress.com/item/32830690283.html?spm=a2g0s.9042311.0.0.27424c4d2ZuiRu)
    - <sub><sup>Andere Controller basierend auf dem P9813 gehen natürlich auch, dann muss allerdings auf entsprechende Spannung und Stromstärke der LEDS und des Netzteils geachtet werden.</sup></sub>
- 4 Male-Male Jumper-wires
- Verbindung zwischen controller und LED-Streifen
   - Male-Female Jumper-wires
##### Soft (Um verschiedene Versionen (z.B. mit oder ohne TrustZone) auszuführen)
- STM32CubeProgrammer
   - theoretisch nicht nötig, da das CLI bereits mit der IDE kommt, wer lieber ein GUI hat, bitteschön :)

## Erstes Ausführen

1. Installiere die [CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html)
<sub><sup>(Dabei ist völlig egal welches der 3 unterstützten Betriebsysteme ihr verwendet.)</sup></sub>
2. Clone dieses Repo in einen von dir gewählten Ordner (ab jz als `ordner` bezeichnet)
3. Öffne das Projekt mit der CubeIDE
    - Öffne die CubeIDE
    - File > Open Projects From File System... > `ordner`/Demonstartor/STM32CubeIDE auswählen > finish
4. Projekt bauen
    - Demonstartor Expandieren
    - Secure auswählen und mit dem Hammer-Icon bauen
    - selbes für Non-Secure (wichtig: erst nachdem secure fertig gebaut ist)
    - Dabei: Fehlerkonsole beobachten und ggf. [TroubleShooting-Guide](/HannesGitH/SWP_Telematik/wiki/double-trouble-%3F) aufsuchen 
5. Projekt ausführen 
    - Nucleo-L552ZE-Q via micro-USB an den PC anschliessen
    - Auf den Pfeil oder Den Käfer zum Ausführen bzw. Debuggen der Anwendung klicken
        -falls ein Fenster zur Auswahl aufkommt, einfach `STM32 Cortex-M C/C++ Application` auswählen und Okay drücken
6. Nun sollten die LEDs auf dem Board zwischen blau und grün wechseln
    - Andernfalls [TroubleShooting-Guide](/HannesGitH/SWP_Telematik/wiki/double-trouble-%3F) aufsuchen 

## Weiteres Arbeiten
### Mehr _PEPP_ durch mehr LEDs
7. Gerät (und Netzteil!) vom Strom trennen
8. So verkabeln:
    - <img src="/HannesGitH/SWP_Telematik/blob/static/assets/img/schaltplan/schaltplan_beschriftet.jpg" alt="schaltplan" height="500" />
    - <sub><sup>Der Daten und Clock-Pin, können dabei auch anders gewählt werden, müssten dann aber [hier](https://github.com/HannesGitH/SWP_Telematik/blob/1c406a1ce3bcbf788c1bdd2144e6bac992a5328a/Demonstrator/Secure/Src/LEDController.cpp#L91) (oder [hier](https://github.com/HannesGitH/SWP_Telematik/blob/1c406a1ce3bcbf788c1bdd2144e6bac992a5328a/Demonstrator/Secure/Src/main.c#L126)) angepasst werden</sup></sub>
9. Erst als letztes das Netzteil anschließen
    - Alles auf eigene Verantwortung, die 12V nach dem Netzteil sind allerdings normalerweise für den Menschen ungefährlich (für das board aber schon)
10. Nun sollte das ganze Band zwischen Blau und Grün Übergehen ^^
    - Falls nicht siehe [TroubleShooting-Guide](/HannesGitH/SWP_Telematik/wiki/double-trouble-%3F) aufsuchen

### Unterschiedliche Configs
11. Um TrustZone zu deaktivieren öffne den CubeProgrammer
12. Setze hier unter OB (option-bytes) TZEN (**T**rust**Z**one-**En**abled) auf 0 oder 1 (Niemals 2!)
13. Bei TZEN=0 sollten nun auch die roten LEDs leuchten

# Übernahme
Falls Interesse besteht, nicht nur den Code über ein Fork mitzunehmen, sondern gleich das ganze Projekt, inklusive Kanban-[Board](https://github.com/HannesGitH/SWP_Telematik/projects/1), Issues, Wiki und einfach allem drum und dran, gebt mir gerne (unter hanneh00@ unsere-uni-standart-addresse) Bescheid, dann kann ich euch zum neuen Maintainer/Inhaber dieses Repos machen :)


# Weiteres
Falls noch weitere Probleme auftreten oder Fragen vorhanden sind, checkt doch mal unseren [Troubleshooting-Guide](https://github.com/HannesGitH/SWP_Telematik/wiki/double-trouble-%3F) ab.