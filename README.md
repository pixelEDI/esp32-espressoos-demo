# EspressoOS auf dem ESP32-S3

Diese Anleitung zeigt, wie du EspressoOS auf einem ESP32-S3 einrichtest und per Shell, SSH und Browser erkundest.

[Video auf YouTube](https://youtube.com/@pixeledi)

In dieser Demo verbindest du dich per SSH mit deinem ESP32-S3, vergleichst die laufenden Prozesse und liest die Systemlaufzeit über die Shell und den Browser aus.

## Zwei Projekte, zwei Chips

| Projekt | Was läuft auf dem Board? |
| --- | --- |
| [JorgeGBeltre/EspressoOS](https://github.com/JorgeGBeltre/EspressoOS) | Auf dem ESP32-S3 läuft ein eigener, von Linux inspirierter Kernel in Rust. Diese Anleitung verwendet EspressoOS. |
| [espressif/meta-espressif](https://github.com/espressif/meta-espressif) | Für den ESP32-S31 stellt Espressif einen Yocto/OpenEmbedded-Layer zum Bauen eines Linux-Images bereit. Der S31-Support ist eine Developer Preview. |

## Was du brauchst

- ESP32-S3 mit 16 MB Flash und 8 MB Octal-PSRAM. Das Projekt verwendet ein ESP32-S3-WROOM-1-N16R8.
- USB-Datenkabel und Zugriff auf die serielle Schnittstelle. Verwende für die Standardkonfiguration den UART-Anschluss des Boards.
- Linux mit Git, [Rust und Cargo](https://rustup.rs/) sowie einem SSH-Client.
- Ein vertrauenswürdiges 2,4-GHz-WLAN, in dem dein Rechner das Board erreichen kann.

Wenn EspressoOS schon läuft, kannst du direkt bei Schritt 3 einsteigen.

## 1. Toolchain auf dem Linux-Rechner installieren

```bash
cargo install espup --locked
cargo install espflash@3.3.0 --locked
espup install
source "$HOME/export-esp.sh"
espflash --version
```

Mit `espup` installierst du die Rust-Toolchain für den Xtensa-Prozessor. Führe die Zeile mit `source` in jedem neuen Build-Terminal erneut aus. Das Projekt benötigt **espflash 3.3.0**. Die Version 4.x erwartet einen App-Deskriptor, der diesem Build fehlt.

## 2. EspressoOS bauen und flashen

Das Flashen überschreibt die bisherige Firmware. Sichere wichtige Daten und prüfe vor dem Flashen, welches Board ausgewählt ist.

```bash
git clone https://github.com/JorgeGBeltre/EspressoOS.git
cd EspressoOS
cargo build --release
cargo run --release
```

Der erste Cargo-Befehl baut das System. Der zweite startet den Flash-Vorgang über den konfigurierten Runner. Verwende den Release-Build für den Octal-PSRAM.

Nach dem Booten solltest du den Prompt `EspressoOS:~$` sehen. Falls der Monitor geschlossen ist, öffne ihn mit `espflash monitor` und drücke kurz Reset. Bleibt die Konsole leer, prüfe den UART-Anschluss. Bei Boards mit ausschließlich USB-Serial-JTAG empfiehlt das Projekt, in `kernel/Cargo.toml` das Feature `uart` von `esp-println` auf `jtag-serial` umzustellen und erneut zu bauen und zu flashen.

## 3. Passwort und WLAN auf dem ESP32 einrichten

Gib diese Befehle in der **seriellen EspressoOS-Shell** ein. Ersetze die Platzhalter vorab. Die Eingaben sind sichtbar, also pausiere Bildschirmaufnahmen und gib keine Zugangsdaten weiter.

```sh
passwd youareme DEIN_EIGENES_SSH_PASSWORT
wifi connect "DEIN_WLAN" "DEIN_WLAN_PASSWORT"
```

`youareme` ist der Standardbenutzer. Setze ein eigenes SSH-Passwort ohne Leerzeichen oder Doppelpunkt und verwende eigene WLAN-Zugangsdaten. Die WLAN-Daten bleiben im nichtflüchtigen Speicher des Boards erhalten.

Notiere die IP aus der Meldung `DHCP IP acquired` und den SHA256-Fingerabdruck aus der Zeile `SSH host key` im Bootlog. Falls nötig, drücke nach dem Einrichten einmal Reset, um den Bootlog erneut zu sehen.

## 4. In der seriellen Shell experimentieren

```sh
ls /
ls /dev
ls /proc
uptime
cat /proc/uptime
free
cat /proc/meminfo
ps
```

| Befehl | Was du siehst |
| --- | --- |
| `ls /` | Die oberste Ebene des Dateisystems |
| `ls /dev` | Geräteschnittstellen des Kernels |
| `ls /proc` | Virtuelle Dateien mit aktuellen Systeminformationen |
| `uptime` und `cat /proc/uptime` | Die Laufzeit in Sekunden bzw. Millisekunden |
| `free` und `cat /proc/meminfo` | Speicherübersicht und Details zu internem SRAM und externem PSRAM |
| `ps` | Die aktuell laufenden Prozesse |

Rufe `cat /proc/uptime` zweimal im Abstand von fünf Sekunden auf. Der zweite Wert sollte um ungefähr 5000 höher liegen.

## 5. Per SSH vom Linux-Rechner verbinden

Lass die serielle Konsole offen. Öffne ein zweites Terminal auf deinem Rechner und ersetze die Beispiel-IP durch die Adresse deines Boards.

```bash
ssh youareme@192.168.178.52
```

Vergleiche beim ersten Verbindungsaufbau den angezeigten Fingerabdruck mit dem seriellen Bootlog. Bestätige bei Übereinstimmung und gib dein SSH-Passwort ein.

Führe in der seriellen Konsole erneut `ps` aus. Vergleiche die Ausgabe mit der Liste vor dem Login. Welche Shell ist dazugekommen? Mit `uptime` kannst du in beiden Sitzungen die Laufzeit vergleichen.

## 6. Systemdaten im Browser abrufen

Starte in der **EspressoOS-Shell über SSH** den eingebauten HTTP-Server und lass die Sitzung offen.

```sh
httpd 8080
```

Öffne am Rechner die folgenden Adressen mit deiner eigenen Board-IP.

- [Laufzeit abrufen](http://192.168.178.52:8080/proc/uptime)
- [Speicherinformationen abrufen](http://192.168.178.52:8080/proc/meminfo)

Lade die erste Seite erneut und vergleiche den Wert mit `cat /proc/uptime` in der seriellen Konsole. Verwende den unverschlüsselten HTTP-Dienst nur im lokalen Testnetz.

Weitere Projekte findest du auf [pixeledi.eu](https://pixeledi.eu).

