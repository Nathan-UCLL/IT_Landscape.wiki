# CMS
## Inleiding WordPress

## Opstart Instructies
1. Opstart via [docker-compose](https://hub.docker.com/_/wordpress)
```
services:

  wordpress:
    image: wordpress
    restart: always
    ports:
      - 8080:80
    environment:
      WORDPRESS_DB_HOST: db
      WORDPRESS_DB_USER: exampleuser
      WORDPRESS_DB_PASSWORD: examplepass
      WORDPRESS_DB_NAME: exampledb
    volumes:
      - wordpress:/var/www/html

  db:
    image: mysql:8.0
    restart: always
    environment:
      MYSQL_DATABASE: exampledb
      MYSQL_USER: exampleuser
      MYSQL_PASSWORD: examplepass
      MYSQL_RANDOM_ROOT_PASSWORD: '1'
    volumes:
      - db:/var/lib/mysql

volumes:
  wordpress:
  db:

```
<img width="763" height="105" alt="compose" src="https://github.com/user-attachments/assets/5e86a9bf-0980-4bf5-8e67-527a68cb689b" />

2. WordPress installeren
<img width="473" height="428" alt="WP-install" src="https://github.com/user-attachments/assets/19b86444-74cf-4f03-9f32-d9c748621f6b" />

3. Eerste pagina
<img width="958" height="425" alt="HelloWorld" src="https://github.com/user-attachments/assets/49f6556f-df09-4169-aba7-6ba44c28a130" />

## Mijn CV