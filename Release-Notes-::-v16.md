v16 was released on December 15th, 2014

## Highlights
- Recommended stemcell with shellshock patch: 2719.3 (ubuntu trusty go_agent)
- If upgrading from a previous final release, use bosh deploy --recreate to force recreation of HA proxy VMs
- Use Xtrabackup plugin for SST to allow writes during replication
- Plans can be configured as updateable by using the 'plan_updateable' field in the service catalog
- Haproxy can be scaled horizontally (default number of instances: 2)
- Fixed HAproxy compilation issue on Openstack https://github.com/cloudfoundry/cf-mysql-release/issues/34
- Regenerating a manifest with spiff will :
- - remove static resource pool sizes (Recommended)
- - set plan_updateable to true unless overridden by a stub
- - 'haproxy' job has been renamed to 'proxy'
- - - if upgrading from an existing deployment, requires bosh rename job haproxy proxy with the only change being to the job name prior to deploying the new release
- Mysql jdbcUrl (returned in VCAP_SERVICES on bind) format corrected
- Upgraded release to use ruby 2.1.5
- Quota Enforcer tolerates an unavailable Mysql database, tries to reconnect for 60 seconds before job starts to fail