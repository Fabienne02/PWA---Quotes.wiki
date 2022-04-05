**Alle testen zijn uitgevoert op slow 3G** <br>
Voordat ik begon met optimaliseren heb ik een render path test gedaan, Hier is te zien dat de pagina vanaf 1ms, al ingeladen word vanaf de cache. De totale load time is 290ms. 


![Critical render path](https://github.com/Fabienne02/PWA---Quotes/blob/main/assets/waterfall-loading.jpg)

Hierna ben ik begonnen met optimaliseren in de volgende dingen 
- Font-display: swap
- Compression 
- js defer tag

Hierbij heb ik ook geprobeerd een control header in te stellen, dit beïnvloede mijn snelheid negatief met 0,2-0,4 seconden dus heb ik deze weg gelaten.
Het eindresultaat:

![waterfall v2](https://github.com/Fabienne02/PWA---Quotes/blob/main/assets/waterfall-loadingV2.jpg)

Hierbij is de loading tijd gedaald naar 230ms
