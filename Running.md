## Services

System services are available for [systemd](https://github.com/colebrumley/tlspxy/blob/master/contrib/tlspxy%40.service) and [sysv](https://github.com/colebrumley/tlspxy/blob/master/contrib/init.service) in the `contrib/` folder.

Both services attempt to source environment files at `/etc/default/tlspxy` (for Debian variants) and `/etc/sysconfig/tlspxy` (for RHEL variants). Additionally, the systemd unit is a [template](https://fedoramagazine.org/systemd-template-unit-files/) and loads configuration at `/etc/default/tlspxy-%i` or `/etc/sysconfig/tlspxy-%i` as well.