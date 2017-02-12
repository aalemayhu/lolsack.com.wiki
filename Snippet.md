Copy nginx configuration from wiki:
```bash
conf_url="https://raw.githubusercontent.com/wiki/scanf/lolsack.com/nginx-configuration.md"
curl $conf_url | sed '$d' | sed "1d" | tee /etc/nginx/sites-enabled/lolsack.com 
```