### Tomcat Applikation mit IntelliJ IDEA Community Edition 2016.3.4 in einem Docker-Container **debuggen**.

Die Community Edition unterstützt Java EE – Technologien nicht. Mit z.B. Maven ist es möglich so eine Applikation zu bauen, debuggen ist aber nach meinem Wissensstand so nicht möglich. Diese Einschränkung kann man mit einem Docker-Container umgehen. 

Schritte:

1. Docker Installieren. Eine Anleitung findet man z.B. hier: https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-16-04

2. Docker-Socket einrichten:
* Die Socket-Datei als root anlegen/ändern 
```
# sudo vi /etc/systemd/system/docker-tcp.socket
```

3. Ein Tomcat-Image bauen (oder z.B. mein tomcat-debug herunterladen und bauen :-)).

4. Intellij Docker-Plugin installieren (File → Settings → Plugins)

... Bild folgt ...
 
5. Eine Tomcat-Applikation als Projekt anlegen/laden (eine Beilspiel-Applikation folgt…)

6. Docker Run konfigurieren (Run → Edit Configuration… → + → Docker Deployment)

... Bild folgt ... 

