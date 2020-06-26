Ik heb deze code review met Joost gedaan en mijn vraag was de volgende: 

Skip een button (alleen voor screenreader). Met WAI ARIA ?

-  Joost was blij met deze vraag omdat het wat anders is. en we hadden het over over wat we eerst hebben geprobeerd ik heb alles wat we geprobeerd hebben aan hem verteld en daarna gaf hij een optie die mogelijk kan zijn om het probleem op te lossen. 
Joost zei dat we ```aria-hidden='true'``` moeten gebruiken op de button. Na de review heb ik het geprobeerd maar het lukte het niet omdat het screenreader de button nog herkent ook als er ```aria-hidden='true'``` op is gezet. Omdat het een focusable element is. 
Dus we hebben de volgende gedaan om het op te lossen we hebben de buttons unaccessible gedaan voor de screenreader door de ```button``` naar een ```div``` te maken zodat het screenreader het niet herkent.