Stand der Dinge:

- Auf dem Dev-Branch steht eine Version des Projektes bereit, die "aufgeräumt" wurde. Viele Dateien die automatisch erstellt wurden, die für unser Projekt allerdings unerheblich sind wurden gelöscht. Dieses Projekt soll der Standard für die zukünftige Arbeit werden, insb. der TZEN-Branch muss neu gestaltet werden.
- Das Projekt unterstützt nun LED-Streifen für mehr *Pepp*
- Es fand Recherche statt wie man Das Board mit dem Internet verbinden kann
- Wir wissen nun wie man in das Projekt eigene Ordner erstellen kann, sodass die IDE diese auch beachtet

ToDo:

- Wir müssen uns entscheiden, wie wir Verbindung zum Internet herstellen wollen (zstl. Hardware (W5x00 Chip), USB-C?). Allgmein stellt diese Aufgabe gerade den größten Aufwand dar und sollte priorisiert behandelt werden.
- Auch ohne Hardware arbeiten wir zurzeit daran FreeRTOS+TCP zu importieren. Wir erwarten nicht, dass das Projekt läuft, wir besitzen auch offensichtlich noch nicht die Möglichkeit eine solche Verbindung aufzunbauen. Trotzdem sollte das Projekt mit den entsprechenden Definitionen kompilieren.
- Eine Überlegung ist aktuell anstelle des mit dem vom [offiziellen Repo von ST](https://github.com/STMicroelectronics/STM32CubeL5) mitgeliefertem FreeRTOS eines per Hand zu importieren/integrieren
    - welche Rolle spielt dabei CMSIS?