
c# MagicDNs con Tailscale y cerrificados HTTPS

Obejetivo: pasar de entrer a mi web por tailscale 100.x.x.x a http://NOMBRE-SERVIDOR-WEB

## Instrucciones

* MagicDNS

1) Ver nombre Servidor desde Tailscale

2) Activar MagicDNS

	https://login.tailscale.com/admin/dns

- Activarlo


3) probarlo

	http://NOMBRE-SERVIDOR

* Certificados https

1) Activar cerrificados https desde Tailscale. en la web de srriba

2) Generar vertificsdo en el servidor web

	sudo tailscale cert NOMBRE-SERVIDOR.TAILNAME.ts.net

(Genera cerificsdos para NOMBRE-SERVIDOR.TAILNAME.ts.net)

3) Configurar certificados en Apache

editar el archivo
	sudo nano /etc/apache2/sites-available/WEB.conf

Esto genera dos archivos

	ubuntu-server.crt
	ubuntu-server.key

normalmente en: /var/lib/tailscale/certs/
copia el .cert a a: /etc/ssl/certs y el .key a /etc/ssl/private , porque asi no hay lios de permisos
dentro

<VirtualHost *:443>
    ServerName NOMBRE-SERVIDOR.TAILNAME.ts.net

    SSLEngine on
    SSLCertificateFile /etc/ssl/certs/ubuntu-server.crt
    SSLCertificateKeyFile /etc/ssl/private/ubuntu-server.key

    DocumentRoot /var/www/WEB/html

    <Directory /var/www/WEB/html>
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>

* Cambia en VirtualHost: *80:
En vez de Document root, pon: Redirect Permanent / https://NOMBRE-SERVIDOR.TAILNAME.ts.net

4) Activar SSL y el sitio

primero: sudo a2enmod ssl
(habilitar modulo ssl)

probar si va bien:
sudo apache2ctl configtest

sudo a2ensite web.conf
sudo systemctl reload apache2

sudo a2ensite ubuntu-server-ssl.conf
sudo systemctl reload apache2
--

## Uso

- Http simple
	http://NOMBRE-SERVIDOR
- https automatico
	https://NOMBRE-SERVIDOR.TAILNAME.ts.net


