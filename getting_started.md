
# Startup des Projektes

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
6. Nun sollten die LEDs auf dem Board zwischen blau und grün wechseln
    - Andernfalls [TroubleShooting-Guide](/HannesGitH/SWP_Telematik/wiki/double-trouble-%3F) aufsuchen 

## Weiteres Arbeiten

# Übernahme
Falls Interesse besteht, nicht nur den Code über ein Fork mitzunehmen, sondern gleich das ganze Projekt, inklusive Kanban-[Board](https://github.com/HannesGitH/SWP_Telematik/projects/1), Issues, Wiki und einfach allem drum und dran, gebt mir gerne (unter hanneh00@ unsere-uni-standart-addresse) Bescheid, dann kann ich euch zum neuen Maintainer/Inhaber dieses Repos machen :)


# Weiteres
Falls noch weitere Probleme auftreten oder Fragen vorhanden sind, checkt doch mal unseren [Troubleshooting-Guide](https://github.com/HannesGitH/SWP_Telematik/wiki/double-trouble-%3F) ab.