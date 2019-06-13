# Server configuration

Diese Seite beinhaltet alle Konfigurationen, die für den Server benötigt werden, auf dem die Installationsdateien gehostet werden. Die hier genannten Informationen wurden auf einem Windows Server 2016 Standard getestet.\
Genutzte Werte in dieser Anleitung: \
Freigabename: ODT \
Server: fs-o.localdomain

## Ordnerfreigabe

Da auf die Freigabe anonym zugegriffen werden muss, wird im Skript ggf. kurzfristig für die Installation der Gästezugriff erlaubt.

**Es muss sichergestellt sein, dass die Nutzer auch Updates von der konfigurierten Freigabe beziehen können**

### Freigaberichtlinien anpassen

Damit die Freigabe auch von jedem aufgerufen und gestartet werden kann, müssen versch. Richtlinien zunächst freigeschaltet werden. Dies wird benötigt, da die Installation von Office mit opsi ja nicht im Benutzerkontext ausgeführt wird. Folgende Einstellungen müssen in den Gruppenrichtlinien des Servers (gpedit.msc) eingestellt werden.

* Computer configuration -> Windows Settings -> Security Settings -> Local Policies -> Security Options
  * Accounts: Guest account status \
Enabled
  * Network access: Let Everyone permissions apply to anonymous users \
Enabled
  * Network access: Do not allow anonymous enumeration of SAM accounts and shares \
Disabled
  * Network access: Shares that can be accessed anonymously \
Hier muss der Freigabename eingetragen werden: ODT

### Freigabe einrichten

Auf dem Server muss ein Ordner erstellt werden, in dem alle Setupdateien liegen. Dieser Ordner muss wie folgt beschrieben freigegeben werden.

Eigenschaften des Ordners:
* Security
  * Everyone -> Read & Execute, List folder contents, Read
  * Administrator -> Full Control
  * ggf. noch eigene Berechtigungen
* Sharing
  * Advanced Sharing
    * [X] Share this folder
    * Sharename -> Freigabename, z.B. ODT
    * Permissions
      * Everyone -> Allow Read
      * Guests -> Allow Read
      * Administrator -> Allow Full Control

**ACHTUNG: Diese Einstellungen wurden von Microsoft aus gutem Grunde deaktiviert. Bitte auf eigene Gefahr nutzen!**

## Setupfiles

### Ordnerstruktur

Da dieses Paket mit versch. Konfigurationsdateien arbeitet, empfiehlt es sich, hierfür auch eine entsprechende Ordnerstruktur anzulegen. Diese kann z.B. wie folgt aussehen:
* ODT
   * Office
      * x64
      * x86
   * Project
      * x64
      * x86
   * Visio
      * x64
      * x86
   * setup.exe
   * Office64.xml
   * Office64-removeOld.xml
   * Office86.xml
   * Office86-removeOld.xml
   * Project64.xml
   * Project64-removeOld.xml
   * Project86.xml
   * Project86-removeOld.xml
   * Visio64.xml
   * Visio64-removeOld.xml
   * Visio86.xml
   * Visio86-removeOld.xml