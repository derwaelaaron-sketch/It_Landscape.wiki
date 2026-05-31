<img src="
<img width="1000" height="250" alt="Copilot_20260530_193209" src="https://github.com/user-attachments/assets/7daee675-609a-4a52-b60a-1a3c8606e09b" />

# MongoDB 

MongoDB is een NoSQL database die werkt met documenten in plaats van tabellen.  
Het lijkt op JSON, dus het is makkelijk om mee te werken. Je moet geen vaste structuur hebben.

## Waarom MongoDB handig is
- snel om te gebruiken  
- data mag elke vorm hebben  
- goed voor webapps  
- makkelijk schaalbaar  
- werkt lokaal en in de cloud  

## Wat is NoSQL
SQL = tabellen.  
NoSQL = collecties + documenten.

Voorbeeld:

```json
{
  "voornaam": "Aaron",
  "achternaam": "Derwael",
  "leefstijd": "20"
}
```

## Waarvoor wordt MongoDB gebruikt
- webshops  
- games (player data, inventory)  
- chat apps  
- logs  
- IoT data  

---

# Basis beheer

## Back‑ups

```bash
mongodump --out ./backup
```

Terugzetten:

```bash
mongorestore ./backup
```

## Schaalbaarheid
- vertical → sterkere server  
- horizontaal → data verdelen  

## Monitoring
- MongoDB Compass  
- MongoDB Atlas  
- mongostat  
- mongotop  

---

# Basis commands

Nieuwe database:

```bash
use mijnDatabase
```

Document toevoegen:

```bash
db.users.insertOne({ naam: "Aaron", leeftijd: 20 })
```

Alles tonen:

```bash
db.users.find()
```

Updaten:

```bash
db.users.updateOne({ naam: "Aaron" }, { $set: { leeftijd: 21 } })
```

Verwijderen:

```bash
db.users.deleteOne({ naam: "Aaron" })
```

---

# MongoDB met Docker (persistente opslag)

Als je MongoDB in Docker draait, wil je niet dat je data weg is als de container stopt.  
Daarom gebruik je volumes.

## docker-compose.yml

```yaml
services:
  mongo:
    image: mongo:7
    ports:
      - "27017:27017"
    volumes:
      - mongo_data:/data/db

volumes:
  mongo_data:
```

## Wat dit doet
- `mongo_data` bewaart je data  
- container weg = data blijft  
- dit is de juiste manier om MongoDB in Docker te draaien  

ik heb veel info over de layout gebruikt van youtube omdat het er mooi uitzag 