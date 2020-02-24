
DNS Payloads are implant that communicate over DNS. 

Options for DNS implants are the following:

![DNS-Payloads](./.pics/dns-payloads.png)

Of the options above, the following ones are DNS specific:

#### Listener

* DomainsDNSListener    - (Displayed as Parent Domains) DNS domains that the listener will listen from. See [DNS C2](https://github.com/maxlandon/wiregost/wiki/DNS-C2) for more details on DNS setup.
* DisableCanaries       - Disable Canary detection for this listener (will then just handle C2 communications with implants)

#### Implant

* Domains       - (Displayed as DomainsDNS) DNS Domain strings that the implant will try to callback (comma-separated)
