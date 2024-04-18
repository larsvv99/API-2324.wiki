# Styling, veranderingen en handige tips
Deze week ben ik aan de slag gegaan met de styling van de website. Ik had al een klein beetje styling lokaal staan en wilde dat nu implementeren in het project. Tijdens deze week ben ik ook tegen een aantal dingen aangelopen. Zoals het moeilijk kunnen vinden van dingen in mijn CSS. Het positioneren van dingen en het gebruiken van de juiste html elementen.

<img width="1792" alt="Scherm­afbeelding 2024-04-18 om 17 39 37" src="https://github.com/larsvv99/API-2324/assets/112852815/ab03ecef-a8d1-4c71-a114-a7daeb0343f6">
<img width="1791" alt="Scherm­afbeelding 2024-04-18 om 17 40 00" src="https://github.com/larsvv99/API-2324/assets/112852815/31875faf-cf49-49ad-99d6-9d0ab96d83d0">

## Code

### HTML(Liquid)
In de html/liquid zijn een aantal dingen aangepast, zo gebruik ik geen `a` elementen meer om zo de styling van de site aan te passen. Eerst wilde ik namelijk met `a` elementen en de `:target` gaan werken om zo de platen uit de album te laten komen. Cyd zei tegen mij dat het handiger zou zijn om met buttons en events te gaan werken. Dat heb ik dus gedaan. Ook ben ik verschillende gegevens gaan inladen in het document. Ik had hier moeite mee om de juiste aanroeping te gebruiken en hier dit heeft dan ook wat tijd gekost omdat ik er niet heel snel uit kwam.

<img width="1131" alt="Scherm­afbeelding 2024-04-18 om 17 15 28" src="https://github.com/larsvv99/API-2324/assets/112852815/cbeb92b7-c804-4f34-9a41-67e32c036229">

### CSS
Cyd heeft mij ook benadrukt dat het werken met classes en id's veel lekkerder en handiger werkt. Omdat ik dit niet gewent was vanuit het vak CSS ben ik dit een beetje gaan vermijden. Ik zie achteraf dat het wel echt makkelijker werkt en ik de code ook zo beter begrijp. Ook het gedeelte in Javascript. Wat ik daarnaast ook ben gaan doen is de css structuur gelijk maken aan het html bestand. Dus de volgorde in html is nu dan ook hetzelfde in CSS. Nesting en het gebruik maken van classes zie je goed terug in de code hieronder.

<img width="468" alt="Scherm­afbeelding 2024-04-18 om 17 20 28" src="https://github.com/larsvv99/API-2324/assets/112852815/00a36815-9a46-4c21-8430-a02a56c73b6d">

### Javascript
Ook heb ik Javascript nog wat gecodeerd het eerste stukje is om te zorgen dat er een classlist wordt toegevoegd aan de article zodat ik met styling aan de bak kan gaan. Deze zet ik op het article zodat ik dan ook alles daarin kan stylen wanneer dit actief is.

<img width="643" alt="Scherm­afbeelding 2024-04-18 om 17 36 01" src="https://github.com/larsvv99/API-2324/assets/112852815/71382bf4-ecd2-488b-9b29-4c0bfbb2d59e">

Dan heb ik nog een functie geschreven dat wanneer je op de play knop drukt de plaat gaat draaien. Ook wordt hierbij de het plaatje van de play button vervangen door een pause button.

<img width="670" alt="Scherm­afbeelding 2024-04-18 om 17 35 51" src="https://github.com/larsvv99/API-2324/assets/112852815/f61e5819-7736-4bc9-bfd9-1563caf121ca">

## Wat ga ik doen?
* Evt. nog een extra detailpagina
* Mobile ontwerp
* Opslaan naar localstorage knop (favorieten)
* Album refresh knop
* Extra details