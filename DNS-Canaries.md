
DNS Canaries are unique per-binary domains that are optionally inserted during the string obfuscation process. These domains are not actually 
used by the implant code and are deliberately _not obfuscated_ so that they show up if someone runs `strings` on the implant. If these domains 
are ever resolved (and you have a `dns` listener running) you'll get an alert telling which specific file was discovered by the blue team.

- To setup DNS domains, check [DNS C2](https://github.com/maxlandon/wiregost/wiki/DNS-C2)
- To manage DNS Canaries, check [Canaries](https://github.com/maxlandon/wiregost/wiki/Canaries-Commands)
- To use/set DNS Canaries, check [Payload Modules](https://github.com/maxlandon/wiregost/wiki/Payload-Modules)

### Ubuntu

__NOTE:__ On recent versions of Ubuntu, you may need to disable the piece of shit that is `systemd-resolved` as this binds to your local 
UDP:53 and fucks up everything about how DNS is supposed to work. To use a sane DNS configuration run the following commands as root 
because `resolved` probably broke `sudo` too:

```bash
systemctl disable systemd-resolved.service
systemctl stop systemd-resolved
rm -f /etc/resolv.conf
vim /etc/resolv.conf
```

Add a normal `resolv.conf`:

```
nameserver 1.1.1.1
nameserver 8.8.8.8
```
