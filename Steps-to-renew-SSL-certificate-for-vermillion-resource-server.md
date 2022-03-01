Steps:

1) cd /etc/letsencrypt/live 

2) rm -r vermillion.datasetu.org 

3) certbot certonly --standalone --non-interactive --agree-tos -m email-Id -d vermillion.datasetu.org
   Description - The certbot generates LETSENCRYPT SSL certificates for the associated email-Id and domain for a period of three months.

4) cd vermillion.datasetu.org/

5) cat fullchain.pem privkey.pem > combined.pem
   Description - Ingestion of fullchain.pem and privkey.pem into one single combined.pem

6) openssl pkcs12 -export -passin pass:password -passout pass:password -in combined.pem -out cert.p12
   Description - conversion of combined.pem file to cert.p12

7) keytool -importkeystore -srckeystore cert.p12 -srcstoretype pkcs12 -destkeystore my-keystore.jks -storepass password -keypass password -noprompt -srcstorepass password 
   Description - conversion of cert.p12 to my-keystore.jks

8) mv my-keystore.jks ssl-keystore.jks 

9) cp ssl-keystore.jks /root/vermillion/api-server/certs/ssl/

10) rm combined.pem cert.p12  ssl-keystore.jks

11) docker restart vertx
 