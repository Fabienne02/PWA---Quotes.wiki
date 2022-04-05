**Alle testen zijn uitgevoert op slow 3G** <br>
Voordat ik begon met optimaliseren heb ik een lighthouse test uitgevoerd. In deze bron is te zien dat de performance erg hoog licht. Hierbij reflecteert lighthouse een kleine delay in het inladen door het font(240ms)


![Lighthouse](https://github.com/Fabienne02/PWA---Quotes/blob/main/assets/lighthousev2.jpg)

Hierna ben ik begonnen met optimaliseren in de volgende dingen 
- Font-display: swap
- Compression 
- js defer tag

Hierbij heb ik ook geprobeerd een control header in te stellen, dit beïnvloede mijn snelheid negatief met 0,2-0,4 seconden dus heb ik deze weg gelaten.

![lighthouse V3](https://github.com/Fabienne02/PWA---Quotes/blob/main/assets/lighthousev3.jpg)

in het eindreultaat zie je ook dat de critical paint in laad op 0,4S en hij de pagina geleidelijk inlaad met 0ms blocking tijd.

![lighthouse V3-2](https://github.com/Fabienne02/PWA---Quotes/blob/main/assets/lighthousev3-2.jpg)

Tenslotte heb ik de best practise uitkomsten van lighthouse toegevoegt met als eindresultaat:

![lighthouse V3-2](https://github.com/Fabienne02/PWA---Quotes/blob/main/assets/lighthousev4.jpg)




