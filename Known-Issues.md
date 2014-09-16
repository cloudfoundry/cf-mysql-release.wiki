## Resolved in v12

- Data written to node 0 while mysql_upgrade is running and replication is disabled may not be replicated. Expected to be fixed with MariaDB Galera Cluster 10.0.13.
- While node 0 is in donor mode (syncing to a new or restored node), data may be written which not be replicated. Expected to be fixed with MariaDB Galera Cluster 10.0.13.