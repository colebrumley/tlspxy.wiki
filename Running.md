## Services

System services are available for [systemd](https://github.com/colebrumley/tlspxy/blob/master/contrib/tlspxy%40.service) and [sysv](https://github.com/colebrumley/tlspxy/blob/master/contrib/init.service) in the `contrib/` folder.

Both services attempt to source environment files at `/etc/default/tlspxy` (for Debian variants) and `/etc/sysconfig/tlspxy` (for RHEL variants). Additionally, the systemd unit is a [template](https://fedoramagazine.org/systemd-template-unit-files/) and loads configuration at `/etc/default/tlspxy-%i` or `/etc/sysconfig/tlspxy-%i` as well.

## Actual Experience

I've been running `tlspxy` with LetsEncrypt certs in front of a few personal websites since May 2016. While certainly not _any_ kind of load or security test, FWIW it has stayed up, handled some requests, and rotated it's LetsEncrypt certs properly all that time.