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
Ik heb gekozen voor WordPress omdat dit de enige CMS was dat ik kende. Ik wist er niet zo veel van en wou er graag wat meer over leren. Ook is het een van de populairste CMS ter wereld.

De achterliggende programmeertaal van WordPress is PHP. Om de gegevens en instellingen op te slaan, maakt WordPress gebruik van MySQL

voor het aanmaken van mijn webpagina heb ik eerst een thema gekozen. Daarna ben ik beginnen werken in de editor. Ik kon kiezen uit verschillende blokken (koptekst, paragraaf, afbeelding, ...). Eens de pagina klaar was moest ik enkel op publiceren klikken.

<img width="537" height="413" alt="image" src="https://github.com/user-attachments/assets/3ae2c36c-ba9a-4346-ba4a-5c9d0d4c6a19" />
<img width="432" height="690" alt="image" src="https://github.com/user-attachments/assets/4bcbcc98-92f0-4dd1-a90f-5bfb16a9ee17" />
<img width="327" height="340" alt="image" src="https://github.com/user-attachments/assets/45870958-e29b-48e5-b885-7bc7714ba100" />

mijn cv

<img width="412" height="847" alt="image" src="https://github.com/user-attachments/assets/1c704496-1c0d-4f22-95f6-053a2757c884" />
