# Configure ssl for homeassistant

1. Register [Duck DNS](https://www.duckdns.org/) account.
2. Install Duckdns addon and configure it:

    ```yml
    domains:
    - my.duckdns.org
    token: ****** # <-- token from duckdns.org
    aliases: []
    lets_encrypt:
      accept_terms: true
      algo: secp384r1
      certfile: fullchain.pem
      keyfile: privkey.pem
    seconds: 300
    ```
    Duck DNS addon manages lets encrypt certificate and creates `ssl` folder with fullchain.pem and privkey.pem

3. Install NGINX addon 

    ```yaml
    domain: my.duckdns.org
    hsts: max-age=31536000; includeSubDomains
    certfile: fullchain.pem
    keyfile: privkey.pem
    cloudflare: false
    customize:
      active: false
      default: nginx_proxy_default*.conf
      servers: nginx_proxy/*.conf
    real_ip_from: []
    ```

4. In configuration.yaml add: 

    ```yaml
    http:
    use_x_forwarded_for: true
    trusted_proxies:
      - 172.30.33.0/24 
    ```

5. In your router set port forwarding external 443 to local.homeassistant:443

6. Restart homeassistant.