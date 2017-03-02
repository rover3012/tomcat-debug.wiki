### Tomcat Applikation mit IntelliJ IDEA Community Edition 2016.3.4 in einem Docker-Container **debuggen**.

Die Community Edition unterstützt Java EE – Technologien nicht. Mit z.B. Maven ist es möglich so eine Applikation zu bauen, debuggen ist aber nach meinem Wissensstand so nicht möglich. Diese Einschränkung kann man mit einem Docker-Container umgehen. 

Mit folgenden Schritten richtet man die Debugging im Docker-Container ein.

- Docker Installieren. Eine Anleitung findet man z.B. hier: https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-16-04

- Docker-Socket einrichten (z.B. mit dem Port 2376):

  - Die Socket-Datei als **root** anlegen/ändern 
```
# sudo vi /etc/systemd/system/docker-tcp.socket
```
  die Datei soll folgendes beinhalten:
```
[Unit]
Description="Docker Socket for the API"
[Socket] 
ListenStream=2376
BindIPv6Only=both 
Service=docker.service 
[Install]
WantedBy=sockets.target
```
- Socket aktivieren und Docker-Dienst neu starten:
```
# sudo systemctl enable docker-tcp.socket
# sudo systemctl enable docker.socket
# sudo systemctl stop docker
# sudo systemctl start docker-tcp.socket
# sudo systemctl start docker
```

- Ein Tomcat-Image bauen (oder z.B. mein tomcat-debug herunterladen und bauen :-)).

- Intellij Docker-Plugin installieren (File → Settings → Plugins)

  ![Docker-Plugin installieren](https://cloud.githubusercontent.com/assets/25439654/23524466/09b7cba0-ff8b-11e6-95a0-09b724ced6f1.png)
 
- Eine Tomcat-Applikation als Projekt anlegen/laden (eine Beilspiel-Applikation folgt…)

- Docker Run konfigurieren (Run → Edit Configuration… → + → Docker Deployment):
-- Konfiguration mit Dockerfile:
![Konfiguration mit Dockerfile](https://cloud.githubusercontent.com/assets/25439654/23524803/87d39e6e-ff8c-11e6-97ef-2ba87dcb3f09.png)

Unter "Before launch:..." trägt man Maven-Befehl ein, z.B. "install", "prepare-package war:exploded" schlisst Erstellung der WAR-Datei aus, der Container startet entsprechend schneller.

- Zugriff auf Docker-Dienst einrichten (unter Docker-Server):
![Docker-Dienst API ](https://cloud.githubusercontent.com/assets/25439654/23525069/782c00a4-ff8d-11e6-8eef-5cd8fe2cb654.png)
Der Port soll gleich mit dem Port aus der Datei **/etc/systemd/system/docker-tcp.socket** sein.

Dockerfile:
```
FROM tomcat-debug
#App-Verzeichnis im Container anlegen
RUN mkdir /usr/local/tomcat/webapps/<app_name>
# Applikation in den Container kopieren
COPY ./target/<app_name>-1.0.0/ /usr/local/tomcat/webapps/<app_name>/
```
- Unter "Container" steht Pfad zu JSON-Datei die Ports definiert:
![Pfad zu Konfig-JSON-Datei](https://cloud.githubusercontent.com/assets/25439654/23525810/0130d9fe-ff90-11e6-8202-3e0be44bcce6.png)

Die JSON-Datei:
```
{
  "_comment": "FOR DETAILED FORMAT LOOK AT https://docs.docker.com/reference/api/docker_remote_api_v1.16/#create-a-container",
  "AttachStdin": true,
  "OpenStdin": true,
  "ExposedPorts": {
    "8080/tcp": {},
    "8000/tcp": {}
  },
  "HostConfig": {
    "PortBindings": {
      "8000/tcp": [{ "HostPort": "8000", "HostIp":"0.0.0.0" }],
      "8080/tcp": [{ "HostPort": "8080", "HostIp":"0.0.0.0" }]

    }
  }
}
```
- Konfiguration mit Docker-Compose
 ![Konfiguration mit docker-compose](https://cloud.githubusercontent.com/assets/25439654/23524802/852f94ce-ff8c-11e6-81b9-3b16d6cf0de6.png)

Die docker-compose.yml -Datei kann wie folgt aussehen:
```
version: '2'
services:
  docker_test:
    ports:
      - "8080:8080"
      - "8000:8000"
    volumes:
      - ./target/<app_name>-1.0.0:/usr/local/tomcat/webapps/<app_name>
```

Da bei Docker-compose kein Docker-Image gebaut wird, startet der Container schneller, es soll aber Remote-Debug konfiguriert und einschließend nach dem Container-Start gestartet werden (unter Run...).
![Remote-Debug Konfiguration](https://cloud.githubusercontent.com/assets/25439654/23526205/8a0303d2-ff91-11e6-94bd-94ccb199f9b3.png) 

Viel Spaß!