The infrastructure includes a log collection pipeline that allows system and container logs to be centralized, indexed and visualized.

The log stack is composed of three main services:

* Promtail
* Loki
* Grafana

The diagram below shows how the stack works:

<img width="234" height="560" alt="logstackfinale drawio (2)" src="https://github.com/user-attachments/assets/f5a98ede-0ac3-423c-aa95-0bc70c2ff0d8" />



# *Promtail*

Promtail is the log collector.
It reads log files from Docker and sends them to Loki.

In this project Promtail collects logs only from /var/lib/docker/containers. If you want collect logs from other machines in your network, you can add their IP address in the field "targets"

You can also collect system logs or SSH logs (useful for alerting about brute force attacks) adding the respective log path.


Promtail attaches labels to the logs (such as container name or job type) so they can be filtered and queried later.

<img width="408" height="253****" alt="Screenshot 2026-03-12 162110" src="https://github.com/user-attachments/assets/2d609bbe-86fb-4cce-bf10-4eeb8f28500d" />



# *Loki*

Loki is the log aggregation and indexing service.

It receives logs from Promtail and stores them in a structured way, allowing them to be queried.
Unlike traditional log systems, Loki does not fully index log content but instead indexes metadata labels, which makes it lightweight and efficient.

Loki acts as the central log storage for the infrastructure. As shown below, is important to set a retention to save disk space.

<img width="285" height="379" alt="Screenshot 2026-03-12 163259" src="https://github.com/user-attachments/assets/f010dfa1-608e-48e4-b069-f5b3b17d4734" />

# *Grafana*

Grafana is used to visualize and query logs stored in Loki. Through Grafana it is possible to:

* filter logs by labels (container, job, etc.)

* correlate logs with metrics collected by Prometheus

* create dashboards for troubleshooting and monitoring

This allows both metrics and logs to be analyzed in a single interface.

For example, the image below shows how many errors each container has made in the last 5 minutes.

<img width="638" height="387" alt="Screenshot 2026-03-12 165114" src="https://github.com/user-attachments/assets/b42cc62a-ad51-4709-bbbd-1fbba40b12ea" />

