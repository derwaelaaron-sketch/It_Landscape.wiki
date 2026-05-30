Hier  zal ik docker uitleggen 

<img src="https://github.com/user-attachments/assets/ace0561c-d7db-4f90-9c06-22c1e297c5e5" width="1000" height="250">

# Inleiding tot Docker

Docker is een manier om applicaties te draaien in containers.  
Zo’n container is een kleine omgeving waar alles al klaarstaat voor die app.  
Je moet dus niet meer bezig zijn met verkeerde versies of dingen die ontbreken.  
Wat in een container zit, werkt overal hetzelfde — dat is waarom Docker zo handig is.

Docker wordt tegenwoordig bijna overal gebruikt: bedrijven, cloud, DevOps, development, testing, noem maar op.

---

# Dockerfile

Een Dockerfile is een tekstbestand waarin je uitlegt hoe Docker een image moet bouwen.  
Je beschrijft stap voor stap wat Docker moet doen.  
Je kan het zien als een recept.

## Voorbeeld Dockerfile + uitleg

```dockerfile
FROM node:18
WORKDIR /app
COPY . .
RUN npm install
CMD ["npm", "start"]
```

**Uitleg per regel:**
- **FROM node:18** → start met een basisimage (Node.js 18).  
- **WORKDIR /app** → map waar alles in komt te staan.  
- **COPY . .** → kopieert je projectbestanden naar de container.  
- **RUN npm install** → installeert dependencies.  
- **CMD ["npm", "start"]** → start de applicatie wanneer de container draait.

---

# Docker Compose

Docker Compose gebruik je wanneer je meerdere containers tegelijk wil draaien.  
In plaats van alles apart te starten, zet je alles in één YAML‑bestand.  
Compose zorgt ervoor dat alles samen opstart en samen werkt.

## Wat je ermee kan
- meerdere services tegelijk draaien  
- poorten instellen  
- environment variabelen meegeven  
- volumes gebruiken om data te bewaren  
- afhankelijkheden aangeven  

## Voorbeeld Docker Compose + uitleg

```yaml
services:
  app:
    image: node:18
    volumes:
      - .:/app
    working_dir: /app
    command: npm start
    ports:
      - "3000:3000"

  mongo:
    image: mongo:7
    volumes:
      - mongo_data:/data/db
    ports:
      - "27017:27017"

volumes:
  mongo_data:
```

**Wat dit aanmaakt:**
- **app** → een Node.js container die je project draait.  
- **mongo** → een MongoDB databasecontainer.  
- **mongo_data** → volume dat ervoor zorgt dat je database niet verdwijnt.  
- Poorten worden opengezet zodat je app en database bereikbaar zijn.  

---

# Slot

Docker maakt het makkelijk om applicaties, databases en services te draaien zonder gedoe.  
Met Dockerfile bouw je je eigen images, en met Docker Compose laat je alles samenwerken.  
Doorheen het OPO gebruik ik Docker om echte dingen te draaien zoals webservers, API’s en databases.



> [!TIP]
> Hier kan je een tip zetten voor meer info .

