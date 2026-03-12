This infrastructure includes a metrics monitoring stack designed to collect system and container performance data.

The stack is composed of Node Exporter, cAdvisor, Prometheus, and Grafana, each with a specific role in the monitoring pipeline.

The stack logic is simple:

Prometheus collects data from Node-Exporter (system metrics) and CAdvisor (container data)

# *Prometheus*

The services from which prometheus collects data and frequency are defined in the prometheus.yml file:
* scrape_interval: defines the frequency of the data collection
* scrape_config: defines the services that collects the metrics
* rule_files: defines the file yml where are declared the alerts.

<img width="50%" height="50%" alt="Screenshot 2026-03-12 220144" src="https://github.com/user-attachments/assets/4d44b81b-1538-405f-a747-a657186b0d96" />

In the alert section of Prometheus web interface, you can see the alerts declared in alerts.yml

If i try to sto a docker container, an alert compair in this interface:



# *Node Exporter*

Node Exporter exposes host-level metrics to Prometheus.

These metrics include:

* CPU usage

* Memory utilization

* Disk usage

* Network activity

* System load

Node Exporter runs as a container and collects metrics directly from the host system.
