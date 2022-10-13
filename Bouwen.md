# Bouwfase

## Introductie
Ik heb de opdracht gekregen om een website te maken voor het ruilen van stekjes/planten, de user story is hier te vinden [kiezen-user-story](https://github.com/Tolga1999/the-client-case/wiki/Analyseren#kiezen-van-een-user-story).
De website is gebouwd met HTML, CSS en Javascript. Verder zijn er gebruik gemaakt van assets op het internet ([pexels.com](https://www.pexels.com/)) en assets van OBA zelf zoals de logo. De website is verder mobile first gemaakt, zo is de mobiele versie iets beter dan de desktop versie.

Voor oplossingen en informatie over HTML, CSS en JS heb ik gebruik gemaakt van de volgende websites: [stackoverflow.com](https://stackoverflow.com/), [w3schools.com](https://www.w3schools.com/), [css-tricks.com](https://css-tricks.com/) en [MDN web docs](https://developer.mozilla.org/en-US/).


## Flow van de website
De website is gebouwd met de volgende pagina's: **index.html -> form.html of donateform.html -> traded.html of donated.html**, de website heeft 5 pagina's met 2 processen en 2 overlays (menu en "kies oba plant").

## Code

### Menu/plantkeuzes
Voor elke pagina heb ik een overlay menu toegevoegd die met een `z-index: 1;` bovenop het hele scherm komt te staan.
``` html
<div class="overlay">
       <div class="buttons">
            <button class="ruilenDoneren" onclick="gaTerug()">Ga terug</button>
            <a class="ruilenDoneren" href="index.html">Home</a>
            <a class="ruilenDoneren" href="html/form.html">Ruilen</a>
            <a class="ruilenDoneren" href="html/donateform.html">Doneren</a>
       </div> 
</div>
```
De `<div class="overlay">` staat standaard uit en wordt aangezet met de onclick JS functie.

_hieronder de HTML en JS code voor het menu:_
``` html
<div class="menu">
     <button id="menuButton" onclick="menuOpen()">Menu</button>
</div>
```

``` js
function menuOpen() {
    overlay.classList.add('overlayOn')
    menuButton.style.visibility = 'hidden'
    menuButton.style.opacity = '0'
    body.style.overflow = 'hidden'
}
```
Het menu staat standaard "uit" in CSS, door te klikken op de knop "Menu" wordt de visibility en opacity van het menu weer op 100% gezet.
``` css
.overlayOn{
    visibility: visible;
    opacity: 1;
}
```
### Upload foto voor ruilen/doneren
Ik wilde een functie toevoegen voor het uploaden van foto's, door het uploaden van foto's kan de online aan Buutcampus Oost laten zien wat voor plantje hij wilt doneren of inruilen. 

Het doneren/ruilen is gemaakt met een `<input type="file">`, image en image text (het zijn 3 lagen: input -> image text -> image). Ik kon de elementen stacken dankzij `z-index` en `position: absolute`.

_De elementen in HTML:_
``` html
<div class="doneerPlantInruilen">
  <p class="doneerText">Wat wil je Doneren?</p>
  <img class="doneerPlant" src="/assets/cactus2.jpg" alt="kiesPlant">
  <input type="file" class="doneerInputKiesPlant" accept="image/png, image/jpeg" onchange="selectedDoneerFile()" required>
</div>
```
_voorbeeld doneerText:_
``` css
.doneerText {
    position: absolute;
    z-index: 1;
    font-size: 2.5rem;
    width: 60%;
    margin: 12vh 0 0 14vw;
    color: #333467;
}
```
_JS functie voor de donated image, de image switched steeds tussen 2 images (het is hard coded en niet een volledig werkende functie):_
``` js
// doneer pagina
function selectedDoneerFile() {
    doneerText.innerHTML = 'Klik nogmaals voor een andere keuze'
    if (doneerPlant.src == 'http://127.0.0.1:5500/assets/cactus.jpg')
        doneerPlant.src = '/assets/plant3.jpg' //hardcoded omdat ik geen local resources kan inladen
    else {
        doneerPlant.src = '/assets/cactus.jpg'
    }
}
```

## Project board en issues
Ik heb voor het eerst met een project board gewerkt, het blijkt heel handig te zijn. Verder heb ik gebruik gemaakt van "issues" zodat ik weet wat er nog gedaan moet worden. Hieronder een foto van het project board en mijn issues:

<img src="https://user-images.githubusercontent.com/112855878/195697021-960518c1-44ed-4e7f-86fc-9092905fd1d8.png" width="49%">
<img src="https://user-images.githubusercontent.com/112855878/195697216-457810c1-ae05-4913-9513-43d93159d3d6.png" width="49%">

## Eindresultaat
Dit is het eindresultaat van mijn website (versie 3). Binnen versie 3 is de positie veranderd van de knoppen, meer functies toegevoegd, er is nog een overlay toegevoegd voor "kies plantje OBA" en de desktop versie is gemaakt.

_Hieronder versie 3:_

<img src="https://user-images.githubusercontent.com/112855878/195705423-e1ff71be-7795-4285-a70e-a31a91db417d.png" width="20%">
<img src="https://user-images.githubusercontent.com/112855878/195705569-98cd9fcb-7260-4c27-9d4b-1e9ebf035c83.png" width="20%">
<img src="https://user-images.githubusercontent.com/112855878/195705598-2038e9a0-4965-498c-9e87-3cf6187ec372.png" width="20%">
<img src="https://user-images.githubusercontent.com/112855878/195705658-27e3de15-acce-4f4c-8ba2-a4bb296f75a5.png" width="20%">
<img src="https://user-images.githubusercontent.com/112855878/195705675-47247cf0-d40b-40c1-985c-073eb8b730f9.png" width="20%">
<img src="https://user-images.githubusercontent.com/112855878/195705717-49a7fe62-e52c-42fe-9730-8f764a581031.png" width="20%">
<img src="https://user-images.githubusercontent.com/112855878/195706136-cc326b70-71c8-49b4-9cd1-eac2c02cbe07.png" width="20%">

_Desktop versie:_

<img src="https://user-images.githubusercontent.com/112855878/195706609-32b44b35-062e-408f-8d72-ed27a5a06221.png" width="50%">

