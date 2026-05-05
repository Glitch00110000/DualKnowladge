Keď hráč príde ku gauču, kreslu alebo stoličke, namieri na daný objekt a stlačí **E**, spustí sa animácia sedenia.

#### **Ako si hráč bude môcť sadnúť?**
Pred každým sedacím objektom (gauč, kreslo, stolička) sa nachádza trigger. Keď hráč vstúpi do tohto triggeru a zároveň namieri na miesto určené na sedenie, zobrazí sa mu možnosť sadnúť si pomocou klávesy **E**.

#### **Ako postaviť/urobiť trigger?**
Trigger bude postavený len tesne pred miestom, skade sa dá sadnúť. (gauč, kreslo, stolička) Tým je myslené to, že keď hráč stlačí klávesu E, tak aby sa rovno spustila animácia sadnutia si. Tým pádom nebude treba hráča posúvať v prestore len preto, aby sme ho pripravili pre animáciu sadnutia si.

#### **Ako bude vyzerať animácia?**
Hráč keď stlačí klávesu E, tak bude k objektu (gauč, kreslo, stolička) postavený predkom a pozerá sa dole.
Animácia by mala hráča plynulo otočiť s tým, že sa camear pozerá mierne dole a zároveň mu postupne znižovať výšku tela , spočiatku veľmi pomali, a ku koncu rýchlejšie, aby pohyb pôsobil prirodzene.

Príklad: ![[SadnutieSiUkazka.mp4]]
