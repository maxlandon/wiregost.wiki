
MTLS Payloads are implants that communicate over encrypted TCP (Mutual TLS). They are the simplest modules/implants,
as they don't have many specific options

The only options "specific" options are LHost, LPort and Domains (completed as DomainsMTLS):

![Module-Info](./.pics/module-show.png)

Like all other implants, of course, they can use multiple MTLS Domain strings, so that failure to contact one of them
will result in a fallback to the next one.
