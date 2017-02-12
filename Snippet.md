Copy nginx configuration from wiki:
```bash
base_url="raw.githubusercontent.com"
conf_url="https://$base_url/wiki/scanf/lolsack.com/nginx-configuration.md"
curl $conf_url | sed '$d' | sed "1d" | tee /etc/nginx/sites-enabled/lolsack.com

ln -s /etc/nginx/sites-enabled/lolsack.com /etc/nginx/sites-available/lolsack.com
systemctl restart nginx
```