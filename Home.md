## Analyseren
In het begin van het project heb ik onderzoek gedaan naar Node.js. Ik heb voor dit project al bekeken wat Node inhield, wat het kon en hoe het werkte. Hier was ik blij mee toen het project begon. Ik heb de leertaak geforked van FDND en ik ben begonnen met het project. Het was even wennen om gebruik te maken van de terminal maar gelukkig ben ik hier snel uitgekomen. 

Door een lokale server te starten heb ik het voorbeeldvisitekaartje live op mijn computer kunnen zetten. Daarna heb ik mijn eigen visitekaartje in de files gezet zodat deze hierna live stond. 

Door kritisch te kijken naar mijn eerste visitekaartje ben ik tot de conclusie gekomen dat deze zeker een redesign nodig heeft. Hier ben ik vervolgens onderzoek naar gaan doen. Ik heb inspiratie gezocht op internet. 

## Ontwerpen
In de ontwerpfase ben ik druk bezig geweest met het opzoeken van inspiratie. Ik heb meerdere websites bekeken om om mijn creatieve brein aan te zetten. Uiteindelijk ben ik in Adobe Illustrator schetsen gaan maken. Ik heb veel verschillende fonts onder elkaar gezet, kleurgebruik getest en animaties uitgeschreven. 


## Bouwen 
Het bouwen van deze website was erg leuk, ik kon al mijn creativiteit er in kwijt en ben los gegaan met animaties. Ik wilde graag een animatie maken die altijd door bleef gaan en voor heel lang niet hetzelfde zou blijven. Doordar ik op mijn vorige project wat kritiek had gekregen dat ik de animaties met GSAP had gedaan terwijl dat ook met CSS mogelijk was ben ik bij het intro van mijn website losgegaan met CSS animaties. De blokken heb ik door middel van deze code laten animeren. 

```CSS
@keyframes infinite-resize {
  0% {
    -webkit-transform: scale(1);
    transform: scale(1);
    background-color: rgb(92, 108, 255);
  }

  50% {
    -webkit-transform: scale(2);
    transform: scale(2);
    background-color: rgb(239, 142, 133);

  }

  100% {
    -webkit-transform: scale(1);
    transform: scale(1);
    background-color: rgb(92, 108, 255);

  }
}
```

Van dit soort animaties heb ik er erg veel toegepast in mijn website.

## Integreren
Uiteindelijk heb ik GSAP geintegreerd om mijn overgang naar mijn nieuwe pagina te maken en alles in te laten vliegen. GSAP kun je inladen via het script hieronder.

```Javascript
    <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.11.4/gsap.min.js"></script>
```

Verder heb ik mijn data ingeladen vanuit de API die door school is gemaakt. 









