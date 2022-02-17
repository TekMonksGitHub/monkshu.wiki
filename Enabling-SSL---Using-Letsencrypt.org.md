On Linux servers running `sudo [monkshu]/secure.sh` may be sufficient to carry out all the steps needed to SSL enable the server via Letsencrypt, assuming the hostname is set up correctly to the fully qualified domain name on the system. If that fails, the manual steps to achieve the same are as follows.

1. Get the SSL certificate from [Letsencrypt.org](https://letsencrypt.org) using [Certbot](https://certbot.eff.org/) . Chose my website is running "None of the above" on "[Whatever your OS is]". The direct link for Ubuntu instructions is `https://certbot.eff.org/lets-encrypt/ubuntufocal-other.html`. Follow the instructions to receive and install the SSL certificate on the server.

2. Once installed the certs will be in `/etc/letsencrypt/live/[domain]/`. Where `[domain]` is your chosen domain, to host the application.

3. Modify and add the scripts `[monkshu]/preLetsEncrypt.sh` and `[monkshu]/postLetsEncrypt.sh` from Monkshu's root directory to `/etc/letsencrypt/renewal-hooks/pre` and `/etc/letsencrypt/renewal-hooks/post`, respectively. These ensure that Monshu picks up the renewed certificates properly.

4. Setup a cron job to auto-renew the SSL certificate using certbot. Open crontab for editing via `crontab -e` and then add this entry to run certbot renewal everyday - `0 3 * * * /usr/bin/certbot renew`.

5. Make the certificate readable by all using - `chmod 0755 /etc/letsencrypt/{live,archive}`

6. Modify the HTTP server to listen on 443 and setup the pfx file in `[monkshu_path]/frontend/server/conf/httpd.conf` in frontend to match below.
```
"port": 443,
"ssl": true,
"sslKeyFile":"/etc/letsencrypt/live/[your domain]/privkey.pem",
"sslCertFile":"/etc/letsencrypt/live/[your domain]/fullchain.pem",
```

7. Modify the API server for HTTPS and setup the pfx file in `[monkshu_path]/backend/server/conf/httpd.conf` in backend to match below. There is no need to change the standard backend API port. 
```
"ssl": true,
"sslKeyFile":"/etc/letsencrypt/live/[your domain]/privkey.pem",
"sslCertFile":"/etc/letsencrypt/live/[your domain]/fullchain.pem",
```

8. If needed setup a second Monkshu (frontend only) instance with a redirect from HTTP to HTTPS.

9. Ensure the backend and frontend URLs coded into the application match the domain and HTTPS.

10. Restart the server, usually via `sudo systemctl restart monkshu`.

12. Test by opening a web browser URL to your application - `https://[domain]/`.