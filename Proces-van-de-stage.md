# Introductie

Tijdens deze stageperiode werk ik bij het bedrijf Qwinsoft B.V. aan een ERP product genaamd: OVO-vision. Ik ben verantwoordelijk voor het verbeteren en versnellen van de test omgeving die Qwinsoft gebruikt. OVO-vision is geschreven in de programmeer taal AL binnen de omgeving Business Central. 

# Project Plan

## Set up

Om een goed begin te maken met mijn project plan heb ik informatie vanuit mijn project voorstel gebruikt als basis voor mijn project plan. In de eerste dagen heb ik geprobeerd zo veel mogelijk vragen te beantwoorden zodat ik niet te lang vast hing op stukken. Ik merkte dat de scope die ik had gesteld samen met het bedrijf te vaag was, dus heb ik verdere vragen gesteld aan mijn stagebegeleider en product owner (Verder PO genoemd).

## Scope

Mijn scope bestond eerst uit: Integratie tests verbeteren, database veranderen en unit tests maken. Maar hieruit kwamen veel vragen: Hoeveel integratie tests? wanneer is het af? Hoeveel unit tests? Waar moeten deze aan voldoen? Wat houdt database veranderen in? etc.

Ik heb daarom een korte interview gehad om hier verder op in te gaan. De resultaten daarvan zijn natuurlijk te vinden in mijn project plan maar benoem ik hier opnieuw. Het is de bedoeling dat ik de integratie tests niet allemaal verbeter en ik hoef ze ook niet helemaal te verbeteren. Dit zou gewoon te lang duren. Hetzelfde geld voor unit tests maken, ik kan niet een 100% code coverage bereiken. Het bedrijf kan dat zelfs niet bereiken om dat de applicatie gewoon zo groot is of omdat bepaalde delen dat niet toe staan. Dus heb ik als tweede scope uitgewerkt dat de focus blijft op kern functionaliteit in specifiek, dat integratie tests alleen binnen een dag klaar moeten zijn met runnen, er een nieuwe manier van test-data is, en dat unit tests binnen 10 minuten klaar moeten zijn met hierbij een blauwdruk om nieuwe unit tests te maken. Op deze manier kan het bedrijf zonder mij verder, en hoef ik niet alles te dekken.

Het database gedeelte was mij nog onduidelijk, en dus heb ik hier ook vragen over gesteld. Ik hoef alleen een basis database op te zetten die gebruikt kan worden in de toekomstige tests. 

Nadat ik deze scope had verduidelijkt, heb ik de rest van mijn project plan afgerond en ingeleverd bij de docent voor feedback. 

# Onderzoek

## Deelvragen

Nadat ik mijn project proposal had ingeleverd ben ik direct doorgegaan met mijn onderzoek. Ik heb het zo opgesteld dat ik van heel breed en vaag, langzaam naar heel klein en duidelijk ga. Op deze manier probeer ik het probleem in de code te vinden, zodat als ik aan de slag kan ik direct aan het goede ga werken in plaats van rondzoeken naar wat ik wil gaan doen. 

