
## Popis

Podman je nástroj na správu kontajnerov, imageov, podov, volumes a sietí. Je podobný Dockeru, ale vie fungovať bez centrálneho démona a často sa používa v rootless režime, teda bez potreby spúšťať kontajnery ako root.

Podman vie:

- spúšťať kontajnery,
    
- buildovať image z `Containerfile` alebo `Dockerfile`,
    
- spravovať volumes,
    
- spravovať siete,
    
- pracovať s podmi,
    
- generovať a spúšťať Kubernetes YAML.
    

---

## Základná syntax

```bash
podman <príkaz> [možnosti]
```

Príklady:

```bash
podman run alpine echo "Hello"
podman ps
podman images
```

---

## Základné pojmy

|Pojem|Význam|
|---|---|
|Image|Šablóna, z ktorej sa vytvára kontajner|
|Container|Spustená alebo zastavená inštancia imageu|
|Containerfile|Súbor s inštrukciami na vytvorenie imageu|
|Dockerfile|To isté ako Containerfile, bežne používaný názov|
|Registry|Server, odkiaľ sa sťahujú alebo kam sa posielajú image|
|Volume|Perzistentné úložisko pre dáta kontajnera|
|Network|Sieť, cez ktorú komunikujú kontajnery|
|Pod|Skupina kontajnerov zdieľajúcich sieťový namespace|
|Rootless|Spúšťanie kontajnerov bez root oprávnení|

---

## Kontrola verzie a informácií

### Verzia Podmanu

```bash
podman --version
```

### Detailné informácie

```bash
podman info
```

### Pomocník

```bash
podman --help
podman <príkaz> --help
```

Príklad:

```bash
podman run --help
```

---

## Images

### Zobraziť lokálne image

```bash
podman images
```

### Stiahnuť image

```bash
podman pull <image>
```

Príklad:

```bash
podman pull alpine
podman pull nginx
podman pull docker.io/library/postgres:16
```

### Zmazať image

```bash
podman rmi <image>
```

Príklad:

```bash
podman rmi alpine
```

### Zmazať nepoužívané image

```bash
podman image prune
```

### Zmazať všetky nepoužívané image

```bash
podman image prune -a
```

---

## Spúšťanie kontajnerov

### Spustiť jednoduchý kontajner

```bash
podman run <image>
```

Príklad:

```bash
podman run alpine echo "Hello from container"
```

### Spustiť interaktívny shell

```bash
podman run -it alpine sh
```

### Spustiť kontajner na pozadí

```bash
podman run -d <image>
```

Príklad:

```bash
podman run -d nginx
```

### Spustiť kontajner s menom

```bash
podman run --name <meno> <image>
```

Príklad:

```bash
podman run --name web nginx
```

### Spustiť kontajner a po ukončení ho automaticky zmazať

```bash
podman run --rm <image>
```

Príklad:

```bash
podman run --rm alpine echo "test"
```

---

## Porty

### Presmerovanie portu

```bash
podman run -p <host_port>:<container_port> <image>
```

Príklad:

```bash
podman run -d --name web -p 8080:80 nginx
```

Potom otvoríš:

```txt
http://localhost:8080
```

---

## Zoznam kontajnerov

### Zobraziť bežiace kontajnery

```bash
podman ps
```

### Zobraziť všetky kontajnery aj zastavené

```bash
podman ps -a
```

---

## Zastavenie, štart a mazanie kontajnerov

### Zastaviť kontajner

```bash
podman stop <container>
```

### Spustiť zastavený kontajner

```bash
podman start <container>
```

### Reštartovať kontajner

```bash
podman restart <container>
```

### Zmazať zastavený kontajner

```bash
podman rm <container>
```

### Násilne zmazať bežiaci kontajner

```bash
podman rm -f <container>
```

### Zastaviť všetky bežiace kontajnery

```bash
podman stop -a
```

### Zmazať všetky kontajnery

```bash
podman rm -a
```

---

## Logy a diagnostika

### Zobraziť logy kontajnera

```bash
podman logs <container>
```

### Sledovať logy naživo

```bash
podman logs -f <container>
```

### Zobraziť procesy v kontajneri

```bash
podman top <container>
```

### Detailné informácie o kontajneri

```bash
podman inspect <container>
```

### Zobraziť spotrebu zdrojov

```bash
podman stats
```

---

## Vstup do kontajnera

### Spustiť príkaz v bežiacom kontajneri

```bash
podman exec <container> <príkaz>
```

Príklad:

```bash
podman exec web nginx -v
```

### Otvoriť shell v bežiacom kontajneri

```bash
podman exec -it <container> sh
```

Ak má kontajner bash:

```bash
podman exec -it <container> bash
```

### Pripojiť sa na hlavný proces kontajnera

