# S/MIME certificate workflow

The project used OpenSSL and Thunderbird to establish a local certificate authority, issue participant certificates and test secure email. The following commands are reference examples of the key and certificate operations documented in the lab. Filenames and email identities are placeholders; actual certificate material is intentionally excluded.

## 1. Generate a participant key and CSR

```bash
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out participant.key
openssl req -new -key participant.key -out participant.csr
openssl req -in participant.csr -noout -verify
```

Keep the private key local and share only the CSR with the CA operator. The shared CA issued certificates for the two participants.

## 2. Verify the issued certificate and CA fingerprint

```bash
openssl verify -CAfile lab-ca.crt participant.crt
openssl x509 -in lab-ca.crt -noout -fingerprint -sha256
```

Compare the CA fingerprint through a trusted channel before importing the CA certificate.

## 3. Prepare a private, password-protected import bundle

```bash
openssl pkcs12 -export -inkey participant.key -in participant.crt \
  -certfile lab-ca.crt -out participant.p12
```

Import the personal bundle in Thunderbird; trust the lab CA for identifying mail users and import the peer's public certificate. Select the personal certificate for S/MIME signing and encryption.

## 4. Validate communication

- Send a signed message and verify its signature on the receiving side.
- Send an encrypted message and confirm that the intended recipient can decrypt it.
- Send an encrypted, digitally signed reply and verify both security properties.

Never commit private keys or PKCS#12 bundles, passwords, private communications or certificate artifacts containing personal identifiers.

[Secure email case study](../case-studies/03-smime-email-security.md)
