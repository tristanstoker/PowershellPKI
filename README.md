# Powershell Script for Using Vault PKI Secrets Engine on Windows

Download the latest bouncycastle dll and place it in the same directory as the script. Once configured this script will perform the following:

- Uses LDAP Auth Method 
- Retrieves a pem bundle from your PKI Secrets Engine
- Separates the certificate and key files, passwords the key file (Windows Certificate Store requires this)
- Bouncy Castle converts the files to pkcs8 format
- Imports the files into the Windows Certificate Store
