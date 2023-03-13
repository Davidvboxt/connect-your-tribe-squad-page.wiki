Welcome to the connect-your-tribe-squad-page wiki!

## Analyseren
Mijn eerste stap voor dit project is het analyseren van de opdracht. We begonnen met het opschrijven van alle ideeën die we konden verzinnen voor een squad page. De Ideeën verdeelde we op in 2 vakken: exact en ambigue. Elke teamleed koos vervolgens 1 idee uit die ze uiterlijk uit gingen werken. Ik koos voor het idee lengte. Mij leek het namelijk leuk om een overzicht pagina te maken van alle klasgenoten op basis van hun lengte. De hoogte van de div waarin de klasgenoten inzitten is verschillend van elkaar afhankelijk van hun lengte.


![schets-1](https://user-images.githubusercontent.com/112856021/221172208-c43b6f9c-6ed3-4a8c-ba26-4f0298deae98.jpg)


## Ontwerpen
Mijn 2de stap is het ontwerpen van mijn project. Dit zorgt ervoor dat ik een duidelijker beeld krijg van hoe mijn eindresultaat eruit zou komen zien. Eerst bedenk ik met mijnteam verschillende ideeën voor een squad page. Dit deden we door 6 ideeën te schetsen. Uit die 6 schetsen kies ik de beste uit. Nummer 2 werd uiteindelijk de winnaar. Vervolgens ging ik de gewonnen schets verder uitbreiden door een nieuwe schets te maken waarin breakpoint, css, html en js in verwezen staat. Hierdoor krijg ik meer zelfverzekerdheid in hoe ik het moet gaan bouwen, doordat ik al heb geschetst hoe ik belangrijkste kenmerken in mijn code moet bouwen.  


![schets-2](https://user-images.githubusercontent.com/112856021/221176030-4420dba9-0363-40ad-bebf-9229356c6fed.jpg)


![schets-3](https://user-images.githubusercontent.com/112856021/221176361-cf77b162-8597-4cd8-a49b-926f3841ffdc.jpg)


![schets-4](https://user-images.githubusercontent.com/112856021/221176363-c727469b-d0d0-4498-8641-0e5ac13a908d.jpg)


## Bouwen
Om ervoor te zorgen dat ik alle visitekaartjes kan laten zien is een loop het meest efficiente om te gebruiken. De loop zorgt er namelijk voor dat alle gegevens uit de datebase word gehaald. Dit deed ik doormiddel van een forEach loop, op deze manier: <% squad.members.forEach(member=> { %>. In de loop zorge ik ervoor hoe ik mijn visitekaartje aan de hand van html eruit zou moeten zien. De visitekaartje is gemaakt in een artical. In de artical plaats ik aan de linker kant een <ul> die de lengte van de persoon in de visitekaartje laat zien. Rechts daarvan komt de avatar van de persoon. Dit deed ik met de code <% if (member.avatar) { %>. Deze code haalt de avatar van de persoon uit de datebase en laat die alleen zien als de persoon een avatar heeft. Als de persoon dat niet heeft komt er een default placeholder te voorschijn. 

![image](https://user-images.githubusercontent.com/112856021/224700326-0c86677a-192c-46ae-b342-5a75cef967c9.png)

## Integreren
Ik heb mijn website live gezet op Cyclic. Daarmee kregen wij een random gegenereerde url. De website is hier te bekijken: https://joyous-deer-shoulder-pads.cyclic.app/?squad=squad-b-2022

## Testen
Voor het testen heb ik de Lighthouse test gedaan. Als resultaat heb ik de cijfer 94 behaalt. Het enigste aandachtspunt dat ik kreeg was dat een lang attribuut ontbrak in de html element. Dit heb ik aangepast naar een lang=nl attribuut.

![image](https://user-images.githubusercontent.com/112856021/224702301-1d2ec96e-6b54-41f7-bfec-12d016d075d9.png)

