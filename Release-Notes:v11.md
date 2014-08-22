v11 of cf-mysql-release was released on August 22nd, 2014. 

### Highlights

- Support added for syslog streaming; syslog consumer location is configurable. 
- Admin now manages instance capacity using only persistent disk allocated to mysql nodes; available instance capacity is determined dynamically based on a safe estimate of headroom for system requirements and reserved resources for provisioned instances.
- Catalog supports concurrent connection quotas being set per plan; when a concurrent connection quota is not set for a plan, a default is used.
- The hostname included in bind credentials by the broker is now configurable, supporting external DNS or load balancing across multiple HAProxy instances (horizontal scaling of HAProxy tier coming in a future release). Defaults to the internal IP of the current single HAProxy instance, or mysql node 0 when HAProxy is not deployed.
- Default stemcell is now Trusty go_agent 2682.
- Dashboard uses more limited permissions to determine whether a user currently has access to a service instance; the cloud_controller_service_permissions.read OAuth scope instead of cloud_controller.read.
- Replication is disabled during run of mysql_upgrade.sh, fixing a bug that could caused errors when the upgrade was replicated.
- mysql node 0 will attempt to rejoin an existing cluster before bootstrapping.
- Timestamps have been added to logs for Monit start processes.

### Manifest Changes

- Removed unused property `jobs.mysql.properties.persistent_disk`; the required property is `jobs.mysql.persistent_disk`.
- Added optional property `jobs.cf-mysql-broker.properties.max_user_connections_default`; defaults to 40.
- Added optional property `jobs.cf-mysql-broker.properties.services.[*].plans.[*].max_user_connections`; defaults to value of `max_user_connections_default`.

### Known Issues

- Data written to node 0 while mysql_upgrade is running and replication is disabled may not be replicated. Expected to be fixed with MariaDB Galera Cluster 10.0.13.
- While node 0 is in donor mode (syncing to a new or restored node), data may be written which not be replicated. Expected to be fixed with MariaDB Galera Cluster 10.0.13.