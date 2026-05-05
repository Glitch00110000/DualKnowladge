Hráč bude pri behu využívať staminu.

#### **Ubúdanie staminy:**

1.  Stamina sa bude postupne míňať hneď po stlačení Shiftu počas pohybu pomocou WASD.
2.  Ak hráč stlačí Ctrl aj Shift zároveň, energia sa nebude uberať.

Keď hráčova stamina klesne pod hranicu vyčerpania, rýchlosť behu začne postupne klesať. Ak bude napriek tomu pokračovať v behu, jeho pohyb sa bude ďalej spomaľovať, až sa môže dostať na rýchlosť nižšiu než je štandardná rýchlosť chôdze.

Ak v tomto stave uvoľní Shift a prestane behať, bude sa pohybovať pomalšie ako pri bežnej chôdzi. Po krátkom čase (napríklad po jednej sekunde) sa jeho rýchlosť postupne vráti späť na normálnu rýchlosť chôdze.

Celý stav staminy a zmeny rýchlosti budú graficky znázornené.


#### **Regenerácia staminy:**

1.  Ak hráč nebude držať Shift, teda nebude behať, stamina sa bude postupne regenerovať aj počas bežného pohybu alebo chôdze.
2.  Po uvoľnení Shiftu sa regenerácia staminy okamžite nespustí. Najprv nastane krátka pauza (napríklad 1 sekunda), počas ktorej sa hodnota staminy nemení. Až po uplynutí tejto pauzy sa stamina začne postupne obnovovať


#### **UI staminy:**

Graf staminy bude zobrazený ako horizontálny obdĺžnik v ľavom dolnom rohu obrazovky.

Výplň obdlžníka sa bude meniť v troch farebných úrovniach, ktoré budú vizuálne reprezentovať aktuálnu hodnotu staminy. Každá farba bude označovať iný stav staminy, aby mal hráč okamžitý prehľad o jej aktuálnom stave.

1.  Zelená: Hráč má buď maximálnu staminu, alebo ešte neprekročil hranicu vyčerpania.
2.  Žltá: Hráč prekročil hranicu vyčerpania a jeho rýchlosť začne postupne klesať.
3.  Červená: Hráč behal tak dlho, že jeho rýchlosť klesla pod úroveň rýchlosti chôdze. V tomto stave sa pohybuje pomalšie ako pri bežnej chôdzi.

#### **Technické zaležitosti:**

Systém staminy bude riadený nasledujúcimi premennými:
1.  **Max Stamina** – maximálna hodnota staminy, ktorú hráč môže dosiahnuť.
2.  **Hranica Vyčerpania** - úroveň staminy, pri ktorej sa začne znižovať rýchlosť behu.
3.  **Delay regenerácie** – časová pauza pred začiatkom regenerácie staminy po ukončení behu.
4.  **Rýchlosť ubúdania staminy** – tempo, akým sa stamina znižuje počas behu.
5.  **Rýchlosť regenerácie staminy** – tempo, akým sa stamina obnovuje po začiatku regenerácie.



