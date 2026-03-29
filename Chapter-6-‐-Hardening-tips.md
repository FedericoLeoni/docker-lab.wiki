Since this is a test lab, some best practices have been intentionally left out. However, they should be implemented to avoid issues in production:

* Open only the ports required for web access (3000 and 3005)
* Avoid using Docker images with the ``` latest ``` tag — always pin a specific version
* Do not use admin users for backup operations
* Create users with strong password for databases

