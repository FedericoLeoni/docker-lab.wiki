This infrastructure includes a metrics and monitoring stack designed to collect system and container performance data.

The stack is composed of Node Exporter, cAdvisor, Prometheus, and Grafana, each with a specific role in the monitoring pipeline.

The stack logic is simple:

Prometheus collects data from Node-Exporter (system metrics) and CAdvisor (container data)

# *Prometheus*

The services from which prometheus collects data and the frequency of collection are defined in the prometheus.yml file:
* scrape_interval: defines the frequency of the data collection
* scrape_config: defines the services that collects the metrics
* rule_files: defines the file yml where are declared the alerts.

<img width="50%" height="50%" alt="Screenshot 2026-03-12 220144" src="https://github.com/user-attachments/assets/4d44b81b-1538-405f-a747-a657186b0d96" />

In the alert section of Prometheus web interface, you can see the alerts declared in alerts.yml

Is not a good idea expose the prometheus via web interface because it doesn't have autentication and allows strong queries in our system.

You can see anyway alerts collects by Prometheus in Grafana:

<img width="951" height="429" alt="Screenshot 2026-03-11 210609" src="https://github.com/user-attachments/assets/bdde9f40-7a19-44d7-b523-2da72fefb0bf" />


# *Node-Exporter*

Node Exporter exposes host-level metrics to Prometheus.

These metrics include:

* CPU usage

* Memory utilization

* Disk usage

* Network activity

* System load

Node Exporter runs as a container and collects metrics directly from the host system.

# *CAdvisor*


cAdvisor provides container-level metrics.

It exposes detailed statistics about Docker containers such as:

* container CPU usage

* container memory consumption

* network traffic

* filesystem usage

cAdvisor reads information directly from Docker and the host filesystem through mounted directories.
Grafana

# *Grafana*

Grafana is used to visualize metrics collected by Prometheus.

It connects to Prometheus as data source and displays metrics through dashboards and alerts.

<img width="566" height="370" alt="Screenshot 2026-03-13 112404" src="https://github.com/user-attachments/assets/9fe1725a-7a97-4559-8d6a-4205090049a8" />

If you use Node-exporter - Prometheus - Grafana stack, you can import a preconfigured dashboard called "Node Exporter Full", insering only his ID (1860)

(https://grafana.com/grafana/dashboards/12486-node-exporter-full/)

<img width="380" height="351" alt="Screenshot 2026-03-13 112958" src="https://github.com/user-attachments/assets/34713473-ba1a-4a95-9348-375cd4f81a73" />

This is a preview of this dashboard in my environment:

<img width="792" height="345" alt="Screenshot 2026-03-13 113424" src="https://github.com/user-attachments/assets/bbc021df-8cc6-43b1-bcf9-65f92ca083c4" />


# *Conclusions*

I think a customer is satisfied with the control they can have of their infrastructure through grafana, avoiding spending a lot of money.