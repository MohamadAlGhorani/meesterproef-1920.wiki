Nadat we debriefing hebben gehad gegaan we meteen aan de slag. De eerste die we gedaan hebben is het namaken van de huidige flow en de content dynamisch inladen van de data. Dit was onze strategie en aanpak het idee was dat we eerst de huidige flow neerzetten zodat we kunnen testen en kijken wat niet goed was en wat beter kan en hoe we de flow anders kunnen maken. Daarnaast wilden we eerst verdiepen in de data zodat we later de data goed kunnen mangeren. We hebben van de klant csv bestanden gekregen en die hebben we zelf omgezet naar json bestanden.
De data is verdeelt aan meerdere bestanden elke bestand bevat deel van de informatie die we nodig hebben om een complete flow te bouwen.

ticketshop-configuration.json dit bestand bevat het copy van de site en de ID(code) van de artikelen die we nodig hebben op elke stap.
articles.json dit bestand bevat de informatie over de tickets.
expositions-periods.json dit bestand bevat de informatie over de beschikbare tijden van de verschillende rondleidingen.
expositions.json dit bestand bevat informatie over de rondleidingen zelf.

Dus we gebruiken altijd het id(code) om informatie te krijgen over het bepaalde object die we zoeken.
[de Data](https://github.com/Mokerstier/Rijksmuseum-Ticketflow/tree/master/data)

# Rijksmuseum
## Ticket samenstelling
![Ticket selectie](https://github.com/Mokerstier/Rijksmuseum-Ticketflow/blob/master/src/assets/wiki-images/original/ticket_opties.png?raw=true)
## Extra opties
![Extra opties](https://github.com/Mokerstier/Rijksmuseum-Ticketflow/blob/master/src/assets/wiki-images/original/extra_opties.png?=200)
### Extra opties ingevuld
![Extra opties ingevuld](https://github.com/Mokerstier/Rijksmuseum-Ticketflow/blob/master/src/assets/wiki-images/original/extra_opties_ingevuld.png?raw=true)
