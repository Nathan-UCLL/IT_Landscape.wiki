# CI/CD
## Wat is CI/CD?
CI/CD staat voor Continuous Integration en Continuous Deployement. Bij CI/CD worden er verschillende stappen ondernomen om de code automatisch te builden, testen en deployen. 

voordelen:
* Minder errors in de code doordat de code automatisch wordt gebuild en getest voordat het gepushed wordt op github.
* Hogere productiviteit door automatisering.

## Aanpak
1. Voorbeeld project van Docker toegevoegd aan de repo.
2. Dockerfile toevoegen

```
# syntax=docker/dockerfile:1

FROM node:24-alpine
WORKDIR /app
COPY . .
RUN npm install --omit=dev
CMD ["node", "src/index.js"]
EXPOSE 3000
```

3. Nieuwe workflow toegevoegd aan de repo:
<img width="654" height="532" alt="image" src="https://github.com/user-attachments/assets/c3e01718-3500-4899-aba3-3f549c91bb92" />

main.yml:
```
name: Docker Image CI/CD

on:
  push:
    branches: [ "main" ]

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Lowercase repository name
        run: |
          echo "REPO_NAME=$(echo "${{ github.repository }}" | tr '[:upper:]' '[:lower:]')" >> $GITHUB_ENV

      - name: Log in to the Container registry
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Build and push Docker image
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ghcr.io/${{ env.REPO_NAME }}/my-app:latest
```

4. Na elke succesvolle push wordt de image opgeslagen in Packages
<img width="975" height="520" alt="image" src="https://github.com/user-attachments/assets/8d62ae06-d1e6-40d7-a0ba-09a8c5766a0d" />

