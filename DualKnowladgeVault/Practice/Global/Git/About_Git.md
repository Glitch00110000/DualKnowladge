#git
#global
#nmacik

## Popis

Git je distribuovaný verzovací systém. Používa sa na sledovanie zmien v súboroch, návrat k starším verziám, prácu vo vetvách a spoluprácu cez vzdialené repozitáre ako GitHub, GitLab alebo Bitbucket.

---

## Základná syntax

```bash
git <príkaz> [možnosti]
```

Príklad:

```bash
git status
git add .
git commit -m "Initial commit"
```

---

## Základné pojmy

|Pojem|Význam|
|---|---|
|Repository / repo|Projekt sledovaný Gitom|
|Working directory|Aktuálne súbory v priečinku|
|Staging area / index|Miesto, kam sa pripravia zmeny pred commitom|
|Commit|Uložený bod histórie projektu|
|Branch|Samostatná vetva vývoja|
|Remote|Vzdialený repozitár, napríklad GitHub|
|Clone|Stiahnutá kópia repozitára|
|Merge|Spojenie vetiev|
|Rebase|Preskladanie commitov na inú základňu|
|HEAD|Aktuálna pozícia v histórii|

---

## Vytvorenie alebo stiahnutie repozitára

### Vytvorenie nového Git repozitára

```bash
git init
```

Vytvorí v aktuálnom priečinku nový Git repozitár.

### Stiahnutie existujúceho repozitára

```bash
git clone <url>
```

Príklad:

```bash
git clone https://github.com/user/project.git
```

---

## Kontrola stavu

### Zobrazenie stavu repozitára

```bash
git status
```

Ukáže zmenené, nové, zmazané a staged súbory.

### Skrátený stav

```bash
git status -s
```

---

## Pridávanie zmien

### Pridať konkrétny súbor do staging area

```bash
git add subor.txt
```

### Pridať všetky zmeny

```bash
git add .
```

### Pridať všetky zmeny vrátane zmazaných súborov

```bash
git add -A
```

### Pridať zmeny interaktívne

```bash
git add -p
```

---

## Commitovanie

### Vytvorenie commitu

```bash
git commit -m "Správa commitu"
```

### Commit so všetkými sledovanými zmenami

```bash
git commit -am "Správa commitu"
```

Pozor: funguje len na už sledované súbory. Nové súbory treba najprv pridať cez `git add`.

### Oprava posledného commitu

```bash
git commit --amend
```

### Oprava správy posledného commitu

```bash
git commit --amend -m "Nová správa"
```

---

## História

### Zobrazenie histórie commitov

```bash
git log
```

### Skrátená história

```bash
git log --oneline
```

### História s vetvami

```bash
git log --oneline --graph --all
```

### Zobrazenie konkrétneho commitu

```bash
git show <commit_hash>
```

---

## Rozdiely medzi zmenami

### Zobraziť neupravené staged zmeny

```bash
git diff
```

Ukáže rozdiel medzi working directory a staging area.

### Zobraziť staged zmeny

```bash
git diff --staged
```

### Rozdiel medzi dvoma commitmi

```bash
git diff <commit1> <commit2>
```

---

## Vetvy

### Zobraziť vetvy

```bash
git branch
```

### Vytvoriť novú vetvu

```bash
git branch <nazov_vetvy>
```

### Prepnúť sa na vetvu

```bash
git switch <nazov_vetvy>
```

Starší spôsob:

```bash
git checkout <nazov_vetvy>
```

### Vytvoriť a hneď prepnúť vetvu

```bash
git switch -c <nazov_vetvy>
```

Starší spôsob:

```bash
git checkout -b <nazov_vetvy>
```

### Premenovať aktuálnu vetvu

```bash
git branch -m <novy_nazov>
```

### Zmazať vetvu

```bash
git branch -d <nazov_vetvy>
```

### Násilne zmazať vetvu

```bash
git branch -D <nazov_vetvy>
```

---

## Spájanie vetiev

### Merge vetvy do aktuálnej vetvy

```bash
git merge <nazov_vetvy>
```

Príklad:

```bash
git switch main
git merge feature-login
```

### Rebase aktuálnej vetvy na inú vetvu

```bash
git rebase <nazov_vetvy>
```

Príklad:

```bash
git switch feature-login
git rebase main
```

Merge zachová históriu vetvenia. Rebase vytvorí čistejšiu lineárnu históriu, ale mení históriu commitov.

---

## Vzdialené repozitáre

### Zobraziť remotes

```bash
git remote -v
```

### Pridať remote

```bash
git remote add origin <url>
```

### Zmeniť URL remote repozitára

```bash
git remote set-url origin <url>
```

### Odstrániť remote

```bash
git remote remove origin
```

---

## Push, pull, fetch

### Poslať zmeny na remote

```bash
git push
```

