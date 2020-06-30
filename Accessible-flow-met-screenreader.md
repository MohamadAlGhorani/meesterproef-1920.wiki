De uitdaging van deze project was in deze stukje. Leuk dat we een goede flow kunnen maken maar hoe kunnen we dat nog helemaal toegankelijk maken voor de mensen die gebruik maken van een screenreader. Screenreaders zijn erg vervelend voor sommige gebruikers en daarom hebben we ervoor gezorgd dat het flow duidelijk, gebruiker vriendelijk en toegankelijk voor de mensen die visueel beperking hebben. We hebben gebruikt gemaakt van de WAI-ARIA HTML 5 attributes. Deze attributes zorgen ervoor dat je als developer de controle heeft over wat de screenreader gaat zeggen tegen de gebruiker. Aan de hand van dat hebben we een volledige nieuwe flow gebouwd die altijd feedforward en feedback geeft aan de gebruiker en die duidelijke acties en instructies geeft over wat de gebruiker op dat moment kan doen en hoe hij dat kan doen.

Ik ga de volgende onderzocht en gebruikte Aria attributen even uitleggen:

1- aria-label
- je kan de ```aria-label=''``` gebruiken om aan de screenreader aan te geven wat hij moet zeggen als de focus op de element zit. De ```aria-label``` neemt ook alles over van de innerHtml van dat element zoals text, afbeeldingen etc..
Dus als je ```aria-label``` gebruikt aan een link dan wordt de alt text van de afbeelding in de ```<a>``` niet gelezen door de screenreader.

2- aria-describedby
- je kan ```aria-describedby="ID"``` gebruiken om extra informatie te geven aan de gebruiker. Mensen die kunnen zien kunnen op de i drukken om extra informatie te krijgen. Maar de gebruiker die visueel beperking heeft kan dat helaas niet makkelijk voor hem. Dus je kunt de extra informatie element een id geven en die id  kan je gebruik om een link te maken tussen de informatie element en de element zelf. 

voorbeeld: 

```
<button aria-label="extra informatie" aria-describedby="text">i</button>
<p id="text">de text die je wilt laten horen aan de gebruiker die op de i button staat</p>
```
3- aria-hidden="true"
je kan deze attribute gebruiken om een element niet toegankelijk te maken voor de screenreader. Zodat je wat onnodige dingen uit de weg haalt. Deze attribute kan niet gebruikt worden op een focusable element. 

4- aria-controls + role en aria-live="polite"
Je kan deze attribute gebruiken om ook een link te maken tussen de element die waarvan de gebruiker iets kan veranderen zoals een dropdown, een checkbox of een radio button met de resultaat die verandert kunnen worden aan de hand van de keuze die de gebruiker maakt zoals prijs en aantal producten etc... je gebruikt het attribute in de element en doe je als waarde de id van de shop-list.

voorbeeld: 

```
<select name"ticketsAmount" aria-controls="shop-list">
</select>

<section id="shop-list">
<output role="status">prijst: $100</output>
<output role="status">Aantal tickets: 2</output>
</section>
``` 
Dus op deze manier elke keer dat je de aantal ticket verandert hebt krijg je te horen wat in je shop list staat en wat is de prijs. Handig toch.

```aria-live="polite"``` is handig om de gebruiker niet veel info geven dat kan heel irritant zijn. Op deze manier laat het lekker rustig en wordt verteld wanneer de gebruiker niet bezig is met andere dingen. dus met aria-live kan je aangeven hoe belangrijk het element is.

aria-current="page"
je kan deze gebruiken op de links ```<a>``` zodat je aan de gebruiker aangeeft waar hij is als hij in de navigatie aan het navigeren is. 

[Link naar een video met screenreader eindresultaat](https://drive.google.com/file/d/1Z6afRlBM9eTW78nkv96u-ky9IYICOvkd/view?usp=sharing)