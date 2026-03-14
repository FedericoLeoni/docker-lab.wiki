All docker infrastructure is declared in the docker-compose.yml file.

In this file are declared 8 containers, 3 networks and 2 volumes.

# *Containers*

The necessary containerers are:
* Prometheus
* Node-Exporter
* Grafana 
* Loki
* Promtail
* CRM
* CRM-DB
* CAdvisor

Some containers need to execute commands at startup (for example, read config files), so the command field is specified.

The diagram below shows how docker container infrastructure is configured: we can see that only 2 container are reachable by users via web and we can see how containers works in the environment.

<img width="358" height="304" alt="stackfull drawio" src="https://github.com/user-attachments/assets/124dc450-390d-43bf-8df4-4641980b26f2" />

# *Networks*

There are 3 networks declared with the aim of segmenting the infrastructure:
* Frontend (external)
* Backend (internal)
* Monitoring (internal network dedicated only to monitoring services)

Each container is connected only to the networks it needs. Web exposure is limited to the necessary services, and it is good practice to open only the firewall ports that are explicitly required.

<img width="792" height="223" alt="Copia di stackfull drawio (1)" src="https://github.com/user-attachments/assets/9e5789f7-1955-4958-9f7f-2d735e689468" />


# *Volumes*

Only two Docker volumes are used (crm and crm-db).
The other mounts are bind mounts, which map directories from the host system and are used for read-only access to host files.



