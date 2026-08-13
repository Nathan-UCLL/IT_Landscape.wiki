# Docker

## Wat is Docker?
Docker is een open-source applicatie waarmee je alles wat een applicatie nodig heeft (bv. code, bibliotheken, instellingen, ...) kan verpakken in een container. De container is een uitvoerbare eenheid die niet besturingssysteem gebonden is. 

Het werd officieel gelanceerd in 2013 door het bedrijf dotCloud Inc. Het wordt gebruikt om applicaties te bouwen en testen in een consistente omgeving

## Installatie
Docker is al geïnstalleerd op mijn machine. Ik heb geen screenshots van de installatie.

## Basiscommando's
| Commando | Uitleg | Voorbeeld |
| :--- | :---: | ---: |
| build | Aanmaken van een nieuwe image <br> -t: tag geven aan de docker container | docker build -t [image-name] [path] |
| start | Starten van een bestaande container | docker start [container-id] |
| stop | Stoppen van een bestaande container | docker stop [container-id] |
| run | Aanmaken van een nieuwe container + opstarten <br> -d: detached mode, container runnen in de achtergrond <br> -p: poorten instellen | docker run -dp [port]:[port] [image-name] |
| remove | Container verwijderen <br> -f: forceert het verwijderen, ookal draait de container nog | docker rm -f [container-id] |
| list | Toont een lijst van alle containers | docker ps

## Dockerfile
Een Dockerfile is een tekstbestand waar regels instaan over hoe de docker image opgebouwd moet worden.

```
FROM node:18-alpine //De basis image
WORKDIR /app // Working directory van de container
COPY . . // Kopieert alle mappen binnen de working directory die lokaal staan naar de container
RUN yarn install --production // Installeer dependecies uit de yarn file
CMD ["node", "src/index.js"] // De commando's die uitgevoerd worden bij het starten van de container
```

## Docker compose
Docker compose is een tool waarmee je eenvoudig multi-container Docker-applicaties kunt definiëren en beheren met behulp van een YAML-configuratiebestand. Met Docker Compose kun je de verschillende services, netwerkinstellingen, volumes en andere configuratie-opties van je applicatie specificeren, waardoor het gemakkelijker wordt om complexe applicatiestacks te bouwen en te implementeren.

```
services:
  app:
    image: node:18-alpine
    command: sh -c "yarn install && yarn run dev"
    ports:
      - 3000:3000
    working_dir: /app
    volumes:
      - ./:/app
    environment:
      MYSQL_HOST: mysql
      MYSQL_USER: root
      MYSQL_PASSWORD: secret
      MYSQL_DB: todos

  mysql:
    image: mysql:8.0
    volumes:
      - todo-mysql-data:/var/lib/mysql
    environment: 
      MYSQL_ROOT_PASSWORD: secret
      MYSQL_DATABASE: todos

volumes:
  todo-mysql-data:
```