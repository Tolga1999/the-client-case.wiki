# Bouwfase

## Introductie
Ik heb de opdracht gekregen om een website te maken voor het ruilen van stekjes/planten, de user story is hier te vinden [kiezen-user-story](https://github.com/Tolga1999/the-client-case/wiki/Analyseren#kiezen-van-een-user-story).
De website is gebouwd met HTML, CSS en Javascript. Verder zijn er gebruik gemaakt van assets op het internet ([pexels.com](https://www.pexels.com/)) en assets van OBA zelf zoals de logo. De website is verder mobile first gemaakt, zo is de mobiele verse iets beter dan de desktop versie.

Voor oplossingen en informatie over HTML, CSS en JS heb ik gebruik gemaakt van de volgende websites: [stackoverflow.com](https://stackoverflow.com/), [w3schools.com](https://www.w3schools.com/), [css-tricks.com](https://css-tricks.com/) en [MDN web docs](https://developer.mozilla.org/en-US/).


## Flow van de website
De website is gebouwd met de volgende pagina's: **index.html -> form.html of donateform.html -> traded.html of donated.html**, de website heeft 5 pagina's met 2 processen en 2 overlays (menu en "kies oba plant").

## Code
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

## Project board en issues
Ik heb voor het eerst met een project board gewerkt, het blijkt heel handig te zijn. Verder heb ik gebruik gemaakt van "issues" zodat ik weet wat er nog gedaan moet worden. Hieronder een foto van het project board en mijn issues:

<img src="https://user-images.githubusercontent.com/112855878/195697021-960518c1-44ed-4e7f-86fc-9092905fd1d8.png" width="49%">
<img src="https://user-images.githubusercontent.com/112855878/195697216-457810c1-ae05-4913-9513-43d93159d3d6.png" width="49%">