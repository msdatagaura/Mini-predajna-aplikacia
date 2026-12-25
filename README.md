# Mini-predajna-aplikacia
Predajný dashboard je interaktívna HTML aplikácia na analýzu predaja. Dáta exportované z databázy cez DBeaver do CSV ukáže prehľadne ako ukazovatele, tabuľky a graf, aby bolo jasné, čo zarába a čo prerába.

Ako sa používa

V DBeaveri spustíš SQL dotaz a výsledok exportuješ do CSV.
Súbor nahráš do dashboardu, ktorý si ho spracuje priamo v prehliadači.
Dáta filtruješ podľa roka a mesiaca a môžeš prepnúť označenie meny (€ alebo Kč, sumy sa neprepočítavajú).
Tlačidlom Vymazať súbor dáta odstrániš a nahráš iné.

Ukazovatele (KPI)


Tržby	suma za predaný tovar
Náklady	nákupná cena predaného tovaru
Hrubý zisk	tržby mínus náklady
Marža	zisk ako percento z tržieb
Predané kusy	celkové predané množstvo
Priemerná cena za kus	tržby delené počtom kusov
Obrátkovosť zásob	náklady za obdobie delené priemernou hodnotou zásob

Preklikávanie a prehľady

Kliknutím na kategóriu sa dostaneš na jej produkty a kliknutím na produkt na jeho mesačné výsledky. Späť sa vrátiš cez cestu nad tabuľkou.
Tabuľku zoradíš kliknutím na názov stĺpca.
Graf ukazuje tržby a zisk po mesiacoch.
Dva rebríčky zobrazujú 10 najziskovejších a 10 najmenej ziskových produktov podľa hrubého zisku.
