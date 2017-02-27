### Tomcat Applikation mit IntelliJ IDEA Community Edition 2016.3.4 in einem Docker-Container **debuggen**.

Die Community Edition unterstützt Java EE – Technologien nicht. Mit z.B. Maven ist es möglich so eine Applikation zu bauen, debuggen ist aber nach meinem Wissensstand so nicht möglich. Diese Einschränkung kann man mit einem Docker-Container umgehen. 

Schritte:

1. Ein Tomcat-Image bauen (oder z.B. mein tomcat-debug herunterladen und bauen :-)).

2. Intellij Docker-Plugin installieren (File → Settings → Plugins)

... Bild folgt ...
 
3. Eine Tomcat-Applikation als Projekt anlegen/laden (eine Beilspiel-Applikation folgt…)

4. Docker Run konfigurieren (Run → Edit Configuration… → + → Docker Deployment)

... Bild folgt ... 

