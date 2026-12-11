# 1. Document to sign
```bash
echo "Hello world !" > hello.txt
```
# 2. Sign CMS using OpenSSL (assume cert + key already exist)

2.1 Requirements
- Certificate must include:
  - Digital Signature key usage
  - Email Protection EKU (recommended for CMS/S/MIME compatibility)
- Certificate chain should be available for verification (CA/intermediate if needed)

2.2 Create CMS signature (attached content)
```bash
openssl cms -sign   -in hello.txt   -signer cms-sig.pem   -inkey private.pem   -out hello.cms   -outform PEM   -nodetach
```
# 3. Verify signature
```bash
openssl cms -verify   -in hello.cms   -inform PEM   -content hello.txt   -CAfile cert.pem
```
# 4. Check CMS structure
```bash
openssl cms -cmsout -print   -in hello.cms   -inform PEM
```
# 5. Extract certificates from CMS
```bash
openssl cms -in hello.cms   -inform PEM   -noout   -certsout certs.pem
```

# 6. Encrypt data with CMS

6.1 Requirements
- The recipient's certificate must be available; CMS uses its public key to encrypt the data.
- The recipient needs the matching private key to decrypt it.

6.2 Encrypt the document
```bash
openssl cms -encrypt   -in hello.txt   -out hello-encrypted.cms   -outform PEM   -aes-256-cbc   recipient-cert.pem
```

6.3 Decrypt the document
```bash
openssl cms -decrypt   -in hello-encrypted.cms   -inform PEM   -recip recipient-cert.pem   -inkey recipient-key.pem   -out hello-decrypted.txt
```

6.4 Check the decrypted content
```bash
cmp hello.txt hello-decrypted.txt
```

6.5 Inspect the encrypted CMS structure without decrypting
```bash
openssl cms -cmsout -print   -in hello-encrypted.cms   -inform PEM
```
