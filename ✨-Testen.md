**Tijdens het testen, hebben wij bepaalde doelen opgesteld. Denk hierbij aan dat de website responsive goed werkt. De website moet op verschillende browsers goed werken. Hierbij hebben wij de [The A11Y Checklist](https://www.a11yproject.com/checklist/) erbij gepakt en een aantal browsers die tegenwoordig vaak gebruikt worden. Denk hierbij aan Safari, Google Chrome, FireFox etc.**

## 📝 A11Y Project

## 🌐 Browsers
Tijdens het browser testen zijn we een aantal dingen tegen gekomen:

De animaties van buttons op een mobiele scherm werken niet zoals op een desktop scherm. De animatie is dat wanneer je op een button klikt wordt de button groter en wanneer je er met de muis vanaf gaat is de button weer in zijn originele grootte. Op een mobiel wordt de button wel groter wanneer je erop klikt, maar gaat de button niet naar de originele grootte wanneer je van de button af klikt. Dit was getest in de Safari browser op de iphone 6. Op Google Chrome op de iphone 6 doet hij het wel. Dan gaat de animatie wel weg als je nog een keer op het scherm drukt.

<img src="https://user-images.githubusercontent.com/69635977/143866201-5ab5fe37-742e-444c-932e-1a86d73d4a08.png" alt="Knop van talen die groot blijft op mobiele scherm" width="500">

<img src="https://user-images.githubusercontent.com/69635977/143866295-bc23bd34-e2de-4532-9eeb-06139a864b80.png" alt="Knop van bekijk de app die groot blijft op mobiele scherm" width="600">

## 🏖️ Lighthouse
### 🖥️ Desktop:
**Score voor verbetering**
![Lighthouse Score Desktop](https://raw.githubusercontent.com/JustinLung/saml-zelftestapp-campaign-website/main/docs/lighthouse_desktop.png)

### Accessibility en Performance
Bij het testen van Lighthouse, zijn we erachter gekomen dat de website een goeie accessibility heeft. Helaas heeft de website nog geen goeie performance. Dit kan verbeterd worden door het volgende: 

- De otf fonts te veranderen naar een font dat alle browsers beschikt.
- Images een width en een height bevatten

Verder waren er wat problemen met de hosting van Github, waardoor de website een minder goeie performance heeft.

### Best Practices
De website maakt geen gebruik van HTTPS. Alle sites moeten worden beschermd met HTTPS, zelfs sites die geen gevoelige gegevens verwerken. Dit omvat het vermijden van gemengde inhoud, waarbij sommige bronnen via HTTP worden geladen, ondanks dat het eerste verzoek via HTTPS wordt verzonden. HTTPS voorkomt dat indringers knoeien met of passief luisteren naar de communicatie tussen uw app en uw gebruikers, en is een vereiste voor HTTP/2 en veel nieuwe webplatform-API's.

### SEO
Het enigste wat ontbreekt voor de SEO is dat het html document heeft nog geen meta description heeft. Metabeschrijvingen kunnen worden opgenomen in zoekresultaten om de pagina-inhoud goed samen te vatten.

### 📱 Mobile: 
**Score voor verbeteringen**
![Lighthouse Score Mobile](https://github.com/JustinLung/saml-zelftestapp-campaign-website/blob/main/docs/lighthouse_mobile.png?raw=true)

De website hebben wij ook op mobiele apparaten getest via Lighthouse. Hierbij is ook te zien dat de performance aan de middelmatige kant staat. Dit hebben wij meegenomen tijdens de testfase en hebben wij dit geprobeerd te fixen.


