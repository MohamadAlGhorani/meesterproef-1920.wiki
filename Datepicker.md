Om een accessible date-picker te maken hebben we het semantisch html ervoor geschreven we gebruikten checkboxes, radiobutton en select element gebruikt zodat het screenreader alles kan goed lezen voor de gebruiker en de gebruiker snel een keuze kan geven.
We gebruikten progressive disclosure om de date-picker te maken. De date-picker bestaan uit meerdere stappen:

- De eerste stap is een beschikbare maand te kiezen (de beschikbare datum komen uit de dataset en het is afhankelijk van de groepsgrootte en de rondleiding keuze). 
We halen de id van de gekozen rondleiding en we doen een filter in de data en we halen alle beschikbare momenten van de data die de ID heeft en die de plekken genoeg heeft voor de groepsgrootte.
Daarna kijken we in deze gefilterd data en halen we de datum eruit en pakken we de maanden en die geven we terug aan de dropdown menu waar de gebruiker een keuze kan maken.

- De tweede stap is om een voorkeur te geven op welke dag wil zou je willen komen? om deze stap zo goed mogelijk te maken hebben we het ook aan de data gekoppeld dus nadat de gebruiker de maand heeft gekozen kijken we in de alle beschikbare momenten van deze maand en halen we daarna alle dag namen op en die geven we terug aan de html als checkbox elementen zodat de gebruiker meerdere voorkeuren kan geven.
dus als maandag niet bestaat in de data dan krijgt de gebruiker dat niet te zien zodat het niet naar een dead end leidt.

- De derde stap is om de datum van de maand te kiezen. Nadat de gebruiker de voorkeur heeft gegeven van een dag halen we vanuit de data van de gekozen maand alle datums van de geselecteerde dag. Dus als de gebruiker maandag als voorkeur geeft krijgt hij/zij alle maandagen van de gekozen maand.

- De vierde stap is om een voorkeur te geven of de gebruiker in de ochtend of de middag de bezoek wil doen.
Om deze stap te maken hebben we alle start tijden nodig van de alle beschikbare momenten van de gekozen datum. Daarna kijken we in de data en doen we een check op de tijden en als er allen beschikbare momenten in de ochtend of in de middag zijn bieden we alleen een keuze. en als er beschikbare momenten zijn op beide ochtend en middag bieden we de beide keuzes.

- de vijfde stap is om de start tijd te kiezen van het bezoek. Nadat de gebruiker de tijdstip heeft gekozen laten we de beschikbare momenten zien van de gekozen tijdstip en dan is het aan de gebruiker om een starttijd te kiezen die hij wilt van de beschikbare momenten.

Deze date-picker is zeker helemaal toegankelijk voor de screenreader gebruikers. We geven aan de screenreader gebruiker hoeveel beschikbare keuzes zijn waarvan hij mag kiezen en we vertellen hem ook hoe hij de keuze kan doen met zijn keyboard. Daarnaast uit onze test blijkt dat een van de testpersonen selecteert met de Enter toets daarom hebben we het ook mogelijk gedaan om met Enter te selecteren en niet alleen met de spatie. De start tijden zitten ook een time html element met een attribute dateTime zodat het goed wordt gezegd door de screenreader. Er is altijd een feedback en feedforward voor de gebruiker en het kan dus nooit mis gaan omdat het zo gebouwd dat het nooit mis kan gaan.