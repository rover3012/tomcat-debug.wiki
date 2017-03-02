### Tomcat Applikation mit IntelliJ IDEA Community Edition 2016.3.4 in einem Docker-Container **debuggen**.

Die Community Edition unterstützt Java EE – Technologien nicht. Mit z.B. Maven ist es möglich so eine Applikation zu bauen, debuggen ist aber nach meinem Wissensstand so nicht möglich. Diese Einschränkung kann man mit einem Docker-Container umgehen. 

Schritte:

- Docker Installieren. Eine Anleitung findet man z.B. hier: https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-16-04

- Docker-Socket einrichten (z.B. mit dem Port 2376):

  - Die Socket-Datei als root anlegen/ändern 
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
sudo systemctl enable docker-tcp.socket
sudo systemctl enable docker.socket
sudo systemctl stop docker
sudo systemctl start docker-tcp.socket
sudo systemctl start docker
```

- Ein Tomcat-Image bauen (oder z.B. mein tomcat-debug herunterladen und bauen :-)).

- Intellij Docker-Plugin installieren (File → Settings → Plugins)

  ![Docker-Plugin installieren](https://cloud.githubusercontent.com/assets/25439654/23524466/09b7cba0-ff8b-11e6-95a0-09b724ced6f1.png)
 
- Eine Tomcat-Applikation als Projekt anlegen/laden (eine Beilspiel-Applikation folgt…)

- Docker Run konfigurieren (Run → Edit Configuration… → + → Docker Deployment)
 ![Konfiguration mit docker-compose](https://cloud.githubusercontent.com/assets/25439654/23524802/852f94ce-ff8c-11e6-81b9-3b16d6cf0de6.png)
- Zugriff auf Docker-Dienst einrichten (unter Docker-Server):
![Docker-Dienst API ](https://cloud.githubusercontent.com/assets/25439654/23525069/782c00a4-ff8d-11e6-8eef-5cd8fe2cb654.png)
- Oder Konfiguration mit Dockerfile:
![Konfiguration mit Dockerfile](https://cloud.githubusercontent.com/assets/25439654/23524803/87d39e6e-ff8c-11e6-97ef-2ba87dcb3f09.png)

Unter "Before launch:..." trägt man Maven-Befehl ein, "prepare-package war:exploded" schlisst Erstellung der WAR-Datei aus, der Container startet schneller.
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