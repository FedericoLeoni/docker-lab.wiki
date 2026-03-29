In ```docker-compose.yml``` file are declared **8 containers, 3 networks and 2 volumes.**

# *Containers*

The containerers declared are:
* EspoCRM: main CRM application
* Mariadb: database used by the CRM
* Node-Exporter: exposes system data
* CAdvisor: exposes container data
* Prometheus: collects data from Node-Exporter and CAdvidor 
* Promtail: collects logs from system
* Loki: indexes logs collected by Promtail
* Grafana: visualizes system dashboards using Prometheus and Node-Exporter

Some containers need to execute commands at startup (for example, read config files), so the ``` command ``` field is specified.

The diagram below shows how container infrastructure is configured: we can see that only 2 container are reachable by users via web and we can see how the various stacks work.

<img width="528" height="454" alt="stackfull drawio (2)" src="https://github.com/user-attachments/assets/fbe0ce96-ff58-4dc5-8b7b-7cd53999315d" />


# *Networks*

There are _3 networks_ declared with the aim of segmenting the infrastructure:
* Frontend (external)
* Backend (internal)
* Monitoring (internal network dedicated only to monitoring services)

Each container is connected only to the networks it needs and web exposure is limited to the necessary services

<img width="792" height="223" alt="Copia di stackfull drawio (1)" src="https://github.com/user-attachments/assets/9e5789f7-1955-4958-9f7f-2d735e689468" />


# *Volumes*

Only _two Docker volumes_ are used (crm and crm-db).
The other mounts are bind mounts, which map directories from the host system and are used for read-only access to host files.



