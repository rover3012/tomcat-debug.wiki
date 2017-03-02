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

  ... Bild folgt ... 

