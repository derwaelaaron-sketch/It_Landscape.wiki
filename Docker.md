Hier  zal ik docker uitleggen 

<img src="https://github.com/user-attachments/assets/ace0561c-d7db-4f90-9c06-22c1e297c5e5" width="1000" height="250">

# Inleiding tot Docker

Docker is een manier om applicaties te draaien in containers.  
Zo’n container is een kleine omgeving waar alles al klaarstaat voor die app.  
Je moet dus niet meer bezig zijn met verkeerde versies of dingen die ontbreken.  
Alles werkt overal hetzelfde, en dat maakt Docker super handig.

Docker wordt tegenwoordig bijna overal gebruikt: bedrijven, cloud, DevOps, testing, development, enzovoort.  
Het zorgt ervoor dat je snel kan werken zonder gedoe.

---

# Dockerfile

Een Dockerfile is een tekstbestand waarin je uitlegt hoe Docker een image moet bouwen.  
Je beschrijft stap voor stap wat er moet gebeuren.  
Het is eigenlijk gewoon een recept dat Docker volgt.

In een Dockerfile leg je uit:
- met welke basis je start  
- waar je projectbestanden moeten komen  
- welke dingen geïnstalleerd moeten worden  
- wat er moet gebeuren wanneer de container start  

---

# Docker Compose

Docker Compose gebruik je wanneer je meerdere containers tegelijk wil draaien.  
In plaats van alles apart te starten, zet je alles in één YAML‑bestand.  
Compose zorgt ervoor dat alles samen opstart en samen werkt.

Met Docker Compose kan je:
- meerdere services definiëren  
- poorten instellen  
- environment variabelen meegeven  
- volumes gebruiken om data te bewaren  
- afhankelijkheden aangeven  

Het maakt het veel makkelijker om een volledige setup te draaien zonder alles manueel te moeten starten.

---

# Slot

Docker helpt om applicaties, databases en services snel en betrouwbaar te draaien.  
Met een Dockerfile bouw je je eigen image, en met Docker Compose laat je alles samenwerken.  
Doorheen het OPO gebruik ik Docker om echte dingen te draaien zoals webservers, API’s en databases.




> [!TIP]
> Hier kan je een tip zetten voor meer info .