Ik heb hiervoor een interview uitgevoerd om deelvraag 1 te beantwoorden, dit is te vinden [hier](https://github.com/Coen-Donk/Semester-5-portfolio/wiki/Onderzoeksverslag-Automated-testing-Qwinsoft-B.V.#1-wat-zijn-de-huidige-problemen-en-bottlenecks-binnen-de-bestaande-testomgeving-die-opgelost-moeten-worden-om-effici%C3%ABntie-te-verbeteren-en-aanpassingen-in-de-software-grondiger-te-testen).

Na deelvraag 1 te hebben beantwoord, ben ik direct doorgegaan met deelvraag 2 beantwoorden. Het eerste gedeelte van Best, good and bad practices was niet heel lastig aangezien ik van mijn bedrijf 's mentor een boek had gekregen specifiek over automated testing in Business Central. Ik heb daar al feel good en bad practices uit kunnen leren. Ik liep wel vast op het gedeelte van A/B testing daarentegen. Dit kwam grotendeels omdat ik niet zo goed wist wat ik wou testen. Ik had een plan waar ik mee door ben gegaan, maar merkte al snel op dat mijn samples om te testen gewoon te klein zijn om mee te werken. Ik besloot daarom om te vragen of ik in de test omgeving van OVO-vision mocht kijken/werken om zo een betere A/B omgeving op te zetten. 

Nadat ik toegang kreeg tot de omgeving begon ik onderzoek te doen in de bestaande tests die er geschreven waren. Ik had moeite met begrijpen wat er precies getest werd en vroeg Bart om hulp. Bart heeft mij uiteindelijk uit dat sommige tests inderdaad niks testen. Ze liepen alleen door het proces heen om te testen of er geen error tegenkwam. Sommige onderdelen werden zelfs dubbel getest. De tests die ik had bekeken waren integration tests, en unit tests waren er niet echt. Een start was opgezet in een ander project maar daadwerkelijke unit tests waren er nog niet. 

Ik heb deze informatie in mijn onderzoek opgeschreven en adviezen geconcludeerd in mijn onderzoek. Die kan gevonden worden in mijn onderzoeksverslag die hierboven al benoemt is. Ik merkte dat ik wat problemen had met deelvraag 4 te beantwoorden, en stapte daarom naar Dennis om wat meer informatie te vragen over hoe de mock-data nu gebruikt wordt en wat er uiteindelijk gevraagd wordt. 


***

### Programmeren tussen onderzoek

Om het programma beter te begrijepn, en zodat ik niet alleen maar met verslagen bezig ben, ga ik alvast een start maken in de data generator die gevraagd wordt door het bedrijf. Hiervoor heb ik aan dennis extra duidelijkheid gevraagd over wat ik precies moet maken. extra informatie staat [hier](https://github.com/Coen-Donk/Semester-5-portfolio/wiki/Onderzoeksverslag-Automated-testing-Qwinsoft-B.V.#interview-2). maar in het kort heb ik een strain generator aangemaakt, die ook alle benodigde informatie voor een strain aanmaakt bijvoorbeeld animal item en food item. 

Nadit afgemaakt te hebben kreeg ik al wat feedback van Dennis. Ik moet consequenter zijn in mijn code. bij dezelfde variable schrijf ik het soms wel met hoofdletter en soms niet, ik moet proberen om dat consequent te houden en dus alleen hoofdletter (als dat nodig is, er zijn uitzonderingen). Daarnaast moet ik oppassen met de grote van code of text die ik gebruik. Ik kan niet zo maar text[20] gebruiken, ik moet controleren of dit ook de gewenste grote is en zo nodig aanpassen als dat het niet is. 

Als laatste moet ik meer gebruik maken van de "Random" library. Ik had eerst nog wel code ge hardcoded (bv code = 'A1') in de generator terwijl het mogelijk is om dat te genereren. Dit is meer een kwestie van de libraries beter kennen en onderzoeken. 

Dennis heeft zelf aanpassingen gemaakt op mijn generator, die gebruikt in de tests en het werkte wel. hij heeft onderzoek gedaan of de toevoeging van de generator ook echt impact heeft op de snelheid van de tests in het geheel. 

In de tussentijd kon ik doorgaan met werken aan de data generator. Ik moest voor de strain een strain estimate grade out genereren, wat moeilijker was dan simpelweg een strain genereren. Dit omdat de strain estimate grade out meer data zou moeten bevatten voor 20 weken, en de estimate grade out bestaat uit een sales en grade variant, die van elkaar verschillen. Dit heb ik dezelfde dag afkunnen krijgen en in een pull request naar de correcte branch gestuurd. 

Hierna ben ik verder gegaan met mijn onderzoek die ik kort hierna heb afgerond. Extra informatie is te vinden in het onderzoeksverslag. 

### Programmeren buiten onderzoek

Ik vroeg hierna aan Dennis wat de prioriteit kreeg binnen de data generator, en hij kwam met een ander voorstel. Dat ik een nieuwe app maak die een codeunit bevat die een basis opzet geeft aan de Business Central omgeving qua OVO-Vision data wanneer de app geïnstalleerd wordt. Hiervoor moest ik ook gebruik maken van Docker. 

Na overleg met dennis over welk onderdeel van de tests prioriteit kreeg in het genereren van data ben ik doorgegaan met het genereren van de Call Codes. Hier is wel een misverstand ontstaan. ik begreep dat ik aan de test moest werken zodat deze gegenereerd werd. Ik heb daarom Call code lists en worksheets aangemaakt in de data generator. Deze onderdelen werden al gegenereerd daarentegen. Ik heb gelukkig in snelle tijd alle aanpassingen kunnen weghalen en de nieuwe data generator onderdelen toegevoegd. 

hierna heb ik ook de data generator verplaatst naar de nieuwe app zodat de generator al geactiveerd wordt zodra de extensie geïnstalleerd wordt. 


