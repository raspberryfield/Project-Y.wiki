# Nginx

## Index

- [Introduction to Nginx](#introduction-to-nginx)  
- [Why use Nginx in Project-Z?](#why-use-nginx-in-project-z)
    - [DNS Name to IP address](#dns-name-to-ip-address)
    - [Reverse Proxy](#reverse-proxy)
- [Nginx in Project-Z](#nginx-in-project-z)
- [Resolver](#resolver)  
- [Static web content](#static-web-content)

## Introduction to Nginx
Nginx, pronounced “engine-ex”, is an open source web server that also can be used as a reversed proxy.  (The Nginx container used in Project-Z provides example of both these cases.)  

## Why use Nginx in Project-Z?
Many BI tools that are included in this test and learning platform are web based. That means that the main GUI for them is the web browser.  

When containers run in docker, they bind to localhost and the specified ports. Natively, all this containers wants to bind to port `:80`. To avoid conflicts on port 80, we can specify the port bindings between the localhost and the docker containers in the docker run command or docker compose file.  

However, different port bindings only solves that there are no conflicts when typing localhost:80 in your browser (or just localhost, the browser always defaults to port :80 if you don’t specify a port).  

With dedicated port bindings, you need to remember (based on your configuration) that e.g. localhost:8003 goes to pgAdmin and localhost:8004 goes to Apache Superset. This is not very convenient. It would be much better if you could type something like: **pgadmin.local** and **superset.local** in your browser, to access respectively resource. This is MUCH easier to remember than port numbers!  

To accomplish this we need two things:  

1. Translation from DNS name to IP address.  
2. A server that listens to that IP and redirects the call to an upstream server, i.e. a reverse proxy.  

### DNS Name to IP address
When typing e.g. **pgadmin.local** the ‘*pgadmin*’ part is called a DNS name. But, computers needs the IP-address to know the source and destination of the information (package) to be sent. (Very much like the postman needs address and zip code to deliver mail).  

> The domain suffix **.local** is used to avoid browsing an actual web page like **pgadmin.org**.  

There are standard and dedicated servers (DNS servers) that takes care of this translation for us. However, in local test and learning platform as Project-Z, we don’t want to use public DNS servers (which includes in actually paying for the domain names to be registered in the DNS servers).  

What you can do is to modify the entries in the file `/etc/hosts`. (see header Installation for more information about the hosts file.) The entries in this file have the highest priority on how to resolve DNS names on YOUR computer.  

By adding e.g. this entry to `/etc/hosts`:  
    `127.0.0.3    pgadmin.local`  

Your web browser will now esolve pgadmin.local to the IP-address 127.0.0.3.  

> The span for localhost IP addresses are from 127.0.0.0 to 127.255.255.255. localhost is 127.0.0.1.  

### Reverse Proxy
Now when the browser can resolve different local DNS names to different  local IP addresses, it’s time to configure Nginx for reverse proxy.  

> The configuration for Nginx is made in the nginx.conf file. (`/Project-Z/Docker/Z-Nninx/gninx.conf`)

Nginx uses something called a server block. When you configure a server block in */nginx.conf*, Nginx will create a virtual host that listens to the configured IP in that server block.  

Expanding our example on pgadmin 127.0.0.3, we can create a server block in Nginx that corresponds to 127.0.0.3:  

    ...  
    server {  
        listen 80;  
        server_name pgadmin.local 127.0.0.3;  
    }  
    ...  

That means that Nginx will create a virtual host for us that listens to 127.0.0.3:80. Now, the browser can get a reply on pgadmin.local from Nginx on 127.0.0.3:80, but we won’t be served any content yet. We want this end point to actually serve content from the server that runs **pgAdmin**.   

Another docker container is running the pgAdmin image. This is the upstream server in our case. The docker containers in the same network can talk to each other via the service name (the service name works as a DNS name inside docker). With this configuration, nginx will work as a reverse proxy for the pgAdmin container:  

    ...
    upstream pgadmin {
        server z-pgadmin:80;
    }
    server {
        listen 80;
        server_name pgadmin.local 127.0.0.3;
        location / {
            proxy_pass http://pgadmin;
        }
    }
    ...

All set! Now, when a client (e.g. a browser) requests a reply from **pgadmin.local**, Nginx will redirect the request to the pgAdmin server (container) and proxy the reply back to the client. The client will think that it is actually talking to the pgAdmin server directly. Magic! =)  

Back to [Index](#index)

## Nginx in Project-Z
Nginx runs in a Docker container in every ‘suite’ (collection of software) that you can start inside Project-Z.  

You must build the Nginx Docker image locally (don’t miss the dot):  
`$ docker build -t z-nginx .`  
*/Project-Z/Docker/Z-Nginx*

Now you can run the prepared nginx web server image z-nginx:  
`$ docker run -p 80:80 z-nginx`  

Go to *localhost* or *127.0.0.1* in your web browser and you should see the default web welcome page from the Nginx server.  

Back to [Index](#index)  

## Resolver  
Project-Z contains of several docker images. Sooner or later one of them will crash and you need to restart it. Regarding this, there is an inconvenient ‘issue’ that can occur in nginx when using it as a reverse proxy. If Nginx restarts and can’t reach an upstream server, it will crash! You can read more about it here: [https://ilhicas.com/2018/04/15/Nginx-Upstream-Unavalailble-Docker.html](https://ilhicas.com/2018/04/15/Nginx-Upstream-Unavalailble-Docker.html) [2021-04-17].  

This can be solved by adding a resolver setting. With the resolver setting, Nginx will try to resolve the DNS name of the upstream server before it connects to it. If the name can’t be resolved, Nginx won’t try to connect.  

    server {
        listen 80;
        server_name pgadmin.local 127.0.0.3;

        location / {
            #127.0.0.11 internal Docker DNS.
            resolver 127.0.0.11 valid=10s ipv6=off;
            #resolver_timeout 5s;
            set $pgadmin "z-pgadmin:80";
            proxy_pass http://$pgadmin;
            proxy_http_version 1.1;
            proxy_set_header Host    $host;
            proxy_set_header X-Real-IP    $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto    $scheme;
        }
    }

> Note. You don’t need to use an upstream setting when using the resolver setting.

The resolver we are using here is the embedded DNS server in Docker network. It is always available on static IP 127.0.0.11. But this DNS server is only present in user defined networks. The default networks in Docker does not include it.  

Back to [Index](#index)  

## Static web content  
With Nginx, it is easy to provide static web content. You can see how this is done in the *Dockerfile* for the z-nginx image.  

Static html pages are moved to the right folder in the z-nginx image. The config file *nginx.conf* provides a server block on `127.0.0.2` to serve the content.  

Back to [Index](#index)  

