FROM nginx

WORKDIR /home

COPY nginx/nginx.conf /etc/nginx/nginx.conf

COPY miniserver.c app/

RUN apt-get update && apt-get install -y gcc spawn-fcgi libfcgi-dev
RUN gcc app/miniserver.c -lfcgi -o miniserver

CMD spawn-fcgi -p 8080 miniserver && nginx -g 'daemon off;'
