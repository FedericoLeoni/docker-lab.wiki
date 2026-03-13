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

It connects to Prometheus as a data source and displays metrics through dashboards.

