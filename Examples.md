## Examples

## Storage stats & grow partition

* Before:
[![asciicast](https://asciinema.org/a/431551.svg)](https://asciinema.org/a/431551)
* After:
[![asciicast](https://asciinema.org/a/431553.svg)](https://asciinema.org/a/431553)

## ICS (Internet Connection Sharing)

[![asciicast](https://asciinema.org/a/431552.svg)](https://asciinema.org/a/431552)

* Note: You'll have to configure your host
Following is an example script:

```shell
echo 1 > /proc/sys/net/ipv4/ip_forward
iptables --table nat --append POSTROUTING --out-interface wlp4s0 -j MASQUERADE
iptables --append FORWARD --in-interface wlp4s0 -j ACCEPT
```
