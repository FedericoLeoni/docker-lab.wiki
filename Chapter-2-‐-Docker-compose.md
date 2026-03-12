All docker infrastructure is declared in the docker-compose.yml file.

In this file are declared 8 containers, 3 networks and 2 volumes.

# *Containers*

The necessary containerers are:
* Prometheus: 
* Node-Exporter:
* Grafana 
* Loki
* Promtail
* CRM
* CRM-DB
* CAdvisor

Some containers need to execute commands at startup (for example, read config files), so the command field is specified.

# *Networks*

There are 3 networks declared with the aim of segmenting the infrastructure:
* Frontend (external)
* Backend (internal)
* Monitoring (internal network dedicated only to monitoring services)

Each container is connected only to the networks it needs. Web exposure is limited to the necessary services, and it is good practice to open only the firewall ports that are explicitly required.

# *Volumes*

Only two Docker volumes are used (crm and crm-db).
The other mounts are bind mounts, which map directories from the host system and are used for read-only access to host files.
