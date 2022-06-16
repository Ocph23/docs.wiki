- add new domain in cpanel
  
- Login To Vps
  * ssh user@ip -p 22

- Create domain name
  * edit : /etc/hosts
  * add : ip hostname
  * exp : 000.000.00.000 domain1.domain.com

- Add Site Virtual

`<VirtualHost *:*>
    RequestHeader set "X-Forwarded-Proto" expr=%{REQUEST_SCHEME}
</VirtualHost>

<VirtualHost *:80>
            ProxyPreserveHost On
            ProxyPass / http://localhost:5010/
            ProxyPassReverse / http://localhost:5010/
            ServerAlias www.mphafish.ocphapp.tech
            ServerName mphafish.ocphapp.tech
            ErrorLog ${APACHE_LOG_DIR}mphafish-error.log
            CustomLog ${APACHE_LOG_DIR}mphafish-access.log common
        RewriteEngine on
        RewriteCond %{SERVER_NAME} =mphafish.ocphapp.tech [OR]
        RewriteCond %{SERVER_NAME} =www.mphafish.ocphapp.tech
        RewriteRule ^ https://%{SERVER_NAME}%{REQUEST_URI} [END,NE,R=permanent]
</VirtualHost>
`


