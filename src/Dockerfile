FROM ubuntu/nginx

USER root

WORKDIR /home/

COPY ./nginx/nginx.conf /etc/nginx/nginx.conf
COPY ./miniserver.c /home/
COPY ./run.sh /home/

RUN apt-get update && apt-get upgrade && apt-get install -y gcc spawn-fcgi libfcgi-dev \
    && rm -rf /var/lib/apt/lists \
    addgroup -S nginx && adduser -S -G nginx nginx && passwd -d nginx && usermod -aG root nginx \
    chown -R nginx:nginx /etc/nginx/nginx.conf; \
    chown -R nginx:nginx /home; \
    touch /var/run/nginx.pid; \
    chown -R nginx:nginx /var/run/nginx.pid

USER nginx

ENTRYPOINT ["sh", "./run.sh"]

HEALTHCHECK NONE
