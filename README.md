# FTP-en-linux-amb-certificat
<h1> 1.</h1>

Instal·lem el pro ftpd.

![](https://i.imgur.com/UXlEPAM.png)

<h1> 2.</h1>

Comprovem que funciona fent un status.

![](https://i.imgur.com/uFj9LYj.png)

<h1> 3.</h1>

Descomentem el incluede en /etc/proftpd/proftpd.conf

![](https://i.imgur.com/IMJ7bNr.png)

<h1> 4.</h1>

Generem els certificats

![](https://i.imgur.com/PiqC4Mu.png)

<h1> 5.</h1>

Configurem el archiu de tls.conf en /etc/proftpd

![](https://i.imgur.com/5uN5y5f.png)

![](https://i.imgur.com/lXc84e4.png)

![](https://i.imgur.com/2KxoVdt.png)

<h1> 6.</h1>

Configurem el arxiu de module.conf en /etc/proftpd

![](https://i.imgur.com/CmJ9CwH.png)

<h1> 7.</h1>

Fem un sudo systemctl reload proftpd

<h1> 8.</h1>

Comprovem que funciona.

![](https://i.imgur.com/bd0PgKs.png)
