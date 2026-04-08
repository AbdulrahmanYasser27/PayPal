
FROM alpine:3.18

RUN apk add --no-cache nginx

RUN rm /etc/nginx/http.d/default.conf

RUN echo 'server { \
    listen 80 default_server; \
    root /usr/share/nginx/html; \
    index index.html; \
    location / { \
    try_files $uri $uri/ =404; \
    } \
    }' > /etc/nginx/http.d/default.conf

COPY html/ /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
