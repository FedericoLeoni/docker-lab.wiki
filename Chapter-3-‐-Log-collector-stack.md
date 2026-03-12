The infrastructure includes a log collection pipeline that allows system and container logs to be centralized, indexed and visualized.

The log stack is composed of three main services:

# **Promtail**

Promtail is the log collector.
It reads log files from Docker and sends them to Loki.

In this project Promtail collects logs from /var/lib/docker/containers.

You can also collect system logs or SSH logs (useful for alerting about brute force attacks) adding the respective log path.


Promtail attaches labels to the logs (such as container name or job type) so they can be filtered and queried later.

<img width="500" height="350" alt="Screenshot 2026-03-12 162110" src="https://github.com/user-attachments/assets/98dad608-5f05-41bd-ad1a-d2fa4f921f83" />
# # # # # ![alt](url)![alt](url)

# *Loki*

Loki is the log aggregation and indexing service.

It receives logs from Promtail and stores them in a structured way, allowing them to be queried.
Unlike traditional log systems, Loki does not fully index log content but instead indexes metadata labels, which makes it lightweight and efficient.

Loki acts as the central log storage for the infrastructure.