### Prvý push novej vetvy

```bash
git push -u origin <nazov_vetvy>
```

Príklad:

```bash
git push -u origin main
```

### Stiahnuť zmeny a rovno ich zlúčiť

```bash
git pull
```

### Stiahnuť zmeny bez zlúčenia

```bash
git fetch
```

### Stiahnuť všetky remote vetvy

```bash
git fetch --all
```

---

## Undo a opravy

### Zrušiť zmeny v súbore

```bash
git restore <subor>
```

### Zrušiť všetky lokálne nezacommitované zmeny

```bash
git restore .
```

### Odstrániť súbor zo staging area

```bash
git restore --staged <subor>
```

### Vrátiť sa na konkrétny commit bez prepísania histórie

```bash
git revert <commit_hash>
```

Vytvorí nový commit, ktorý zruší zmeny vybraného commitu.

### Reset na predchádzajúci commit, ale nechať zmeny v súboroch

```bash
git reset --soft HEAD~1
```

### Reset na predchádzajúci commit a nechať zmeny ako unstaged

```bash
git reset --mixed HEAD~1
```

### Tvrdý reset, zmaže zmeny

```bash
git reset --hard HEAD~1
```

Pozor: `git reset --hard` môže zmazať lokálne zmeny.

---

## Stash

Stash dočasne odloží rozrobené zmeny.

### Uložiť zmeny do stashu

```bash
git stash
```

### Uložiť stash s popisom

```bash
git stash push -m "popis"
```

### Zobraziť stash zoznam

```bash
git stash list
```

### Obnoviť posledný stash a odstrániť ho zo stash zoznamu

```bash
git stash pop
```

### Obnoviť stash, ale nechať ho v zozname

```bash
git stash apply
```

### Zmazať konkrétny stash

```bash
git stash drop stash@{0}
```

### Zmazať všetky stash záznamy

```bash
git stash clear
```

---

## Tagy

### Zobraziť tagy

```bash
git tag
```

### Vytvoriť jednoduchý tag

```bash
git tag v1.0
```

### Vytvoriť anotovaný tag

```bash
git tag -a v1.0 -m "Verzia 1.0"
```

### Poslať tag na remote

```bash
git push origin v1.0
```

### Poslať všetky tagy

```bash
git push --tags
```

### Zmazať lokálny tag

```bash
git tag -d v1.0
```

### Zmazať remote tag

```bash
git push origin --delete v1.0
```

---

## Práca so súbormi

### Odstrániť súbor z Gitu aj z disku

```bash
git rm <subor>
```

### Odstrániť súbor z Gitu, ale nechať ho na disku

```bash
git rm --cached <subor>
```

### Presunúť alebo premenovať súbor

```bash
git mv <stary_nazov> <novy_nazov>
```

---

## .gitignore

Súbor `.gitignore` určuje, ktoré súbory Git nemá sledovať.

Príklad:

```gitignore
# Systémové súbory
.DS_Store
Thumbs.db

# Dočasné súbory
*.tmp
*.bak

# Build výstupy
build/
dist/
```

Ak už Git súbor sleduje, samotné pridanie do `.gitignore` ho neodstráni z histórie. Treba použiť:

```bash
git rm --cached <subor>
```

---

## Git LFS

Git LFS sa používa na veľké binárne súbory, napríklad videá, obrázky, modely, zvuky alebo archívy.

### Inštalácia a zapnutie Git LFS

```bash
git lfs install
```

### Sledovanie typu súborov cez LFS

```bash
git lfs track "*.png"
git lfs track "*.mp4"
git lfs track "*.zip"
```

Tým sa upraví alebo vytvorí súbor `.gitattributes`.

### Zobraziť sledované LFS pravidlá

```bash
git lfs track
```

### Zobraziť LFS súbory v repozitári

```bash
git lfs ls-files
```

### Stiahnuť LFS objekty

```bash
git lfs pull
```

### Stiahnuť všetky LFS objekty

```bash
git lfs fetch --all
```

### Po clone repozitára s LFS

```bash
git lfs install
git lfs pull
```

---

## Konfigurácia Gitu

### Nastaviť meno

```bash
git config --global user.name "Tvoje meno"
```

### Nastaviť email

```bash
git config --global user.email "email@example.com"
```

### Zobraziť konfiguráciu

```bash
git config --list
```

### Nastaviť default branch na main

```bash
git config --global init.defaultBranch main
```

### Nastaviť editor

```bash
git config --global core.editor "nvim"
```

---

## Submoduly

Submodul je repozitár vložený v inom repozitári.

### Pridať submodul

```bash
git submodule add <url> <cesta>
```

### Inicializovať submoduly po clone

```bash
git submodule update --init --recursive
```

### Aktualizovať submoduly

```bash
git submodule update --remote
```

---

## Čistenie repozitára

