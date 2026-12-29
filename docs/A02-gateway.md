# homelab : A02 - Groq and Gemini's API gateway (plus LiteLLM)
Date: 29 November 2026

## Description
I use Claude Code CLI for building projects, and I use LiteLLM to call various models (offered by Google, Nvidia etc) and parse responses. 
It is a shame that [Google AI Studio](https://aistudio.google.com) and [Groq](https://groq.com/) AI models are not directly accessible from Hong Kong, but we can route requests through droplets in supported regions.

## Plan

### A. LiteLLM
1. Install with proxy extras (for example uv tool install 'litellm[proxy]')
2. Create a litellm_config.yaml file in a safe/permanent place. Below shows a rough format of the yaml file. Should be treated as reference rather than completely configured. 
```
model_list:
  - model_name: gemini-3.6-flash         # display name
    litellm_params:         # litellm_params may vary between different models, check official guides
      model: gemini/gemini-3.6-flash        # reference name defined by provider
      api_base: <API BASE CREATED USING DROPLET>
      api_key: <GOOGLE AI STUDIO API KEY>       # generated in Google AI Studio
      drop_params: true
      extra_headers:
        X-Relay-Key: <DROPLET RELAY KEY>         # key for droplet's API base to prevent unauthorised access
    model_info:
      max_input_tokens: 1000000
      max_output_tokens: 65536
      max_tokens: 65536

litellm_settings:
  drop_params: true
  cache: true
  cache_params:
    type: local

general_settings:
  master_key: <LITELLM MASTER KEY>

router_settings:
  num_retries: 2
  fallbacks:
    - {"gemini-3.6-flash": ["gemini-3.5-flash-lite", "gemini-3.1-pro-preview"]}         # alternative AI models when the selected model is unreachable
```
We can setup the `<LITELLM MASTER KEY>` using bash:
```
echo "sk-$(openssl rand -hex 32)"
export LITELLM_MASTER_KEY="sk-<your-generated-hex>"
```

3. Start LiteLLM using
```
start "LiteLLM Proxy" powershell -NoExit -Command "litellm --config <path-to-litellm-config-yaml> --host 127.0.0.1 --port <SELECTED PORT>"
```


### B. Claude CLI
Find your **.claude** folder and modify the env so that traffic is routed through LiteLLM server.
```
  "env": {
    "ANTHROPIC_BASE_URL": "http://localhost:<SELECTED PORT>",
    "ANTHROPIC_AUTH_TOKEN": <LITELLM MASTER KEY>,
    "ANTHROPIC_API_KEY": "",
    "ANTHROPIC_MODEL": "gemini-3.8-flash[1m]",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "gemini-4-carbon[1m]",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "gemini-3.8-flash[1m]",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "gemini-3.8-flash[1m]",
    "CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY": "1",
    "CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC": "1",
    "MAX_THINKING_TOKENS": "1024",
    "CLAUDE_AUTOCOMPACT_PCT_OVERRIDE": "85",
    "CLAUDE_CODE_AUTO_COMPACT_WINDOW": "400000"
  }
```

### C. Serverside API gateway for Groq and Google AI Studio (Gemini)
1. I created another hash `<DROPLET RELAY KEY>` using bash, then created a new folder in nginx folder and set owner permissions.
```
echo "$(openssl rand -hex 24)"
sudo mkdir -p /etc/nginx/secrets
sudo chown root:root /etc/nginx/secrets
sudo chmod 700 /etc/nginx/secrets       # root list/enter
```
`relay_key.map` does basic comparison:
```
map $http_x_relay_key $relay_key_ok {
    default 0;
    "<new-48-char-hex-key>" 1;
}
```
This file should only be accessible by root account, since it contains credentials.
```
sudo chown root:root /etc/nginx/secrets/relay_key.map
sudo chmod 600 /etc/nginx/secrets/relay_key.map     # root read/write
```
2. Include `include /etc/nginx/secrets/relay_key.map;` inside the `http { ... }` block of `/etc/nginx/nginx.conf` so `$relay_key_ok` exists.

3. I created a file named `<SUBDOMAIN + ROOT DOMAIN>` (e.g. cloud.example.com) in subdirectory `/etc/nginx/sites-available`. Nginx follows this guide when `<SUBDOMAIN + ROOT DOMAIN>` is deployed.

Only the Groq blcok is shown for simplicity.
```
server {
    listen 80;
    server_name <SUBDOMAIN + ROOT DOMAIN>;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name <SUBDOMAIN + ROOT DOMAIN>;

    ssl_certificate /etc/ssl/cloudflare/<blank>.pem;        # optional
    ssl_certificate_key /etc/ssl/cloudflare/<blank>.key;        # optional

    access_log /var/log/nginx/ai_gateway_access.log;

    location /openai/v1/ {
        if ($relay_key_ok = 0) {        # using relay_key.map function defined in step 1
            return 403;
        }

        proxy_pass https://api.groq.com/openai/v1/;        # Groq API endpoint
        proxy_ssl_server_name on;
        proxy_ssl_name api.groq.com;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_set_header X-Relay-Key "";
        proxy_buffering off;
        proxy_cache off;
        chunked_transfer_encoding on;
        proxy_read_timeout 300s;
    }
}
```

4. Create a symbolic link (i.e. shortcut) in `/etc/nginx/sites-enabled`. These are the sites that are ultimately deployed.
```
sudo ln -s /etc/nginx/sites-available/<SUBDOMAIN + ROOT DOMAIN> /etc/nginx/sites-enabled/
```

5. Deploy! Always redeploy nginx to put the changes into effect. 
```
sudo nginx -t && sudo systemctl reload nginx
```


## Conclusion
It is my first time building with nginx, and I feel good about this. I also understand more about permissions, and how nginx determine which sites or endpoints to actually host out of all the available templates.