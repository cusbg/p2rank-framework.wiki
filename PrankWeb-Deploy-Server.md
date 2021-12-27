This page describes how is prankweb deployed on our servers. 

## Install
* Make sure all is ready as for [Install With Docker](./PrankWeb-Deploy-Docker).
* Prepare conservation data (BLAST database and HSSP), see [Install With Docker](./PrankWeb-Deploy-Docker) for more details.
* Run docker compose ```docker-compose -f docker-compose-prankweb.yml up -d```.
* [Install NginX](http://nginx.org/en/linux_packages.html#Ubuntu) on the host machine. 
* Configure NginX to proxy to the Docker.
```

# Allow proxy or larger files as the structures can be quite big.
client_max_body_size 2M;

location / {
    # Return 503 if maintenance file exists.
    if (-f $document_root/prankweb-maintenance) {
        return 503;
    }

    proxy_pass http://127.0.0.1:8080$uri$is_args$args;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_pass_request_headers on;

    proxy_connect_timeout 600s;
    proxy_send_timeout 600s;
    proxy_read_timeout 600s;
    send_timeout 600s;
}

# Specification of the maintenancefile.
error_page 503 @maintenance;
location @maintenance {
    rewrite ^(.*)$ /prankweb-maintenance.html break;
}
```

## Design decisions
This sections comment on the main decision that we made regarding the deployment.

### Use Docker
Although it would be possible to install p2rank online and all its dependencies locally, we decide to employ Docker. 
This forces us to keep the [Docker] image up-to-date.
Besides, it also makes it easier to replicate the deployment on other servers.

### NginX behind NginX
We decide to run an instance of [NginX] on the host. 
This instance is responsible for handling HTTPS certificates.
It is thus independent of p2rank online and thus can be used to host other applications as well.

This instance proxy request to [NginX] inside *p2rank-web-api-gateway*.
We are not aware of any issues with running two [NginX] instances in a row. 
On the other hand, this approach helps us to fully use p2rank online [Docker] images.
Also, it makes it possible to run multiple p2rank online instances. 
Multiple instances can be used for example to have developed and production version running.

[NginX]: <http://nginx.org/>
[Docker]: <https://www.docker.com/>