- add new domain in cpanel
  
- Login To Vps
  * ssh user@ip -p 22

- Create domain name
  * edit : /etc/hosts
  * add : ip hostname
  * exp : 000.000.00.000 domain1.domain.com

- Add Site Virtual
``
***

nano /etc/apache2/sites-available/aps.conf
/etc/apache2/sites-available
<VirtualHost *:*>
    RequestHeader set "X-Forwarded-Proto" expr=%{REQUEST_SCHEME}
</VirtualHost>

<VirtualHost *:80>
    RewriteEngine On
    RewriteCond %{HTTPS} !=on
    RewriteRule ^/?(.*) https://%{SERVER_NAME}/$1 [R,L]
</VirtualHost>

<VirtualHost *:443>
    ProxyPreserveHost On
    ProxyPass / http://localhost:5000/
    ProxyPassReverse / http://localhost:5000/
    ErrorLog /var/log/apache2/hellomvc-error.log
    CustomLog /var/log/apache2/hellomvc-access.log common
    SSLEngine on
    SSLProtocol all -SSLv2
    SSLCipherSuite ALL:!ADH:!EXPORT:!SSLv2:!RC4+RSA:+HIGH:+MEDIUM:!LOW:!RC4
    SSLCertificateFile /etc/ssl/private/aps.crt
    SSLCertificateKeyFile /etc/ssl/private/aps.key
</VirtualHost>
``

//Enable
sudo systemctl enable kestrel-aps.service
sudo journalctl -fu kestrel-aps.service

- github action
Get ssh key private from /.ssh


- SSL
* use Let's Encript (Cerboot)




