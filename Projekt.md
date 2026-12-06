<!-- Projekt.md - Zabbix-Agent2 - START -->
# Docker Stack: Zabbix Agent 2 (Monitoring)

Zabbix Agent 2 fuer Host- und Docker-Monitoring auf dem Server. Stellt Metriken
(Container-Status via Docker-Plugin, Systemwerte) fuer den zentralen Zabbix-Server
bereit und kann ueber das Traefik-Netz dessen interne Metrics/Ping (`:8082`) mit abfragen.

Betrieb im Passive-Mode: der Zabbix-Server fragt den Agent auf Port 10050 ab.

## Projektseite auf GitHub
<https://github.com/zabbix/zabbix>

## Doku
<https://www.zabbix.com/de/manuals>

## Docker Hub
<https://hub.docker.com/r/zabbix/zabbix-agent2>
<!-- Projekt.md - Zabbix-Agent2 - ENDE -->
