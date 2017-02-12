Copy nginx configuration from wiki:
```bash
curl https://raw.githubusercontent.com/wiki/scanf/lolsack.com/nginx-configuration.md | sed '$d' | sed "1d" | tee /etc/nginx/sites-enabled/lolsack.com 
```