**

Interactable System predstavuje súbor herných mechaník zameraných na interakciu hráča s objektmi v hernom svete. Tento systém pokrýva najmä detekciu interaktívnych objektov, spúšťanie udalostí, aktiváciu animácií, zmenu kurzora, prácu s inventárom a manipuláciu s objektmi.

Jadrom systému je jednotný Raycast-based, ktorý zabezpečuje konzistentnú detekciu objektov pred hráčom. Systém zároveň spravuje príslušné UnityEvents, mení vizuálny stav kurzora podľa typu dostupnej interakcie a poskytuje hráčovi kontextové informácie prostredníctvom používateľského rozhrania.

Pri každej dostupnej interakcii sa v ľavom dolnom rohu obrazovky zobrazí jednoduchá UI legenda vo forme textu. Legenda bude umiestnená na čiernom pozadí s alfa gradientom, aby bola čitateľná, ale zároveň vizuálne nenarúšala atmosféru hry.

Pri implementácii základného jadra systému je potrebné počítať s tým, že rôzne typy interakcií budú hráčovi zobrazovať odlišné textové inštrukcie. Texty musia byť preto jednoducho nastaviteľné priamo na konkrétnych interaktívnych objektoch alebo cez príslušnú konfiguračnú vrstvu systému.

**

Player interact:
1.  Take and Drop
2.  Značenie stromov
3.  [[Sadnutie si na gauč, kresla a stoličky v chate]]
4.  [[Zapnutie a Vypnutie svetla v chate]]
5.  Zapalenie a zhasnutie lampáša
6.  [[Rozloženie a zapalenie ohniska]]
7. [[Take and Drop]]