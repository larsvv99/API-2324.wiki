# Verbinding maken met de Spotify API en weergeven van random albums
Voor dit project heb ik ervoor gekozen om een JavaScript-verbinding te maken met de Spotify API. Mijn doel was om random albums op te halen en deze weer te geven op een webpagina. Daarnaast wilde ik een interactief ontwerp toevoegen waarbij gebruikers de albumhoezen kunnen 'afspelen'.

## Verbinding maken met de Spotify API
Het maken van een verbinding met de Spotify API bleek uitdagend vanwege de beperkte documentatie. De beschikbare documentatie gaf niet altijd voldoende informatie om de benodigde endpoints en methoden te begrijpen. Ik heb verschillende bronnen geraadpleegd om de juiste aanpak te vinden.

Na het bestuderen van de beschikbare informatie en enkele tests uit te voeren, slaagde ik erin om een succesvolle verbinding tot stand te brengen met behulp van de beschikbare endpoints van de Spotify API.

## Ophalen van random albums
Met de verbinding met de Spotify API kon ik een functie schrijven om random albums op te halen. Ik maakte gebruik van de beschikbare endpoints om willekeurige albums te selecteren uit de enorme verzameling van Spotify. Deze albums werden vervolgens verwerkt en weergegeven op mijn webpagina.

## Ontwerp van de gebruikersinterface
Terwijl ik werkte aan de functionaliteit van het ophalen van albums, begon ik ook met het ontwerpen van de gebruikersinterface. Ik creëerde een lokaal designconcept waarbij de albums op een aantrekkelijke manier werden gepresenteerd. Elke albumhoes bevatte informatie zoals de titel en de artiest.

Een van de unieke kenmerken van mijn ontwerp was de mogelijkheid voor gebruikers om op de albumhoezen te klikken en ze 'af te spelen'. Dit voegde een interactief element toe aan de gebruikerservaring en gaf de gebruikers de mogelijkheid om direct naar de muziek te luisteren.

## Code

### HTML (Liquid)
Mijn plan was om een `ul` vol met `li` te laden om telkens 20 verschillende albums in te laden(20 is de max.). Ik ben alleen eerst begonnen om te kijken of de code die ik heb geschreven zou werken. 

<img width="641" alt="Scherm­afbeelding 2024-04-18 om 16 34 42" src="https://github.com/larsvv99/API-2324/assets/112852815/71a68b5c-5fa7-4fcc-9d69-f791cea068fd">

### CSS
Ik heb qua styling nog weinig code en is meer een focuspunt voor volgende week. Toch heb ik al wel een kleine opzet gemaakt lokaal om te kijken hoe ik dit zou doen. Hier zie je al enigszins het concept terug.

<img width="1789" alt="Scherm­afbeelding 2024-04-18 om 16 37 29" src="https://github.com/larsvv99/API-2324/assets/112852815/8873ce1e-3ba5-40a3-9a0b-56fa5a488921">
<img width="1792" alt="Scherm­afbeelding 2024-04-18 om 16 37 41" src="https://github.com/larsvv99/API-2324/assets/112852815/b814e6a3-93df-4cb1-88f9-8a007be8c5ad">

### JS
Zoals ik eerder heb verteld is Javascript het voornaamste geweest wat ik deze week heb gedaan.

**Connectie met spotify API**

**.env**
Om gebruik te maken van de Spotify API heb je een Client_id en Client_secret nodig om een token op te halen. Met deze token heb je een uur toegang tot deze API. Dat heb ik op deze manier gedaan. Ik maak gebruik van een .env file om te zorgen dat mijn gegevens die ik gebruik om de token aan te vragen niet zichtbaar zijn voor anderen en dus niet onder mijn naam de API gebruiken/misbruiken.

<img width="637" alt="Scherm­afbeelding 2024-04-18 om 16 25 41" src="https://github.com/larsvv99/API-2324/assets/112852815/c9eda6cc-2fb7-4b91-8497-443e339a5b8c">

**Random album ophalen**
Voor het ophalen van random albums ben ik eerst met de album link van de spotify API gaan werken, ik kwam erachter dat het hiervoor lastig is om random albums op te halen, aangezien je met deze link juist specifieke links binnenhaalt. Hierdoor kreeg ik het idee om een rits aan albums id's op te nemen in mijn JS-bestand om deze dan telkens random te laden. Zie de eerste afbeelding.

<img width="467" alt="Scherm­afbeelding 2024-04-15 om 11 32 12" src="https://github.com/larsvv99/API-2324/assets/112852815/1f4fe471-2ddd-4c48-8b52-664068d154e9">

Uiteindelijk kwam ik erachter dat je met de search link elke keer 20 albums kan ophalen, je kan bijvoorbeeld zoeken op een letter die in een titel zit en de de offset de de hoeveelste pagina eigenlijk randomizen. Daarvoor heb ik twee functies geschreven zodat je elke keer een andere letter zoekt en ook elke keer een andere offset gebruikt hierdoor haal ik telkens andere muziek op.

<img width="914" alt="Scherm­afbeelding 2024-04-15 om 11 32 36" src="https://github.com/larsvv99/API-2324/assets/112852815/6e91260f-7595-42af-b307-6efc4ae06b6e">

## Wat ga ik doen?
- Stylen met CSS
- Inladen met styling
- Details inladen
- Responsive maken