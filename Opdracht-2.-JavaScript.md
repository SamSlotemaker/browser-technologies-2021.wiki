Sites zonder JavaScript? Bestaan ze nog? 

Verschillende gebruikers hebben JavaScript uit staan, of gebruiken oudere versies van browsers waar bepaalde zaken nog niet worden ondersteund. Letten websites hier nog op? 

## Uitzetten van JavaScript
In de instellingen van de browser kun je JavaScript globaal of per website uitzetten. Een gedetailleerde beschrijving per browser kun je [hier](https://www.computerhope.com/issues/ch000891.htm) vinden. Voor het gemak heb ik een chrome extention waar deze optie wat meer binnen handbereik ligt en waar ik snel kan toggelen, genaamd developer tools. 

## Testen

### Sites die functionaliteiten missen

#### [Full of Life bv](https://fulloflife.nl/shop)

![Schermopname (124)](https://user-images.githubusercontent.com/60625329/110775467-3bb2a700-825f-11eb-8127-9cce06602da8.png)

Wanneer javascript is uitgeschakeld is het op full of life niet meer mogelijk om producten te bestellen, er kan namelijk niks meer aan het winkelmandje worden toegevoegd. Ook werken bepaalde algemene features niet meer, zoals uitklap menu's. 

#### [Degiro](https://degiro.nl)

![Schermopname (125)](https://user-images.githubusercontent.com/60625329/110778979-51c26680-8263-11eb-8d0d-e90ec66397d7.png)

Degiro, een platform waar je aandelen kunt kopen, werkt simpelweg niet wanneer JavaScript uitgeschakeld wordt, ik had eigenlijk verwacht dat de site wel zou werken maar bijvoorbeeld niet meer realtime geupdate wordt, enkel op refresh. 

#### [Coinmarketcap](https://coinmarketcap.com)
![Schermopname (126)](https://user-images.githubusercontent.com/60625329/110779439-d3b28f80-8263-11eb-8dee-804685abbb4f.png)

Op coinmarketcap werken basisfunctionaliteiten nog wel, je kunt wel prijzen zien van cryptomunten, maar bepaalde details als grafieken worden niet meer getoond. Ook dingen als de polls (like, dislike) werken niet meer

#### [Twitter](http://twitter.com)

![Schermopname (127)](https://user-images.githubusercontent.com/60625329/110780272-d06bd380-8264-11eb-81a4-73d43606ca42.png)

Ook twitter heeft geen enkele functionaliteit wanneer JavaScript is uitgeschakeld


### Voorbeelden van sites die perfect lijken te werken

#### [Bol](http://bol.com)
Bol.com kan nog precies waar het voor bedoeld is, producten kopen.

#### [Amazon](http://amazon.nl)
Ook amazon kan nog precies waar het voor bedoeld is, producten kopen.

## Oplossingen

Een oplossing van bovenstaande manieren zou bijvoorbeeld het gebruiken van de juiste html elementen zijn, een uitklap menu dat niet meer werkt zou bijvoorbeeld in de basis gewoon een simpele ```<select>``` kunnen zijn, en vervolgens met css en javascript gestyled kunnen worden naar een mooier menu. Voor een uitklap menu zouden ook dingen als ```<details>``` gebruikt kunnen worden, of gewoon een normaal menu, dat pas met javascript omgezet wordt naar een uitklap menu. 
