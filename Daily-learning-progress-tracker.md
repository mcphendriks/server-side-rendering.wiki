# Daily progress tracker

Voor het dagelijks reflecteren heb ik de STAR-methode gebruikt om zicht te krijgen in mijn leerproces en eigen handelen. 
Voor sprint 8 moet ik bewijslast ophalen voor deze gedragscriteria:

- C: Je luistert en vraagt door, neemt wat een ander zegt serieus
- C: Je kan ontwerpkeuzes, eigen ideeën en producten begrijpelijk overbrengen aan belanghebbenden
- P: Je combineert aangeboden principes en conventies op het gebied van frontend, interface design en vormgeving om een passende oplossing voor een opdrachtgever te realiseren
- L: Je volgt aangeboden internationale ontwikkelingen in het vakgebied

## WEEK ONE 

***

### Day 1 | 06-maart 2023** Time: 11:00 tot 17:00 (6 uur)

***

**Gedrag criteria voor debriefing: Probleemoplossend vermogen: Je analyseert een vraag en volgt de aangeboden oplossingsrichting.**


Vandaag heb ik samen met medestudenten en de opdrachtgever gewerkt aan het project voor de buurtcampus. We hebben een interface inventory gemaakt en een selectie gemaakt van relevant studentenwerk uit semester 1. Daarnaast heb ik geanalyseerd welke content uit de REST API kan worden gebruikt voor de geselecteerde user stories. 

