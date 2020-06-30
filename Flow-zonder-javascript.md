Een van de voorwaarden van deze project was om het voor iedereen toegankelijk te maken dus ook voor de mensen die hun javascript uitzetten.
Om deze probleem op te lossen hebben we het ook zo gedaan dat het gebruiker ook zonder js een ticket kan bestellen. 
Hiervoor hebben we alles op de server opgeslagen. De server speelt hier de belangrijkste rol. Alles wat javascript ervoor nodig is hebben we het op de server behandeld. Daarnaast moesten we de date-picker-stap naar drie stappen verdelen zodat het hetzelfde effect zal geven met een datum kiezen. de gebruiker krijgt nog steeds alleen maar de beschikbare momenten te zien. We moesten ook niet vergeten dat mensen ook soms terug moeten gaan om iets te veranderen daarom hebben we alles opgeslagen van elke stap. En als iemand al keuze heeft gemaakt blijft het gewoon en kan altijd terug gaan om de keuze te veranderen.

De aanpak was om alles op te vangen in de server. we vangen alles op van de vorige stap en die slaan we op in een variabel. Daarna geven we het weer aan de stap waar we het nodig hebben. In de ejs checken we of er waarde is, als er waarde is laten we het zien anders is het keuze nog leeg.

Voor de date-picker kijken we wat is de groepsgrootte en wat is de rondleiding keuze en filteren we in de data op de server en geven we de maanden klaar terug naar de html in een ```Array```. 

```js
function getExpoMonth(ticketCount, expoID){
    const data = expositionPeriodsJSON
    const dataToUse = []
    const filterData = data.filter(expo => {
        if (expo.ExpositionId === expoID.toUpperCase() && expo.RemainingTIckets >= ticketCount ){
            return expo
        }
    })
    dataToUse.push(filterData)

    const monthData = dataToUse[0].map((expo) => {
        const date = new Date(expo.PeriodStart);
        const month = date.getMonth();
        return month;
      });
      const uniqueMonthArray = getUnique(monthData);

          uniqueMonthArray.sort((a, b) => {
            return a - b;
          });

          const monthNames = {
            "0": "Januari",
            "1": "Februari",
            "2": "Maart",
            "3": "April",
            "4": "Mei",
            "5": "Juni",
            "6": "Juli",
            "7": "Augustus",
            "8": "September",
            "9": "Oktober",
            "10": "November",
            "11": "December",
          };
          const getMonthNames = uniqueMonthArray.map((month) => {
            return monthNames[month];
          });
          const monthObjectsArray = []
          getMonthNames.map((month) => {

            for (let [key, value] of Object.entries(monthNames)) {
              if (value === month) {
                const monthObject = {
                    [key]: month
                }
                monthObjectsArray.push(monthObject)
              }
            }

          });
          return monthObjectsArray
}
```

Daarna als iemand een maand kiest filteren we weer in de data en halen we alle beschikbare dagen van de maand en geven we dat terug klaar naar de html in een Array. 
```js
function getExpoDay(expoID, ticketCount, monthNumber){
    const data = expositionPeriodsJSON
    const dataToUse = []
    const filterData = data.filter(expo => {
        const month = new Date(expo.PeriodStart).getMonth() 
        if (expo.ExpositionId === expoID.toUpperCase() && expo.RemainingTIckets >= ticketCount && month == monthNumber){
            return expo
        }
    })
    dataToUse.push(filterData)
    let daysArray = [];
    let dataToCheck = []
    dataToUse[0].map(expo =>{
        let date = new Date(expo.PeriodStart);
            const dayDate = date.getDate();

            date = String(date).split(" ");
            if (date[0] == "Sun") {
              date = "Zondag";
            } else if (date[0] == "Mon") {
              date = "Maandag";
            } else if (date[0] == "Tue") {
              date = "Dinsdag";
            } else if (date[0] == "Wed") {
              date = "Woensdag";
            } else if (date[0] == "Thu") {
              date = "Donderdag";
            } else if (date[0] == "Fri") {
              date = "Vrijdag";
            } else if (date[0] == "Sat") {
              date = "Zaterdag";
            }

            const day = {
              name: date,
              date: dayDate,
            };

            if (!dataToCheck.includes(dayDate)) {
                dataToCheck.push(dayDate);
                daysArray.push(day);
              }
            
    })
    return daysArray
}
```
Daarna als iemand een dag kiest filteren we nog verder en de data en geven we alle mogelijke starttijden terug aan de html in een Array. 

```js
function getExpoTime(expoID, ticketCount, monthNumber, day){
    const data = expositionPeriodsJSON
    const dataToUse = []
    const filterData = data.filter(expo => {
        const month = new Date(expo.PeriodStart).getMonth() 
        const dayDate = new Date(expo.PeriodStart).getDate()
        
        if (expo.ExpositionId === expoID.toUpperCase() && expo.RemainingTIckets >= ticketCount && month == monthNumber && dayDate == day){
            
            return expo
        }
    })
    dataToUse.push(filterData)
    return dataToUse[0]
}
```

[Video van de flow zonder javascript](https://drive.google.com/file/d/1dV3IDxs-gg50V2rfQWg4o9a91VITOYM-/view?usp=sharing)




