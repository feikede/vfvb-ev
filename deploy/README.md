# Automatisches Deployment bei Push auf main

Der Hook `post-receive` läuft auf dem Ubuntu-Git-Server im Bare-Repository.
Er überträgt ausschließlich den Inhalt von `web/` nach
`webuser@vfvb-ev.de:/var/www/html/vfvb-ev/web/`.
Lokale Commits, Pushes auf andere Branches und das Löschen von `main` lösen
kein Deployment aus. Gleichzeitige Deployments werden serialisiert.

## 1. Voraussetzungen

Auf dem Git-Server:

```sh
sudo apt-get update
sudo apt-get install rsync openssh-client util-linux
```

Auf dem Webserver muss `rsync` installiert sein. Das Zielverzeichnis muss
existieren und für `webuser` beschreibbar sein. Falls es neu angelegt werden muss:

```sh
sudo mkdir -p /var/www/html/vfvb-ev/web
sudo chown webuser: /var/www/html/vfvb-ev/web
```

Bereits vorhandene Dateien müssen ebenfalls für `webuser` aktualisierbar sein.

## 2. SSH-Zugang des Git-Server-Benutzers einrichten

Die folgenden Befehle auf dem Git-Server als der Betriebssystembenutzer
ausführen, der die Git-Pushes entgegennimmt (oft `git`). Der Hook läuft unter
diesem Benutzer und verwendet dessen Home-Verzeichnis.

Einen eigenen Schlüssel anlegen; einen vorhandenen Schlüssel dieses Namens
nicht überschreiben:

```sh
ssh-keygen -t ed25519 -f ~/.ssh/vfvb_deploy -N '' -C 'vfvb deployment'
ssh-copy-id -i ~/.ssh/vfvb_deploy.pub webuser@vfvb-ev.de
```

Beim ersten SSH-Kontakt den angezeigten Host-Fingerprint mit dem Fingerprint
des Webservers abgleichen. Diesen kann ein Administrator dort mit
`ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` anzeigen.

Danach den Zugang ohne Passwortabfrage prüfen:

```sh
ssh -i ~/.ssh/vfvb_deploy -o IdentitiesOnly=yes -o BatchMode=yes -o StrictHostKeyChecking=yes webuser@vfvb-ev.de 'test -w /var/www/html/vfvb-ev/web && command -v rsync'
```

Den privaten Schlüssel ausschließlich auf dem Git-Server speichern, niemals
ins Repository aufnehmen.

## 3. Hook installieren

Die Datei `deploy/post-receive` aus diesem Projekt auf den Git-Server kopieren.
Dort den tatsächlichen Pfad zum Bare-Repository einsetzen und als dessen
Besitzer ausführen:

```sh
install -m 755 /pfad/zur/kopierten/post-receive /pfad/zum/repository.git/hooks/post-receive
```

Falls bereits ein `post-receive`-Hook vorhanden ist, den Deployment-Aufruf in
diesen integrieren, statt ihn zu überschreiben. Falls `core.hooksPath`
konfiguriert ist, dessen Verzeichnis verwenden.

## 4. Deployment auslösen

Die Website und die Deployment-Dateien committen und vom lokalen Rechner pushen:

```sh
git push origin main
```

Die Deployment-Ausgabe erscheint beim Push. Für einen erneuten Versuch ohne
neuen Commit kann auf dem Git-Server im Bare-Repository ausgeführt werden:

```sh
printf '%s %s refs/heads/main\n' "$(git rev-parse main)" "$(git rev-parse main)" | hooks/post-receive
```

Ein fehlgeschlagenes Deployment macht den bereits angenommenen Git-Push
nicht rückgängig. Fehler beheben und anschließend erneut deployen.

Dateien werden direkt im Zielverzeichnis aktualisiert; das Deployment ist
nicht atomar. Zusätzliche oder im Repository gelöschte Dateien auf dem
Webserver werden nicht automatisch entfernt.
