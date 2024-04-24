# Welcome to the HomeProWS wiki!

## Generating the SSL certificates
The webserver uses SSL encryption, you will need a certificate and private key file. The path to where these files are need to be updated to point to the files.  The following instructions are for self-signed certificates which are not trusted so generally web browsers will warn.  In home assistant Rest platform, you will need to set `verify_ssl: false` otherwise it will error and the sensor won't get created.

Open a terminal on your Linux system.
Run the following command to generate a private key file (private_key.key):

`openssl genrsa -out private_key.key 2048`

This command generates a 2048-bit RSA private key and saves it to a file named private_key.key.

Run the following command to generate a certificate signing request (CSR) file (certificate.csr):

`openssl req -new -key private_key.key -out certificate.csr -subj "/CN=localhost"`

This command creates a CSR using the private key generated in step 2 and saves it to a file named certificate.csr. Replace localhost with your domain name if you have one.

Finally, run the following command to generate a self-signed SSL certificate file (certificate.crt):

`openssl x509 -req -days 365 -in certificate.csr -signkey private_key.key -out certificate.crt`

This command creates a self-signed certificate valid for 365 days using the CSR generated in step 3 and signs it with the private key generated in step 2. The resulting certificate is saved to a file named certificate.crt.

After running these commands, you will have a self-signed SSL certificate (certificate.crt) and private key (private_key.key) generated in your current directory. You can then use these files for SSL/TLS encryption in your web server or any other application that requires SSL certificates.