```bash
podman attach <container>
```

Pozor: `attach` sa pripája na hlavný proces kontajnera. Na shell je väčšinou lepšie použiť `exec -it`.

---

## Build imageov

### Build z Containerfile alebo Dockerfile

```bash
podman build -t <meno_image>:<tag> .
```

Príklad:

```bash
podman build -t myapp:1.0 .
```

### Build s konkrétnym súborom

```bash
podman build -f Containerfile -t myapp:1.0 .
```

### Build bez cache

```bash
podman build --no-cache -t myapp:1.0 .
```

---

## Príklad Containerfile

```Containerfile
FROM alpine:latest

RUN apk add --no-cache nginx

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

Build:

```bash
podman build -t alpine-nginx:1.0 .
```

Run:

```bash
podman run -d --name web -p 8080:80 alpine-nginx:1.0
```

---

## Environment variables

### Nastavenie environment variable

```bash
podman run -e <MENO>=<HODNOTA> <image>
```

Príklad:

```bash
podman run -e APP_ENV=dev myapp:1.0
```

### Použitie env súboru

```bash
podman run --env-file .env myapp:1.0
```

Príklad `.env`:

```env
APP_ENV=dev
APP_PORT=8080
```

---

## Volumes a bind mounty

### Vytvoriť volume

```bash
podman volume create <meno>
```

### Zobraziť volumes

```bash
podman volume ls
```

### Zmazať volume

```bash
podman volume rm <meno>
```

### Použiť volume v kontajneri

```bash
podman run -v <volume>:/cesta/v/kontajneri <image>
```

Príklad:

```bash
podman volume create pgdata
podman run -d --name db -v pgdata:/var/lib/postgresql/data postgres:16
```

### Bind mount priečinka z host systému

```bash
podman run -v /cesta/na/hoste:/cesta/v/kontajneri <image>
```

Príklad:

```bash
podman run -v $(pwd):/app alpine ls /app
```

Na systémoch so SELinux môže byť potrebné pridať `:Z` alebo `:z`:

```bash
podman run -v $(pwd):/app:Z alpine ls /app
```

---

## Siete

### Zobraziť siete

```bash
podman network ls
```

### Vytvoriť sieť

```bash
podman network create <meno_siete>
```

### Zmazať sieť

```bash
podman network rm <meno_siete>
```

### Spustiť kontajner v sieti

```bash
podman run --network <meno_siete> <image>
```

Príklad:

```bash
podman network create appnet
podman run -d --name web --network appnet nginx
```

---

## Pody

Pod je skupina kontajnerov, ktoré zdieľajú sieť. Je to podobný koncept ako v Kubernetes.

### Vytvoriť pod

```bash
podman pod create --name <meno_podu>
```

### Vytvoriť pod s portom

```bash
podman pod create --name webpod -p 8080:80
```

### Spustiť kontajner v pode

```bash
podman run -d --pod <meno_podu> --name <meno_kontajnera> <image>
```

Príklad:

```bash
podman pod create --name webpod -p 8080:80
podman run -d --pod webpod --name nginx nginx
```

### Zobraziť pody

```bash
podman pod ps
```

### Zastaviť pod

```bash
podman pod stop <meno_podu>
```

### Zmazať pod

```bash
podman pod rm <meno_podu>
```

### Zmazať pod aj s kontajnermi

```bash
podman pod rm -f <meno_podu>
```

---

## Kubernetes YAML

Podman vie generovať Kubernetes YAML z kontajnera alebo podu.

### Vygenerovať Kubernetes YAML z kontajnera

```bash
podman generate kube <container>
```

### Uložiť YAML do súboru

```bash
podman generate kube <container> > pod.yaml
```

### Vygenerovať YAML z podu

```bash
podman generate kube <pod> > pod.yaml
```

### Spustiť Kubernetes YAML cez Podman

```bash
podman kube play <subor.yaml>
```

### Zastaviť a odstrániť veci vytvorené cez kube play

```bash
podman kube down <subor.yaml>
```

Toto je užitočné, ak chceš testovať Kubernetes-like deployment lokálne bez plného Kubernetes clusteru.

---

## Registry, login, push

### Prihlásenie do registry

```bash
podman login <registry>
```

Príklad:

```bash
podman login docker.io
```

### Odhlásenie

```bash
podman logout <registry>
```

### Označenie image pre registry

```bash
podman tag <lokalny_image> <registry>/<user>/<image>:<tag>
```

Príklad:

```bash
podman tag myapp:1.0 docker.io/mojuser/myapp:1.0
```

### Push image do registry

```bash
podman push <registry>/<user>/<image>:<tag>
```

Príklad:

```bash
podman push docker.io/mojuser/myapp:1.0
```

---

## Export a import

### Export kontajnera do tar súboru

```bash
podman export <container> > container.tar
```

### Import tar súboru ako image

```bash
podman import container.tar myimage:latest
```

### Save image do tar súboru

```bash
podman save -o image.tar <image>
```

### Load image z tar súboru

```bash
podman load -i image.tar
```

Rozdiel:

- `export/import` pracuje so súborovým systémom kontajnera,
    
- `save/load` zachováva image vrstvy a metadata.
    

---

## Čistenie systému

### Zmazať zastavené kontajnery, nepoužívané siete a dangling images

```bash
podman system prune
```

### Zmazať aj nepoužívané image

```bash
podman system prune -a
```

### Zobraziť využitie miesta

```bash
podman system df
```

### Zmazať nepoužívané volumes

```bash
podman volume prune
```

Pozor: prune príkazy môžu zmazať veci, ktoré ešte budeš potrebovať.

---

## Podman machine

Na macOS a Windows Podman často beží vo virtuálnom Linux stroji cez `podman machine`.

### Inicializovať Podman machine

```bash
podman machine init
```

### Spustiť Podman machine

```bash
podman machine start
```

### Zastaviť Podman machine

```bash
podman machine stop
```

### Zobraziť zoznam machine

```bash
podman machine list
```

### Zmazať machine

```bash
podman machine rm
```

---

## Rootless a rootful režim

Podman môže bežať:

- rootless: bez root práv,
    
- rootful: s root právami.
    

Rootless je bezpečnejší a vhodný na bežné používanie.

### Spustenie ako rootful

```bash
sudo podman ps
```

Kontajnery spustené cez `podman` a cez `sudo podman` sú oddelené. Každý režim má vlastné image, kontajnery a volumes.

---

## Systemd integrácia

Podman vie generovať systemd service súbory.

### Vygenerovať systemd unit pre kontajner

```bash
podman generate systemd --name <container>
```

### Uložiť service súbor

```bash
podman generate systemd --name <container> --files
```

### Použitie s používateľským systemd

```bash
systemctl --user daemon-reload
systemctl --user enable --now container-<meno>.service
```

Aby používateľské služby bežali aj po odhlásení:

```bash
loginctl enable-linger $USER
```

---

## Compose alternatíva

Podman vie často používať Docker Compose projekty cez `podman-compose` alebo cez kompatibilitu s Docker CLI, podľa systému a inštalácie.

Typický príkaz:

```bash
podman-compose up -d
```

Zastavenie:

```bash
podman-compose down
```

Poznámka: Nie všetky Docker Compose projekty fungujú v Podmane bez úprav.

---

## Porovnanie Docker a Podman

|Docker|Podman|
|---|---|
|Používa Docker daemon|Nepotrebuje centrálny daemon|
|Bežne rootful|Často rootless|
|`docker run`|`podman run`|
|`docker build`|`podman build`|
|`docker ps`|`podman ps`|
|Docker Compose je bežný štandard|Podman má `podman-compose` a Kubernetes YAML workflow|

Vo veľa prípadoch funguje rovnaká syntax:

```bash
docker run nginx
podman run nginx
```

---

## Príklad: Nginx lokálne

```bash
podman pull nginx
podman run -d --name web -p 8080:80 nginx
podman ps
podman logs web
```

Otvor:

```txt
http://localhost:8080
```

Zastavenie a zmazanie:

```bash
podman stop web
podman rm web
```

---

## Príklad: PostgreSQL s volume

```bash
podman volume create pgdata

