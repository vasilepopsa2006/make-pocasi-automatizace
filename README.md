# Denní teplota do tabulky (Make.com)

Tohle je moje první automatizace v Make.com. Chtěl jsem si vyzkoušet, jak se
v Make propojují služby, tak jsem udělal něco jednoduchého: každé ráno v 8:00
si scénář stáhne aktuální teplotu z veřejného API Open-Meteo a zapíše ji
do Google tabulky.

API vrací JSON, ze kterého beru čas a teplotu. Datum si ještě převádím
do českého formátu, aby v tabulce bylo 8. 12. 2026 a ne 2026-12-08T20:30.

![Scénář v Make](scenar.png)

![Tabulka](tabulka.png)

## Když si to chcete vyzkoušet

Udělejte si v Google Sheets tabulku a do prvního řádku napište Datum a Teplota.
V Make pak vytvořte nový scénář a přes tři tečky dole naimportujte soubor
blueprint.json (Import Blueprint).

V kostičce Google Sheets si potom musíte vybrat svůj Google účet a svoji
tabulku, protože ty moje jsem ze souboru odstranil. Pak stačí dát Run once
a podívat se do tabulky.

Pokud chcete teplotu z jiného města, stačí v URL u kostičky HTTP přepsat
latitude a longitude na souřadnice toho místa.
