---
created: "2027-01-01T23:22:11Z"
modified: "2027-01-01T23:22:11Z"
---
**fingerprint** (/ˈfɪŋɡərprɪnt/) in technology is a distinctive representation of data or a set of characteristics used to identify something. The figurative sense comes from the identifying pattern of a human fingerprint. [Collins Dictionary, “fingerprint”](https://www.collinsdictionary.com/dictionary/english/fingerprint)

- **File fingerprint:** a hash derived from a file's contents, used to identify the file or detect changes. [NIST, “Digital Fingerprint”](https://csrc.nist.gov/glossary/term/Digital_Fingerprint).
- **Certificate or public key fingerprint:** a hash of a certificate or key, used to check that it matches an expected identity. [NIST, “Fingerprint”](https://csrc.nist.gov/glossary/term/fingerprint); [OpenSSL, “openssl-x509”](https://docs.openssl.org/master/man1/openssl-x509/).
- **Browser fingerprint:** a combination of observable browser and device characteristics, such as screen size, fonts, and graphics capabilities, used to distinguish or recognize a browser or device. [W3C, *Mitigating Browser Fingerprinting in Web Specifications*](https://www.w3.org/TR/fingerprinting-guidance/).

A fingerprint is not necessarily guaranteed to be unique: a browser fingerprint can change or be shared by multiple devices, and hash collisions are theoretically possible.

## Examples

GitHub explains how to establish that a remote SSH server is the expected one:

> Public key fingerprints can be used to validate a connection to a remote server.

[GitHub Docs, GitHub's SSH key fingerprints](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints).
