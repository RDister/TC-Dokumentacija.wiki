# 1. Projektna naloga-Azure (SA)

## Vzpostavitev Azure računa [(TC-12)](https://turing-complete.atlassian.net/jira/software/projects/TC/boards/1/timeline?selectedIssue=TC-12)

Da bi lahko dostopali do storitev, ki jih ponuja Azure, smo si na platformi ustvarili račun. Azure je obsežna zbirka oblačnih storitev, ki jih ponuja Microsoft, in omogoča podjetjem in posameznikom, da gostijo svoje strežnike, shranjujejo podatke, razvijajo aplikacije, izvajajo analize in še veliko več.

Vodja ekipe je šel na [njihovo spletno stran](https://azure.microsoft.com/en-us/free/students/), kjer se lahko kot študentje prijavimo v Azure z dodatnimi privilegiji in dobroimetjem za različne storitve. Nato je enostavno sledil opisanemu postopku in vzpostavil naš Azure račun.

![image](https://github.com/RDister/TC-Dokumentacija/assets/147940911/625cba2d-8a24-4bd0-bae8-622da2273163)

## Ustvarjanje Linux virtualne naprave [(TC-18)](https://turing-complete.atlassian.net/jira/software/projects/TC/boards/1/timeline?selectedIssue=TC-18)

Da bi zagotovili učinkovito okolje za delovanje naše aplikacije smo na Azure ustvarili Linux virtualno napravo. Izbira Linuxa ponuja številne prednosti, kot so stabilnost, zanesljivost in boljša varnost. Poleg tega je Linux odprtokoden, kar nam omogoča dostop do široke skupnosti razvijalcev in podpore. Linux virtualni stroji so tudi stroškovno učinkoviti in omogočajo enostavno integracijo z drugimi odprtokodnimi orodji ter tehnologijami. Poleg tega omogočajo natančno konfiguracijo sistema glede na specifične zahteve naše aplikacije.

Po prijavi v Azure smo pod sekcijo `Virtual Machines` izbrali opcijo da ustvarimo novo `Linux virtualno napravo`.
Odprlo se nam je okno za nastavitev specifikacij nove virtualne naprave, kjer smo se držali predpisanih specifikacij v okviru projektnih vaj:
- Ubuntu Server (ali poljubna distribucija)
- Standard B1s: 1 vcpu, 1 GiB memory
- Subscription: Azure for Students
- Resource group: (new) (izberite poljubno ime skupine virov)
- Virtual machine name: (poljubno) -> `TuringComplete`
- Region: West Europe
- Image: Ubuntu Server
- Size: Standard B1s (1 vcpu, 1 GiB memory)
- Authentication type: Password
- Username: (poljubno) -> `TC-Matej`
- Public inbound ports: SSH
- Azure Spot: No

![image](https://github.com/RDister/TC-Dokumentacija/assets/147940911/c83c5c8a-4e20-4b59-b674-87d6d43b5710)
![image](https://github.com/RDister/TC-Dokumentacija/assets/147940911/3898e7b8-4c4e-4de9-8457-ca59c800d413)

**Administracija sistema**

Na sistemu je vodja skupine nato z ukazom `useradd` dodal še preostala člana skupine, ter jima tako omogočil, da se iz lokalne naprave povežeta na Azure virtualno napravo. Prav tako je obema dodelil sudo priviliegije.

![image](https://github.com/RDister/TC-Dokumentacija/assets/147940911/21701a14-8b5c-4103-92cc-9991dd44119a)

Po tem je bila mogoča povezava na strežnik preko ssh z ukazom `ssh <ime-uporabnika>@<public-ip-od-serverja>`
 
![image](https://github.com/RDister/TC-Dokumentacija/assets/147940911/40c01d78-5aa0-4940-ac64-26baca32794f)

Na strežniku smo ustvarili novo skupino TuringComplete in v njo dodali naše uporabniške račune

![image](https://github.com/RDister/TC-Dokumentacija/assets/147940911/89b20c53-b3c8-431b-a942-259cd082d8dd)

Nato smo ustvarili skupen direktorij (prav tako imenovan `TuringComplete`) za hranjenje naše spletne aplikacije z dodanim `SGID` bitom, ki omogoča, da je vsaka datoteka v direktoriju v lasti skupine.

![image](https://github.com/RDister/TC-Dokumentacija/assets/147940911/2946a6a8-a99f-460c-85c0-55373ae07c15)


## Vzpostavitev Docker-ja (lokalno) 

Docker je za našo aplikacijo ključnega pomena saj zagotavlja konsistentno pakiranje aplikacij v kontejnerje skupaj z vsemi potrebnimi odvisnostmi, kar zagotavlja, da aplikacije enako delujejo v različnih okoljih. Kontejnerji izolirajo aplikacije med seboj in od gostiteljskega sistema, kar zmanjšuje možnosti konfliktov in poenostavlja upravljanje. Docker kontejnerji so zelo prenosljivi, kar omogoča enostavno implementacijo aplikacij v različnih okoljih, ne glede na operacijski sistem ali infrastrukturo. Docker tudi omogoča hitro skaliranje aplikacij in učinkovito rabo virov, kar je ključno za agilno in učinkovito razvojno okolje.


Za vzpostavitev našega projekta v okolju Docker smo morali ustvariti sledeče datoteke:
- docker-compose.yml
- .dockerignore (x2)
- Dockerfile (x2)

Te datoteke smo dodali v naš oblačni repozitorij za `spletno programiranje` na GitHub-u

Primorani smo bili ustvariti dva `Dockerfile-a` in `.dockerignore-a`, saj je naša spletna aplikacija sestavljena iz dveh delov: Zaledni del (backend) in čelni del (frontend), ter se tako troši manj virov v posameznem kontejnerju.

`Dockerfile` je tekstovna datoteka, ki vsebuje niz navodil za sestavljanje Docker slike (image). Ta navodila določajo, kako naj bo okolje, v katerem bo aplikacija tekla, konfigurirano. Dockerfile je ključnega pomena za avtomatizacijo procesa ustvarjanja slik, kar omogoča konsistentno in ponovljivo postavitev aplikacij.

Dockerfile (backend):

```
FROM node:alpine

WORKDIR /app

COPY package*.json .

RUN npm install

COPY . .

EXPOSE 3000
CMD [ "npm", "start" ]

```

Dockerfile (frontend):

```
FROM node:alpine AS builder
ENV NODE_ENV production

# Add a work directory
WORKDIR /app

# Cache and Install dependencies
COPY package.json .
COPY package-lock.json .
RUN npm install

RUN npm install --save-dev @types/lodash

# Copy app files
COPY . .

# Build the app
RUN npm run build

# Bundle static assets with nginx
FROM nginx:1.21.0-alpine as production
ENV NODE_ENV production

# Copy built assets from builder
COPY --from=builder /app/build /usr/share/nginx/html

# Add your nginx.conf
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Expose port
EXPOSE 3000

# Start nginx
CMD ["nginx", "-g", "daemon off;"]

```

`.dockerignore`, pa je potreben za izključitev določenih (nepotrebnih) datotek in imenikov iz postopka gradnje slik. Podobno kot .gitignore datoteka pri Git-u, .dockerignore datoteka določa, katere datoteke in imeniki naj bodo ignorirani, ko Docker kopira kontekst (vsebino lokalnega imenika) v proces gradnje slike.

.dockerignore (backend)
```
node_modules
```

.dockerignore (frontend)
```
.git
.gitignore
**/node_modules
**/npm-debug.log
build

```
Datoteka `docker-compose.yml` je konfiguracijska datoteka za Docker Compose, orodje, ki omogoča definiranje in zagon večkontejnerskih Docker aplikacij. V datoteki docker-compose.yml so opisani storitve (services), omrežja (networks) in prostori za shranjevanje podatkov (volumes), potrebni za vašo aplikacijo. Docker Compose omogoča enostavno upravljanje kompleksnih aplikacij, sestavljenih iz več kontejnerjev, s preprostim zagonom enega ukaza.

docker-compose.yml
```
version: "3.8"

services:
  backend:
    build: ./backend
    ports:
      - "3001:3001"

  frontend:
    build:
      context: ./frontend
    ports:
      - "3000:3000"

```

S programom `Docker desktop`, smo lahko lokalno izgradili kontejnerje in stestirali delovanje našega projekta v okolju Docker preden smo ga vzpostavili na samem Azure strežniku. Vsak član ekipe si je program namestil, kjer si je nato z GitHub repozitorija prenesel projekt in ga zagnal.

![image](https://github.com/RDister/TC-Dokumentacija/assets/147940911/6b73fcc2-536a-4960-8d02-d297c6ca9e74)

## Namestitev spletne aplikacije v okolju Docker [(TC-13)](https://turing-complete.atlassian.net/jira/software/projects/TC/boards/1/timeline?selectedIssue=TC-13)

Da bi naša spletna aplikacija bila dejansko javno dostopna preko Azure strežnika smo v naslednjem koraku datoteke spletne aplikacije premaknili na strežnik od koder smo jih zagnali v Docker-ju in naredili dostopne.


**Konfiguracija Azure nastavitev**

Za delovanje aplikacije smo morali nastaviti `port forwarding`, ki si ga lahko nastavimo v rubriki `Network settings` v Azure spletni aplikaciji. Nato lahko nastavimo pravilo, na katerem lahko specificiramo katere vire dovoljujemo in na katera vrata lahko te vire usmerimo. Mi smo ustvarili 2 pravili, ki dovoljujeta, da v viri v spletno aplikacijo lahko prihajajo skozi vrata 3000 in 3001, saj imamo na vratih 3000 čelni del in na 3001 zaledni del aplikacije.

![image](https://github.com/RDister/TC-Dokumentacija/assets/147940911/588d5320-1376-4d7f-a019-4f78a5538ce4)

![image](https://github.com/RDister/TC-Dokumentacija/assets/147940911/086eee9c-2922-43be-8cdc-63deda361fa7)


**Nalaganje na strežnik**

Datoteke naše spletne aplikacije smo spravili na strežnik preko GitHub-a z ukazom `git clone`

<img width="563" alt="image" src="https://github.com/RDister/TC-Dokumentacija/assets/147940911/b14f047c-1bda-4cbb-9b8a-302072ee10cf">

Sprva smo to naredili v testni datoteki `test` s spletno aplikacijo iz nalog predmeta `Spletno Programiranje` kasneje pa smo uporabili direktorij za končni produkt in našo dejansko aplikacijo.

Po naložitvi se aplikacijo preprosto zažene s sledečim ukazom:

<img width="561" alt="image" src="https://github.com/RDister/TC-Dokumentacija/assets/147940911/abcaeb6e-09da-40ab-a52a-cb840b73c881">

Aplikacija (sprva testna) je bila tedaj uspešno vzpostavljena:

<img width="560" alt="image" src="https://github.com/RDister/TC-Dokumentacija/assets/147940911/9bf5ffc5-576b-4775-8fb2-fc7584e6bdb2">
<img width="494" alt="image" src="https://github.com/RDister/TC-Dokumentacija/assets/147940911/df0eb893-a37e-4fe9-bc62-8a3d7f823aa8">


**Težave pri vzpostavitvi končne aplikacije**

Veliko težav smo imeli pri izgradnji imageov za čelni del, saj je slika bila velika 600Mb, in Azure strežnik, kjer smo gostili aplikacijo ni zmogel zgraditi in zagnati tako velike slike, saj ima samo 1Gb pomnilnika. Težavo smo rešili tako, da smo v dockerfile dodali ukaz `RUN npm run build`, ki pri izgradnji uporabi le potrebne dependency-je in se je tako slika zmanjšala na 25Mb, Azure pa več ni imel težav pri nadaljnjih izgradnjah.

# 2. Projektna naloga-Azure (SA)
V drugi nalogi smo vzpostavili CI/CD delovni tok z uporabo Docker Hub in GitHub Actions. Ob
vsakem push-u na GitHub smo zgradili novo Docker sliko, jo naložili na Docker Hub in s pomočjo
"webhook" skripte avtomatizirali posodobitev aplikacije na Azure strežniku. Identificirali smo varnostne
luknje in predlagali izboljšave za varnejše delovanje sistema.

## Vzpostavitev Docker Hub container registry-ja [(TC-84)](https://turing-complete.atlassian.net/jira/software/projects/TC/boards/1/timeline?selectedIssue=TC-84)
Na spletni strani Dockerja, si je vodja skupine ustvaril račun za dostop do storitve “Docker Hub
registry” ki omogoča nalaganje, shranjevanje in deljenje Docker slik
![image](https://github.com/RDister/TC-Dokumentacija/assets/147536890/59d7aeb6-7d16-433c-bf30-bfba6d1a4b4e)

Po vzpostavitvi računa smo ustvarili nov repozitorij, ki smo ga kasneje uporabili za hranjenje naših
slik.

**Vzpostavitev gostovanja docker slik na Azure virtualni napravi**

![image](https://github.com/RDister/TC-Dokumentacija/assets/147536890/a3c217a6-24a5-4b27-8579-8ae4d04d1854)

Sledila je uporaba ukaza “docker login” na lokalni napravi, s katerim smo se prijavili v Docker
Hub registry in nato z ukazom "docker build“ zgradili sliko za naš projekt.
![image](https://github.com/RDister/TC-Dokumentacija/assets/147536890/5a032f44-f64a-4477-8bdf-4bf5862ac376)

![image](https://github.com/RDister/TC-Dokumentacija/assets/147536890/8516dea1-4fdb-471a-a9ec-35b8349a3314)

Proces smo izvedli dvakrat (enkrat za čelno in enkrat za zaledno stran aplikacije), zaradi posledičnih manjših zmogljivostnih stroškov storitve.

Nato smo nastala container-ja z slikami z ukazom “docker push” naložili na dockerhub repozitorij.
![image](https://github.com/RDister/TC-Dokumentacija/assets/147536890/3e575ffb-8b16-4566-a54f-0bbfee6c5935)

![image](https://github.com/RDister/TC-Dokumentacija/assets/147536890/05b27095-c536-4d73-8fc9-0dd725232edd)

## Ustvarjanje GitHub Actions Workflow-a [(TC-85)](https://turing-complete.atlassian.net/jira/software/projects/TC/boards/1/timeline?selectedIssue=TC-85)
V razdelku "Actions“ v našem GitHub repozitoriju smo ustvarili novi "workflow", s čimer se je avtomatsko kreirala mapa `.github/workflows`, kjer smo ustvarili konfiguracijsko `.yaml` datoteko, v kateri smo definirali nastavitve "workflow-a". 

Pripravili smo "workflow" za gradnjo in potiskanje Docker slik na Docker Hub. Ta "workflow" se izvaja na najnovejši različici Ubuntuja in vključuje več korakov. Najprej preverimo kodo s pomočjo `actions/checkout@v4`. Nato nastavimo Docker Buildx z uporabo `docker/setup-buildxaction@v3`, kar nam omogoča uporabo naprednih funkcionalnosti Docker Buildx. Po tem se prijavimo v Docker Hub z uporabo `docker/login-action@v3`, pri čemer uporabimo uporabniško ime in geslo, ki sta shranjena kot skrivnosti `DOCKER_USERNAME` in `DOCKER_PASSWORD`. Sledi gradnja in potiskanje Docker slik. Zgradimo Docker sliko za zaledni in čelni del aplikacije ter ju potisnemo (pushamo) na Docker Hub z naslednjimi ukazi:
```sh
docker build -t ${{secrets.DOCKER_USERNAME }}/turing-complete:frontend ./frontend
```
```sh
docker build -t ${{secrets.DOCKER_USERNAME }}/turing-complete:backend ./backend
```
```sh
docker push ${{secrets.DOCKER_USERNAME }}/turing-complete:frontend
```
```sh
docker push ${{secrets.DOCKER_USERNAME }}/turing-complete:backend
```
Ko so slike uspešno potisnjene, sprožimo "webhook" s pomočjo `distributhor/workflow-webhook@v3`. "Webhook" se sproži le, če je prejšnji korak uspešen. URL "webhook-a" je shranjen kot skrivnost `WEBHOOK_URL`, metoda je `POST`, podatki, ki jih pošljemo, pa so:
```sh
{ "text": "New Docker images have been built and pushed to Docker Hub" }
```
Na ta način zagotavljamo, da se naše Docker slike avtomatsko gradijo in potiskajo na Docker Hub.

Tukaj je celotna `docker-image.yml` datoteka

```yml
name: Docker Image CI

on:
  push:
    branches: 
      - main
      - develop
  pull_request:

jobs:
  build-image:
    name: Build and Push Docker Image
    runs-on: ubuntu-latest

    steps:
    - name: Checkout code
      uses: actions/checkout@v4
      
    - name: Set up Docker Buildx
      uses: docker/setup-buildx-action@v3

    - name: Login to Docker Hub
      uses: docker/login-action@v3
      with:
        username: ${{ secrets.DOCKER_USERNAME }}
        password: ${{ secrets.DOCKER_PASSWORD }}

    - name: Build and push Docker images
      id: docker
      run: |
        docker build -t ${{ secrets.DOCKER_USERNAME }}/turing-complete:frontend ./frontend
        docker build -t ${{ secrets.DOCKER_USERNAME }}/turing-complete:backend ./backend
        docker push ${{ secrets.DOCKER_USERNAME }}/turing-complete:frontend
        docker push ${{ secrets.DOCKER_USERNAME }}/turing-complete:backend
    
    - name: Trigger webhook
      if: success()
      uses: distributhor/workflow-webhook@v3
      with:
        webhook_url: ${{ secrets.WEBHOOK_URL }}
        method: POST
        data: '{"text":"New Docker images have been built and pushed to Docker Hub"}'
```

## Omogočanje uporabe webhook-a [(TC-86)](https://turing-complete.atlassian.net/jira/software/projects/TC/boards/1/timeline?selectedIssue=TC-86)
Ustvarili smo nov direktorij `/opt/webhook`, kjer smo shranili skripte `webhook_listener.sh` in `webhook_server.py`. Te skripti sta namenjeni za postavitev "webhook listenerja", ki bo sprejemal dogodke iz GitHub Actions "workflowa" in sprožal ustrezne akcije.

Skripto `webhook_listener.sh`, ki prenese najnovejše slike iz našega Docker Hub repozitorija, zaustavi delujoče vsebnike in jih nato ponovno sestavi in zažene v najnovejši različici, smo implementirali sledeče: 
```sh
#!/bin/bash

sudo /usr/sbin/aa-remove-unknown

# Pull the latest images from Docker Hub
docker pull mikitsa/turing-complete:frontend
docker pull mikitsa/turing-complete:backend

# Stop and remove the current containers
docker stop frontend backend
docker rm frontend backend
docker rmi -f $(docker images -aq)

# Run the containers with the new images
docker run -d --name frontend -p 3000:3000 mikitsa/turing-complete:frontend
docker run -d --name backend -p 3001:3001 mikitsa/turing-complete:backend
```
Naložili smo tudi `python3` in `flask`, za namen implementacije "webhook-a". Z njima smo nato zapisali skripto, ki se zažene ob vsakem "webhook" sporočilu
```py
from flask import Flask, request
import os

app = Flask(__name__)

@app.route('/webhook', methods=['POST'])
def webhook():
    if request.method == 'POST':
        os.system('/opt/webhook/webhook_listener.sh')
        return 'Webhook received and processed', 200
    else:
        return 'Invalid method', 400

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=8080)
```