<img width="1919" height="952" alt="image" src="https://github.com/user-attachments/assets/7636d42f-4900-4d70-b10d-2b6d7fae8dc8" />

De website heeft een accessibility van 81. Met 3 main issues die de score naar beneden brengen.

## De slechte uitkomsten
* [user-scalable="no"] is gebruikt in de  "viewport" element voor de maximum scale. Hierdoor heb je geen mogelijkheid om te zoomen binnen de pagina. Je kan bij de content "width=device-width gebruiken.
* De kleuren van de background en foreground hebben niet goeie contrast om de website te lezen. De contrast moet gewijzigd worden in de code, om het leesbaar te maken voor de gebruiker.
* De Koptekstelementen staan ​​niet in een aflopende volgorde. De kopteksten slaan een niveau over. Dit kan je oplossen door de headings op een logische volgorde te plaatsen. Je kan dit aanpassen met Margin

<img width="412" height="719" alt="image" src="https://github.com/user-attachments/assets/b715179a-6884-43aa-b2df-5a8c5e7293a1" />
<img width="413" height="720" alt="image" src="https://github.com/user-attachments/assets/02b32f8d-059e-4512-89ae-7382f34a7b80" />
<img width="413" height="719" alt="image" src="https://github.com/user-attachments/assets/f1f4ca38-8dad-430a-b9cf-0e75f59f4ac4" />


## De goeie uitkomsten
* Er is geen 'area-hidden="true"' in de body. screen readers werken met deze technologie
* Buttons hebben een toegangkelijke naam. Anders geven de screen readers alle buttons dezelfde namen.
* Alle images hebben een alt attribuut. Het is belangerijk dat belangerijke afbeeldingen een alt attribuut hebben.
* De document heeft een <title> element. De <title> is belang voor screen readers om een overzicht van de pagina te maken.
* De html heeft een [lang] attribuut. Zonder dit attribuut kan de screen reader de pagina niet vertalen naar een andere taal, omdat de screen reader dan niet weet in wat voor taal de website is.
* De html heeft een valide lang attribuut. Dus dat er een van de 47 talen is gekozen.
* De form element heeft juiste labels. Dit is vooral belangerijk voor de form, dat de screen readers dit goed kunnen lezen.
* Links hebben een waarneembaar naam. Dit zorgt voor een betere navigatie
* Lists hebben alleen een `<li>` element.
* Binnen de `<li>` elementen zitten alleen `<ul>`, `<ol>`, `<menu>`
* De plekken waar je interactie op de website kan maken zijn groot en hebben voldoende ruimte.
* De teksten binnen de alt attribuut zijn kort.

## Keyboard navigatie test
Voor de keyboard navigatie test is van belang dat ik op de website zonder mijn muis te gebruiken kan navigeren op de website. Hier vond ik een belangerijke probleem. De navigatie werkt wel, maar ik zie niet op mijn scherm dat de geselecteerde interactie. Normaal krijg je een border op de item waarmee je gaat interacteren, maar hier is dat niet het geval.
<img width="956" height="952" alt="image" src="https://github.com/user-attachments/assets/68a80e3f-c007-4ca0-a12b-b0b2979bb4bf" />
In de foto boven ben ik op de 'Bekijk vacatures' maar ik zie geen duidelijke notatie van dat ik naar de vacatures website ga.

## Screenreader test
De schermlezer reageert goed op tabnavigatie. De basis van de toegankelijkheid is dus in orde.

## Interactive elements test
Wat er al goed is:
* De site heeft een contactformulier (velden Naam, Email, Bericht, knop “Versturen”) op de homepage en op de contactpagina (zie “Verstuur een bericht”).
* Er zijn links en menu’s (Home, Vacatures, Contact).
* Er is gebruik van de LiveChat-widget (“Chat with us”) wat een interactief element is.
* De pagina gebruikt semantische titels en secties (koppen).

Wat mogelijk een probleem is:
* De knoppen links hebben geen duidelijke naam vind ik.
* Invoer velden zonder label

## headings and landmarks test
De H1 t/m H5 zijn soms niet netjes genest en worden zonder context gebruikt op de website