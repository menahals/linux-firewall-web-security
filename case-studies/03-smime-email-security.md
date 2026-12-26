# Certificate-Based Email Security (S/MIME)

## Objective

Use public key infrastructure to protect email authenticity, integrity and confidentiality, and validate trusted digital signatures and encrypted communications between two participants.

## Implementation

1. Generated individual 2048-bit RSA key pairs and certificate signing requests using OpenSSL.
2. Established a shared local certificate authority and issued X.509 certificates for the participants. Only CSRs and public certificates were exchanged; private keys remained with their owners.
3. Verified certificate chains and compared SHA-256 fingerprints of the shared CA certificate before trusting it.
4. Imported password-protected personal PKCS#12 bundles and the shared CA certificate into Thunderbird.
5. Configured personal signing/encryption certificates and exchanged public certificates for secure email.
6. Tested digitally signed email, encrypted email, and an encrypted and digitally signed reply.

## Validation

| Test | Observed outcome | Security property |
| --- | --- | --- |
| Certificate verification | OpenSSL reported successful verification against the shared CA | Certificate trust |
| CA fingerprint comparison | Both participants observed matching SHA-256 fingerprints | CA authenticity check |
| Signed email and reply | Thunderbird verified both signatures | Sender authentication and message integrity |
| Encrypted email | Intended recipient decrypted the message | Confidentiality |
| Encrypted and digitally signed reply | Recipient decrypted the message and verified its signature | Confidentiality, authentication and integrity |

## Evidence

![CA trusted for identifying mail users in Thunderbird](../evidence/10-smime-ca-trust.png)

The original correspondence and personal certificate screenshots are not published to protect the other participants identity and private communication. The results above are summarized from the original project report. The screenshot shows the CA trust configuration.

## Security application

This workflow demonstrates certificate lifecycle management, private-key protection, secure trust establishment and cryptographic protection of business communications. Signing uses a sender's private key and is verified with the sender's public certificate; encrypting for a recipient protects the message's symmetric encryption key using the recipient's public key.

[Certificate workflow](../configuration/smime-workflow.md) · [Project overview](../README.md)