Om miscommunicatie te voorkomen heb ik een debriefing geschreven voor de opdrachtgever. Vervolgens heb ik de ontwikkelomgeving van Node klaargezet met behulp van de instructies in deze [Link](https://www.youtube.com/watch?v=ENrzD9HAZK4). Dit heeft mij geholpen om beter te begrijpen hoe ik de installatie zelf kan uitvoeren en klaarzetten. In de commando line heb ik zowel install express en install EJS uitgevoerd om te installeren. 

Tijdens het installatieproces heb ik een aantal problemen ondervonden, zoals het niet kunnen ophalen van de package.json. Om dit op te lossen heb ik het npm init commando uitgevoerd om een bestand aan te maken in de projectmap. En ontstond er een error in de terminal die aangaf deze dat ik een type" module" ontbreek. Type: "module" is nodig om de Node module in te laden.

_ERROR INSTALLATIE PROCES_

<img width="500" alt="Screenshot 2023-03-06 at 18 13 45" src="https://user-images.githubusercontent.com/106346778/223370261-faba9208-0ba3-4bf8-8cf6-434b5b87bf95.png">

<img width="500" alt="Screenshot 2023-03-06 at 18 13 45" src="https://user-images.githubusercontent.com/106346778/223496813-d5353704-310a-4b1c-862b-5790988c8c80.png">

Server-side V.S Client-side

<img width="500" alt="Screenshot 2023-03-06 at 16 13 59" src="https://user-images.githubusercontent.com/106346778/223496832-69a265c2-825c-472f-96fe-23e8c794e6dc.png">


Web-design inventory inspo

<img width="500" alt="Screenshot 2023-03-07 at 18 14 32" src="https://user-images.githubusercontent.com/106346778/223497978-c05cb158-9bc6-4ec8-a8b0-8db3d3656247.png">

Code-design inventory inspo

<img width="500" alt="Screenshot 2023-03-07 at 18 15 00" src="https://user-images.githubusercontent.com/106346778/223497993-e69db1d0-131a-4777-802e-0e741c115263.png">

"Ik heb vandaag een inspiratiebord voor webdesign gemaakt om ideeën op te doen voor mijn pagina van de Buurtcampus. Bovendien heb ik animatie-inspiratie voor de code toegevoegd, die ik wil gebruiken voor mijn ontwerp. Vervolgens ben ik begonnen met het maken van lo-fi schetsen om te zien wat ik wil bouwen, en ik heb dit gedeeltelijk uitgewerkt in Figma."

Ik heb besloten om voor schets 1 te gaan en overweeg nog wat aanpassingen te maken met betrekking tot de juiste lay-out. Hoewel ik tevreden ben met het overzicht van de plantenpagina, ben ik nog steeds aan het twijfelen over de indeling van andere pagina's. Bovendien ondervond ik wat moeilijkheden bij het kiezen van de juiste lay-out en het implementeren van de technische functies in de code."


### Day 2 | 07-maart 2023** (13:00 tot 17:00 (4 uur)

***

 _**Gekke dingen maken dinsdag.**_     

***
   

**Situatie:** 
Vandaag in de les van Cyd hebben we geleerd hoe we een text-moving animation scroll trigger mouse moving animation kunnen namaken van deze [website]( https://mercurestudio.com/)

**Actie:**
Na de les heb ik een kort onderzoek uitgevoerd over hoe ik GSAP kan installeren en heb ik nieuwe "properties" onderzocht die Cyd heeft gebruikt

 - **Wat is GSAP?** 
GSAP is een animatie library die je animatie workflow versnelt door het toevoegen van kleine JavaScript-bestanden via het platform GreenSock. Met GSAP kun je eenvoudig en snel complexe animaties maken en uitvoeren (https://greensock.com/docs/v3/Installation).

- **GSAP Installatie**
GSAP kan op verschillende manieren worden geïmporteerd. In de les hebben we GSAP geïmporteerd door een scripttag te gebruiken in de HTML. Omdat we met Node.js werken, heb ik hieronder ook de stappen beschreven om GSAP via NPM te installeren:

``` 
Stap 1: Open de terminal
Stap 2: Ga naar de map waar je je project wilt maken.
Stap 3: typ commando: npm install gsap
stap 4: Importeer GSAP in je JavaScript-bestand 
```
"In de afbeelding staat een voorbeeld van de animatie plugins die je kunt importeren door de bijbehorende code te kopiëren en in je project te plakken, of door de plugin sectie "module/npm" te bundelen met de rest van je JavaScript-code. 
<img width="881" alt="Screenshot 2023-03-09 at 09 55 14" src="https://user-images.githubusercontent.com/106346778/223970727-e3aca524-0f30-4065-a5e6-f52aa073fa30.png">

Scroll trigger animation scrips
```
<script src="https://cdn.jsdelivr.net/npm/swiper@8/swiper-bundle.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.11.4/gsap.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.11.4/ScrollTrigger.min.js"></script>
```

GSAP Materiaal: 

- [Wat is gsap?](https://www.youtube.com/watch?v=-riXBjDfvOw)
- [Green sock](https://greensock.com/docs/v3/Installation)
- [GSAP Learn](https://www.youtube.com/watch?v=m6PDUIF24v4)
- [Start with Gsap](https://greensock.com/get-started/)
- [Cyd code ehbo lesje](https://github.com/Sidstumple/fdnd-ehbo-lesje/blob/main/mercure.html)

Deze properties zijn nieuw voor mij (les Cyd): 

1. JS: _Markers: true_ = Laat zien waar de animatie begint en eindigd. 
2. CS: cubic-bezier() is een functie en kan gebruikt worden met de volgende properties: animation-timing-function en transition-timing-function. Cubic-bezier() heeft vier punten P0, P1, P2 en P3. P0 en P3 zijn het begin en einde van de curve. P0 is (0, 0) en is de starttijd en beginstatus, P3 is (1, 1) en vertegenwoordigt de eindtijd en eindstatus.
[Cubic bezier library](https://cubic-bezier.com/#.17,.67,.2,.77)

Vandaag heb ik inspiratie opgedaan vanuit webdesign miro-boards en ideeën geschetst. Daarnaast heb ik ook een kleurenpalet gemaakt en de gekozen schetsen verder uitgewerkt in Figma.

Ideeen schetsen:
<img width="500" src="https://user-images.githubusercontent.com/106346778/223985489-2d5c3abf-c476-443a-bc41-74c9fe2aa571.jpg">

<img width="500" src="https://user-images.githubusercontent.com/106346778/223985460-048ee7b3-40be-4bbd-8e56-21ce5e3be891.jpg">

Figma design: 

<img width="429" alt="Screenshot 2023-03-09 at 10 55 08" src="https://user-images.githubusercontent.com/106346778/223986763-dee008ac-0ac6-4a23-a798-5115444b4448.png">

Kleurenpalet: 

<img width="500" alt="Screenshot 2023-03-09 at 10 55 29" src="https://user-images.githubusercontent.com/106346778/223986880-6eddead4-6c1a-44d5-8a01-9db5a60e2ca1.png">



### Day 3 | 08-maart 2023** (13:00 tot 17:00 (4 uur)

**Situatie:**
Vanwege de workshop van vanochtend heb ik besloten om de design werkzaamheden voorlopig opzij te zetten en me te concentreren op het in kaart brengen van de pagina structuur en het opdelen van de HTML in Ejs. 

**Actie:**
Om bovenstaand te bereiken heb ik een sitemap en een wireframe gemaakt om een overzicht te krijgen van welke pagina's aan elkaar gekoppeld moeten worden. In het wireframe heb ik groen gemarkeerd welke data ik uit de API kan halen en rood aangegeven welke code ik hiervoor zal gebruiken. Hierbij heb ik rekening gehouden met de user stories. 

**Resultaat:**

Side-map:

<img width="500" alt="Screenshot 2023-03-09 at 10 29 21" src="https://user-images.githubusercontent.com/106346778/223979259-969114db-6834-4e5f-8c11-5c098c2bda98.png">

Wireframe:

<img width="500" src="https://user-images.githubusercontent.com/106346778/223983218-ba8d77a5-3404-414b-a82e-baa1a51d3b3b.jpg">

Set-up HTML code: 
```
 <!-- Stekjes cards in een foreach loop -->
    <% stekjes.forEach(stekjes=> { %>
        <article class="leaf-cards" aria-label="Beschikbaar stekje">
            <ol>
                <ul>
                    <li></li>
                    <li></li>
                    <li></li>
                    <li></li>
                </ul>
            </ol>

            <img src="/" alt>
            <div class="leaf-cards-content">
                <h2>
                    <%= stekjes.naam %>
                </h2>
                <p>
                    <%= stekjes.aanmelddatum %>
                </p>
                <p>hagasgasgasgas</p>
                <button>Reserveer</button>
            </div>


        </article>
        <% }) %>
```

**Reflectie**:
De focus lag vandaag voornamelijk op het ontwikkelen van de benodigde code om klaar te zijn voor de sprint review op vrijdag. Dit betekende dat het afmaken van het design niet mogelijk was omdat het efficiënter was om aan de code te werken. Ik heb daarom mijn tijd besteed aan het opstellen van een gedetailleerde planning en het opdelen van de code in verschillende taken, zodat ik me kan concentreren op de belangrijkste onderdelen om op tijd klaar te zijn voor de sprint review.



### Day 4 | 08-maart 2023** (11:00 tot 16:00 (4 uur)

**Situatie:**
De planning voor vandaag:

<img width="360" alt="Screenshot 2023-03-09 at 11 27 57" src="https://user-images.githubusercontent.com/106346778/223997275-96fc6aa6-3649-48d8-b0eb-62065f8dfb00.png">

**Taak/actie:**
Vandaag heb ik het Figma design afgerond en de breakdown schets afgemaakt en vervolgens een begin stukje gemaakt aan de nav-bar en kaartjes. 
Ik merk dat ik het style met css nog best lastig vindt om het werkelijke design uit te werken. 

**Reflectie/resultaat:**

### Day 4 | 08-maart 2023** (10:00 tot 13:00 (3 uur)

**Situatie:**
Refactoring van de mijn code en van medeklasgenoten.

**Taak/actie:**
Tijdens de code review heb ik moet ik letten op een aantal practices, onder andere: 

JS best practices Code: Naamgeving, Consistentie, DRY, Var, let, const, For loop vs for Eacho, InlineCSS in JSo,Cache elementen in variabelen
-  Naamgeving: EN, Omschrijft het wat er in opgeslagen staat, camelCase
- Consistentie Code: Semicolons, Emptylines, “...”  ||  ‘....’
- DRY: Het gevoel dat het slimmer kan, Gevoelig voor fouten, Ben je jezelf aan het herhalen?
- Var, let, const: BRON + mini research var let const 
- For loop vs forEach: wat is het verschil -> klein onderzoekje 
- Zie onderstaande voorbeelden voor best practices: 

<img width="250" alt="Screenshot 2023-03-13 at 09 19 18" src="https://user-images.githubusercontent.com/106346778/224645053-db5c6902-ed2d-4348-8356-68d476e5ca27.png">

<img width="250" alt="Screenshot 2023-03-13 at 09 19 10" src="https://user-images.githubusercontent.com/106346778/224645059-b9a74acf-6d49-4e49-8423-541f8d4397bb.png">

<img width="250" alt="Screenshot 2023-03-13 at 09 19 32" src="https://user-images.githubusercontent.com/106346778/224645039-1c2d9063-530e-4dc3-965b-0a2565ec79dc.png">




**Reflectie/resultaat:**

_opdracht: lijst best practices sprint 1_ 
Naamgeving: passende naamgeving, consistentie kebab-case V.S camelcase. geen onnodige ID gebruiken
DRY: custom properties voor een DRY-code
Toegankelijkheid
Semantische HTML
Don't use css in html
elegante oplossingen 
Responsive design
Nesting
Gebruik maken van em rem 
Pseudo element
Const let var

_Code review studenten_

Ingeschoten issues bij medestudenten:
Issues mijn repository: 

Wat heb ik geleerd en wat kan ik beter doen? 

## WEEK TWO 

***

### Day 6 | 13-maart 2023** 

**Situatie:**

<img width="250" alt="Screenshot 2023-03-13 at 09 32 22" src="https://user-images.githubusercontent.com/106346778/224648061-4c518d9b-61df-4c87-abe8-a5395ffac2cf.png">

**Taak/actie:** 


**Reflectie resultaat:**

### Day 8 | 15-maart 2023** 

<img width="300" alt="Screenshot 2023-03-15 at 11 26 25" src="https://user-images.githubusercontent.com/106346778/225281778-d695220f-3226-4b51-9f1b-99c2b2c467b0.png">

https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Attributes/aria-expanded
Semantiche HTML 
-Refactor navigation bar: in plaats van een div met class "toggle-knop" een button element gebruikt met een aria-label om de toegankelijkheid en semantiek te verbeteren.

Refactor CSS: 
Variabelen aangepast in plaats van hard-coderende kleuren gebruiken en globaal te gebruiken, zodat ik het later style makkelijk kan aanpassen.

Combineer selectors: In plaats van .nav-link ul en .nav-link li te gebruiken heb ik ze gecombineerd .nav-link > ul > li. Dit maakt uw CSS  gemakkelijker leesbaar.

Lighthouse test: 
<img width="500" alt="Screenshot 2023-03-15 at 14 13 03" src="https://user-images.githubusercontent.com/106346778/225319442-23cd9cc0-e587-4601-aa95-823fbf44fce7.png">

<img width="400" alt="Screenshot 2023-03-15 at 14 14 49" src="https://user-images.githubusercontent.com/106346778/225319870-03fd8b2a-bd68-4070-9b12-cb1bbd769827.png">

<img width="400" alt="Screenshot 2023-03-15 at 14 34 42" src="https://user-images.githubusercontent.com/106346778/225325086-30b7c6d2-d1bf-4f86-90af-cb9ea12ffa82.png">

Handmatige test aanpan:

Aanpak
Begin met het testen van de website met je keyboard, zoals beschreven in het artikel "How To Do an Accessibility Review - Start with the keyboard"

Test de website met een screenreader, zoals beschreven in het artikel "How To Do an Accessibility Review - Try it with a screen reader"

Test de interactive elements en headings and landmarks van de website, zoals beschreven in het artikel "How To Do an Accessibility Review"