### Zobraziť nesledované súbory, ktoré by sa zmazali

```bash
git clean -n
```

### Zmazať nesledované súbory

```bash
git clean -f
```

### Zmazať nesledované súbory aj priečinky

```bash
git clean -fd
```

Pozor: `git clean` maže súbory, ktoré Git nesleduje.

---

## Diagnostika

### Kto naposledy zmenil riadky v súbore

```bash
git blame <subor>
```

### Nájsť commit, ktorý spôsobil chybu

```bash
git bisect start
```

Potom sa označuje dobrý a zlý commit:

```bash
git bisect bad
git bisect good <commit_hash>
```

Ukončenie:

```bash
git bisect reset
```

### Kontrola integrity repozitára

```bash
git fsck
```

---

## Najčastejšie workflow

### Nový projekt

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin <url>
git push -u origin main
```

### Bežná práca

```bash
git status
git add .
git commit -m "Popis zmeny"
git push
```

### Práca vo vetve

```bash
git switch -c feature-nazov
git add .
git commit -m "Add feature"
git push -u origin feature-nazov
```

### Aktualizácia lokálneho repozitára

```bash
git pull
```

### Bezpečnejšia aktualizácia s kontrolou

```bash
git fetch
git status
git log --oneline --graph --all
```

---

## Riešenie konfliktov

Pri merge alebo rebase konflikte Git označí problémové súbory.

### Postup

```bash
git status
```

Otvor konfliktný súbor. V ňom budú značky podobné:

```txt
<<<<<<< HEAD
Tvoja verzia
=======
Druhá verzia
>>>>>>> branch-name
```

Ručne vyber správnu verziu, odstráň značky a potom:

```bash
git add <subor>
git commit
```

Pri rebase:

```bash
git add <subor>
git rebase --continue
```

Zrušenie merge:

```bash
git merge --abort
```

Zrušenie rebase:

```bash
git rebase --abort
```

---

## Užitočné aliasy

### Pridanie aliasov

```bash
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.sw switch
git config --global alias.br branch
git config --global alias.cm commit
git config --global alias.lg "log --oneline --graph --all"
```

Použitie:

```bash
git st
git lg
```

---

## Nebezpečné príkazy

Tieto príkazy treba používať opatrne:

```bash
git reset --hard
git clean -fd
git push --force
git rebase
git filter-repo
git lfs migrate
```

### Bezpečnejšia verzia force pushu

```bash
git push --force-with-lease
```

Je bezpečnejší ako `git push --force`, pretože skontroluje, či remote vetvu medzičasom nezmenil niekto iný.

---

## Rýchla tabuľka príkazov

|Príkaz|Význam|
|---|---|
|`git init`|Vytvorí nový repozitár|
|`git clone <url>`|Stiahne repozitár|
|`git status`|Ukáže stav zmien|
|`git add .`|Pridá zmeny do staging area|
|`git commit -m "msg"`|Vytvorí commit|
|`git log --oneline`|Ukáže históriu|
|`git diff`|Ukáže rozdiely|
|`git branch`|Ukáže vetvy|
|`git switch <branch>`|Prepne vetvu|
|`git switch -c <branch>`|Vytvorí a prepne vetvu|
|`git merge <branch>`|Spojí vetvu do aktuálnej|
|`git rebase <branch>`|Preskladá vetvu na inú základňu|
|`git remote -v`|Ukáže vzdialené repozitáre|
|`git fetch`|Stiahne info z remote bez mergu|
|`git pull`|Stiahne a zlúči zmeny|
|`git push`|Pošle zmeny na remote|
|`git stash`|Dočasne odloží zmeny|
|`git restore <file>`|Vráti zmeny v súbore|
|`git restore --staged <file>`|Vyberie súbor zo staging area|
|`git reset --soft HEAD~1`|Zruší commit, zmeny nechá staged|
|`git reset --hard HEAD~1`|Zruší commit aj zmeny|
|`git revert <commit>`|Bezpečne zruší commit novým commitom|
|`git tag`|Práca s tagmi|
|`git clean -fd`|Zmaže nesledované súbory a priečinky|
|`git lfs install`|Zapne Git LFS|
|`git lfs track "*.ext"`|Nastaví LFS pre typ súboru|

---

## Odporúčané pravidlá

1. Commituj menšie logické zmeny.
    
2. Píš zrozumiteľné commit správy.
    
3. Pred pushom skontroluj `git status`.
    
4. Nepoužívaj `git reset --hard`, ak nevieš presne, čo robíš.
    
5. Na veľké binárne súbory používaj Git LFS.
    
6. Do repozitára nedávaj heslá, tokeny ani súbory s tajnými údajmi.
    
7. Pred merge alebo rebase si ulož zmeny commitom alebo stashom.
    
8. Pri tímovej práci radšej používaj `git push --force-with-lease` namiesto `git push --force`.