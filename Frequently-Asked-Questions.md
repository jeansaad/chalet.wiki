###  What can I do if my certificate expires or I have a certificate problem?
   You will want to delete your existing certificates and restart chalet:
```bash
chalet stop
rm ~/.chalet/cert.pem ~/.chalet/key.pem
chalet start
```# 