podman run -d \
  --name postgres \
  -e POSTGRES_USER=admin \
  -e POSTGRES_PASSWORD=admin \
  -e POSTGRES_DB=appdb \
  -v pgdata:/var/lib/postgresql/data \
  -p 5432:5432 \
  postgres:16
```

Kontrola logov:

```bash
podman logs -f postgres
```

Pripojenie do kontajnera:

```bash
podman exec -it postgres psql -U admin -d appdb
```

---

## Príklad: vlastná appka

Štruktúra:

```txt
myapp/
├── app.py
├── requirements.txt
└── Containerfile
```

Containerfile:

```Containerfile
FROM python:3.12-alpine

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8080

CMD ["python", "app.py"]
```

Build:

```bash
podman build -t myapp:1.0 .
```

Run:

```bash
podman run -d --name myapp -p 8080:8080 myapp:1.0
```

---

## Najčastejšie workflow

### Stiahnuť a spustiť image

```bash
podman pull nginx
podman run -d --name web -p 8080:80 nginx
podman ps
```

### Build a run vlastného projektu

```bash
podman build -t myapp:1.0 .
podman run -d --name myapp -p 8080:8080 myapp:1.0
podman logs -f myapp
```

### Rebuild po zmene kódu

```bash
podman stop myapp
podman rm myapp
podman build -t myapp:1.0 .
podman run -d --name myapp -p 8080:8080 myapp:1.0
```

### Vyčistenie projektu

```bash
podman stop myapp
podman rm myapp
podman rmi myapp:1.0
```

---

## Rýchla tabuľka príkazov

|Príkaz|Význam|
|---|---|
|`podman --version`|Zobrazí verziu|
|`podman info`|Zobrazí detailné info|
|`podman pull <image>`|Stiahne image|
|`podman images`|Zobrazí lokálne image|
|`podman rmi <image>`|Zmaže image|
|`podman run <image>`|Spustí kontajner|
|`podman run -it <image> sh`|Spustí interaktívny shell|
|`podman run -d <image>`|Spustí kontajner na pozadí|
|`podman run --rm <image>`|Po ukončení zmaže kontajner|
|`podman ps`|Zobrazí bežiace kontajnery|
|`podman ps -a`|Zobrazí všetky kontajnery|
|`podman stop <container>`|Zastaví kontajner|
|`podman start <container>`|Spustí zastavený kontajner|
|`podman restart <container>`|Reštartuje kontajner|
|`podman rm <container>`|Zmaže kontajner|
|`podman rm -f <container>`|Násilne zmaže kontajner|
|`podman logs <container>`|Zobrazí logy|
|`podman logs -f <container>`|Sleduje logy naživo|
|`podman exec -it <container> sh`|Otvorí shell v kontajneri|
|`podman inspect <container>`|Detailné informácie|
|`podman stats`|Spotreba zdrojov|
|`podman build -t name:tag .`|Build imageu|
|`podman volume create <name>`|Vytvorí volume|
|`podman volume ls`|Zobrazí volumes|
|`podman network create <name>`|Vytvorí sieť|
|`podman network ls`|Zobrazí siete|
|`podman pod create --name <name>`|Vytvorí pod|
|`podman pod ps`|Zobrazí pody|
|`podman generate kube <name>`|Vygeneruje Kubernetes YAML|
|`podman kube play <file>`|Spustí Kubernetes YAML cez Podman|
|`podman kube down <file>`|Zastaví veci z Kubernetes YAML|
|`podman system prune`|Vyčistí nepoužívané veci|
|`podman machine init`|Vytvorí Podman VM na macOS/Windows|
|`podman machine start`|Spustí Podman VM|

---

## Časté problémy

### Podman na macOS nevie pripojiť kontajnerový engine

Skús:

```bash
podman machine list
podman machine start
```

Ak machine neexistuje:

```bash
podman machine init
podman machine start
```

### Port nejde otvoriť

Skontroluj:

```bash
podman ps
podman logs <container>
```

Over, či máš správne mapovanie portov:

```bash
-p host_port:container_port
```

Príklad:

```bash
-p 8080:80
```

### Kontajner hneď skončí

Pozri logy:

```bash
podman logs <container>
```

A detail:

```bash
podman inspect <container>
```

Často je problém v tom, že hlavný proces v kontajneri skončí. Kontajner beží len dovtedy, kým beží jeho hlavný proces.

### Permission denied pri mountovaní priečinka

Na Linuxe so SELinux skús:

```bash
podman run -v $(pwd):/app:Z <image>
```

Alebo skontroluj práva súborov na host systéme.

---

## Odporúčané pravidlá

1. Pre vlastné image používaj `Containerfile` alebo `Dockerfile`.
    
2. Nepúšťaj kontajnery ako root, ak to nie je nutné.
    
3. Na dáta používaj volumes, nie súbory uložené iba v kontajneri.
    
4. Na debug používaj `podman logs`, `podman inspect` a `podman exec`.
    
5. Image taguj konkrétnou verziou, napríklad `myapp:1.0`, nie iba `latest`.
    
6. Nepchaj heslá priamo do Containerfile. Používaj env premenné alebo secrets.
    
7. Po testovaní čistite staré kontajnery a image cez `podman system prune`, ale opatrne.
    
8. Na školský DevOps projekt je dobré ukázať aj build, run, volumes, network, healthcheck a deployment cez Kubernetes YAML.
    

---

## Mini checklist pre DevOps projekt


- [ ] Aplikácia má Containerfile
- [ ] Image sa dá buildnúť cez podman build
- [ ] Kontajner sa dá spustiť cez podman run
- [ ] Port je vystavený cez -p
- [ ] Dáta sú uložené vo volume
- [ ] Existuje .env alebo config premenné
- [ ] Existujú logy
- [ ] Existuje health endpoint
- [ ] Existuje Kubernetes YAML
- [ ] Projekt má README s postupom
- [ ] Projekt má cleanup script