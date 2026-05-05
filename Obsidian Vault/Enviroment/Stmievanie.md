Prechod z dňa do noci sa použije len raz, v úvodných minútach hry, a nebude sa ďalej opakovať ani dynamicky meniť počas gameplayu. Na začiatku hry bude jasné počasie so svietiacim slnkom.

Ak hráč fyzicky prejde trigger (rozťahaný po celej šírke mapy) alebo dokončí konkrétny úkon, scéna sa postupne zotmie na určenú hodnotu. Zároveň sa bude s klesajúcim svetlom zvyšovať hustota hmly.
Na každej úrovni sa svetlo zastaví a ostane stabilné, kým hráč neaktivuje ďalší trigger alebo nedokončí další úkon. Po ďalšom triggere alebo úkonu sa prostredie opäť stmaví na nižšiu hodnotu. Tento proces sa opakuje, až kým nepôjdu spať.

#### Sekvencie:
Znázornenie je v percentách, kde 100 % predstavuje začiatočné denné svetlo a 0 % finálnu tmu.

1.  ==(príbeh)== Začiatok hry. Ešte sa nestmieva -> 100%
2.  ==(úkon)== Ked hráč označí prvý strom -> 100% - 80%
3.  ==(trigger)== Keď hráč prejde okolo bábiky -> 80% - 60%
4.  ==(trigger)== 1-2 metre po hroboch -> 60% - 40%
5.  ==(úkon)== Keď hráč dozbiera paličky -> 40% - 20%
6.  ==(príbeh)== Hráč pôjde spať s tým, že vonku je 20% svetlo. A keď sa zobudí bude 0%, čiže bude finálna noc. Nebude tam žiadne stmievanie nič. Hned potom čo sa hráčovy zatvoria oči, načíta sa finálna noc.