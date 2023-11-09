

- [Setting up Gordon’s Backend](#setting-up-gordons-backend)
  - [Setting up Traefik](#setting-up-traefik)
    - [Create a network](#create-a-network)
    - [Create a docker-compose.yml](#create-a-docker-composeyml)
    - [Configuration Files](#configuration-files)
  - [Setting up Gordon](#setting-up-gordon)
    - [Create a docker-compose.yml](#create-a-docker-composeyml-1)
    - [Configuration Files](#configuration-files-1)
  - [First start](#first-start)
    - [First-Time Authentication](#first-time-authentication)

<aside>
⚠️ This is the first draft of the wiki with the bare minimum to get you started with Gordon

</aside>

# Setting up Gordon’s Backend
# Setting up Traefik

## Create a network

The first step is to create a persistent network that will remain available even if Traefik goes down.

In this example, I'm using Podman, but the commands are the same for Docker.

```bash
podman network create traefik
```

To confirm creation, use the **`podman network ps`** command:

```bash
podman network ps

NETWORK ID    NAME            VERSION     PLUGINS
2f159bab938a  podman          0.4.0       bridge,portmap,firewall,tuning
838bd7f810a0  traefik         0.4.0       bridge,portmap,firewall,tuning,dnsname
```

Now, let's proceed with Traefik's installation and configuration.

```bash
podman pull traefik:latest
```

## Create a docker-compose.yml

Below is a basic configuration for Traefik:

```bash
services:
  traefik:
    image: traefik:latest
    container_name: traefik
		restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - /run/user/1000/podman/podman.sock:/var/run/docker.sock 
      - ./acme.json:/acme.json 
      - ./traefik.yml:/etc/traefik/traefik.yml
    networks:
      - traefik

networks:
  traefik:
    external: true
```

<aside>
💡 If you're using Docker your host container engine's socket is most likely `/var/run/docker.sock`. For Podman in rootless mode, you'll need to locate your user ID with `id -u`.

</aside>

## ****Configuration Files****

Traefik uses `traefik.yml` for configuration, and `acme.json` to store SSL/TLS certificates for subdomains.

### traefik.yml

```bash
api:
  dashboard: false

entryPoints:
  web:
    address: ":80"
  websecure:
    address: ":443"

providers:
  docker:
    endpoint: "unix:///var/run/docker.sock"
    exposedByDefault: false

certificatesResolvers:
  letsencrypt:
    acme:
      email: your@e-mail.com
      storage: acme.json
      httpChallenge:
        entryPoint: web
```

<aside>
⚠️ The endpoint is `docker.sock`, which we've mapped to Podman in `docker-compose.yml`.

</aside>

### acme.json

Create this file and set its permissions to read/write for your user only:

```bash
touch acme.json
chmod 600 acme.json
```

# Setting up Gordon

Gordon is by design very close to the Traefik configuration.

## Create a docker-compose.yml

```bash
services:
  gordon:
    container_name: gordon-testing
    image: ghcr.io/bnema/gordon:latest
    environment:
      SESSION_SECRET: "define a secret for your session"
    volumes:
      - ./data:/data
      - ./config.yml:/config.yml
      - /run/user/1000/podman/podman.sock:/var/run/docker.sock
    restart: unless-stopped
    networks:
      - traefik
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.gordon.rule=Host(`gordon.foobar.com`)"
      - "traefik.http.routers.gordon.entrypoints=websecure"
		ports:
      - "8383:80" 
networks:
  traefik:
    external: true
```

<aside>
⚠️ Same as Traefik, Gordon must be able to interact with host container engine's socket.

</aside>

<aside>
💡 The `data/` directory will store your SQLite database and temporary container images.

</aside>

## Configuration Files

Your `config.yml` should be in the same directory as your `docker-compose.yml`.

```bash
General:
    storageDir: ./data
Http:
    domain: # <- Your domain + tld
    subDomain: # <- Same as you've defined in your Traefik's docker-compose.yml
Admin:
    path: /your_admin_path # <- Your webui route path, be creative
ContainerEngine:
    dockersock: /var/run/docker.sock 
```

<aside>
⚠️ Same as Traefik. The endpoint is `docker.sock`, which we've mapped to Podman in `docker-compose.yml`.

</aside>

For instance:

- domain: foobar.com
- subDomain: gordon
- path: /admin

The final URL to access Gordon's backend will be **`https://gordon.foobar.com/admin`**.

Proceed to create your `data/` directory, which should initially be empty. Gordon will generate the necessary database files there upon first launch.

Ensure the configuration file and directory are secure:

```bash
chmod 600 config.yml
chmod 700 data/
```

# First start

Once everything is setup, its time to start the container

```bash
podman-compose up
```

<aside>
⚠️ The `-d` flag is omitted here to allow viewing the container's standard output directly.

</aside>

You should see output similar to:

```bash
[gordon] | Login with the new token: 048c11ca0fae4e28e3bb8c10c19a2dff
[gordon] | Configuration saved to /config.yml
2023/11/09 10:00:13 Starting server on port 80
```

<aside>
💡 Gordon will generate a new token at every startup until a user is authenticated and saved in the database.

</aside>

## ****First-Time Authentication****

Use the provided token and the URL from the example above for the initial login.

For instance:

Token: `48c11ca0fae4e28e3bb8c10c19a2dff`

URL: `https://gordon.foobar.com/admin`

For the first login attempt, append the token to the URL as a query parameter:

```bash
https://gordon.foobar.com/admin?token=48c11ca0fae4e28e3bb8c10c19a2dff
```

<aside>
💡 This step is only necessary for the initial authentication.

</aside>

Complete the GitHub OAuth process, and if successful, you will be redirected to the manager view.

<aside>
⚠️ If the manager's content appears empty, it likely indicates that Gordon cannot access the container engine socket. Double-check your `docker-compose.yml` and `config.yml` files.

</aside>

Finally, restart your container

```bash
 podman-compose down && podman-compose up -d
```

By following these steps, you should have Gordon and Traefik properly configured and operational. ✌️