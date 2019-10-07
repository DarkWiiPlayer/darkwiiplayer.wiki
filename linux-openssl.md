# OpenSSL Server and Client certificates
## CA
Create a private key

    openssl genrsa -aes256 -out ca.key 4096
    openssl req -new -x509 -key ca.key -out ca.pem -set_serial 0
## Certificates
    openssl genrsa -out ca.key 2048
    
Create a Certificate Signing Request with

    openssl req -new -key <cert>.key -out <cert>.csr

Then sign it with

    openssl x509 -req [-CAcreateserial] -CA ca.pem -CAkey ca.key -in <cert>.csr -out <cert>.pem

Note: Alternatively, `openssl req` can be called with `-x509` to generate a self-signed cert, which can then be signed with `openssl x509` without the `-req` parameter.

### Client Certificates

Most browsers want PKCS12 files, which can be generated with

    openssl pkcs12 -export -in <cert>.pem [-inkey <cert>.key] -out [cert].p12

## Utility
### Inspecting Files

use

    openssl <command> -in <file> -noout -text

to show the contents of some file

### Expiration

The option `-days n` can limit the validity of stuff

The options `-startdate` and `-enddate` can be used to print the start and end dates.

## Annotations

- Overall, `man openssl [command]` is a good resource given a certain degree of understanding. Together with the above examples, that should be enough to get stuff working.
- `openssl ca` is mostly useless for ad-hoc operations, as it's clearly built to work with a centralized configuration.