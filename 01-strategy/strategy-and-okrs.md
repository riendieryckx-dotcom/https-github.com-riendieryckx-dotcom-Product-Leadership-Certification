# Productstrategie & OKRs

> Module 1 · Schrijf een strategie die een test overleeft

## 1. Playing to Win-cascade

| Vraag | Jouw keuze |
|---|---|
| **Winnende ambitie** | Een werfleider op een project van meer dan $50M meldt een probleem op de werf in enkele seconden in plaats van het te sms'en, en krijgt het antwoord terug op dezelfde telefoon. Zo werkt het hele projectteam met wat er echt op de werf gebeurt. |
| **Waar spelen** | **Moment of misery:** een werfleider ziet een probleem op de werf, zoals een lek, en stuurt een foto naar de groepschat omdat dat het snelst is. De foto raakt verloren tussen andere berichten, 's avonds typt de werfleider alles over of het kantoor belt erachteraan, en het antwoord komt dagen later terwijl de ploeg wacht of werk overdoet (A). Daar spelen we: werfleiders en ploegbazen van onze bestaande enterpriseklanten, op lopende projecten van meer dan $50M, op het moment dat er iets gebeurt op de werf: een foto, een dagrapport, een probleem of een RFI. Het middensegment ($5M-$50M) pas nadat dit bewezen is; tot dan is het vertrek in dat segment ons vroege waarschuwingssignaal dat eenvoudige mobiele tools ook onze kern kunnen bereiken. Nu niet: nieuwe top 10-klanten, backofficegebruikers. |
| **Hoe winnen** | We winnen op drie dingen samen. (1) Invoeren gaat even snel als met de telefoon: een foto, of gewoon praten tijdens de werfronde (ambient voice recognition), en AI maakt er een melding, dagrapport of RFI van. (2) Meridian zet het zelf op de juiste plek, bij de juiste RFI, kostenpost en onderaannemer, omdat het project al gekend is; een chatapp kan dat niet. (3) Beide kanten winnen: de werfleider heeft minder backofficewerk (niets meer overtypen op het einde van de dag, antwoorden komen terug op de telefoon), en projectleiding en finance zien dezelfde dag wat er op de werf gebeurt, gekoppeld aan budget en compliance. Een mobiele concurrent kan een snelle app kopiëren, maar niet de projectdata van 38 van de top 100 aannemers die al in Meridian zit. |
| **Vereiste capabilities** | Elke capability ondersteunt een deel van Hoe winnen. (1) Snel invoeren, zelf bouwen: een mobiele laag bovenop het bestaande platform en de API's, geen herbouw. Ze werkt offline, omdat veel werven slecht bereik hebben, en is ontworpen voor handschoenen, zon en gebruik met één hand. (2) Automatisch op de juiste plek, zelf bouwen met AI: AI maakt van een foto of van wat ambient voice recognition opvangt een gestructureerde melding, dagrapport of RFI, en stelt de juiste kostenpost en onderaannemer voor op basis van de projectdata in Meridian. Voor de ambient voice- en beeldmodellen werken we met een partner, want die kan elke concurrent ook kopen. De projectlogica bouwen we zelf, want daar zit ons voordeel. (3) Waarde voor beide kanten, partner en zelf bouwen: foto's en berichten importeren uit de telefoon en bestaande chats in plaats van een eigen chatapp te bouwen, en antwoorden en updates terugsturen naar de werf. Vaardigheden die we erbij moeten halen: geregeld onderzoek op de werf met werfleiders en ploegbazen, en testen of AI-voorstellen kloppen voor ze in het systeem van record terechtkomen. |
| **Managementsystemen** | • **Wekelijks:** dashboard met werfgebruik en tijd van melding tot RFI (KR1, KR3). Daalt het gebruik twee weken op rij, dan gaat het team de week erna naar die werf.<br>• **Voor elke nieuwe functie:** prototypes testen met werfleiders en ploegbazen op de werf, en alleen de optie bouwen die zij het nuttigst vinden.<br>• **Maandelijks:** werfpanel met 6 tot 8 werfleiders en ploegbazen (A) over wat werkt en wat niet, een werfbezoek door het team en een check op de AI-voorstellen (% correct). Zakt dat onder 90% (A), dan worden voorstellen pas opgeslagen na bevestiging door de werfleider.<br>• **Per kwartaal:** review met het enterpriseteam van de harde nee en de herzieningstrigger, en van verlengingen en extra werflicenties bij de pilotklanten (KR2). |

## 2. Jouw ene harde nee

> **Harde nee:** De komende 12 maanden bouwt het Foundations-team geen analytics, ERP-integraties of functies voor het offensief richting de top 10. De enige uitzondering is analytics op de nieuwe werffuncties zelf: werfgebruik, tijd van melding tot RFI en werfrapporten voor projectleiding. Geen algemene enterprise-dashboards of BI. Geen van onze 10 mensen en niets van ons budget gaat naar iets anders, ook niet als een grote klant erom vraagt. Bestaande enterprisefuncties en contractuele afspraken blijven bij de teams die ze beheren. We herzien dit na 2 kwartalen als het wekelijkse werfgebruik bij pilotklanten nog onder 20% ligt (A), of als de verlenging van een pilotklant echt in gevaar komt door een ontbrekende integratie.

## 3. OKR-cascade

> **Objective:** Werfteams bij onze enterpriseklanten kiezen Meridian boven de camera van hun telefoon en de groepschat, en dat maakt Meridian moeilijker te vervangen. (Periode: 12 maanden, bij 5 pilotklanten (A).)
>
> - **KR1:** Werfleiders en ploegbazen bij pilotklanten die Meridian als dagelijkse tool gebruiken stijgen van ~10% naar 50% (A, startwaarde eerst meten).
>   - *Aanname (A):* een werfleider neemt ongeveer 25 werffoto's per week. Te controleren in het werfonderzoek.
>   - *Hoe gemeten:* het aandeel werfleiders en ploegbazen op pilotprojecten dat op minstens 4 van de 5 werkdagen iets in Meridian vastlegt, en minstens 15 foto's per week (60% van de veronderstelde 25) in Meridian zet.
>   - *Tevredenheidscheck:* werfgebruikers geven Meridian minstens 7 op 10 (A) in een korte driemaandelijkse enquête in de app, zodat we weten dat ze het gebruiken omdat het hen helpt, niet omdat het moet.
>   - *Waarom het telt:* het toont dat de werf Meridian verkiest boven de groepschat (Hoe winnen, punt 1).
> - **KR2:** Pilotklanten die verlengen en extra werflicenties nemen stijgen van 0 naar 3 van de 5 (A).
>   - *Hoe gemeten:* pilotklanten met een getekende verlenging of contractwijziging die betaalde werflicenties toevoegt.
>   - *Waarom het telt:* het toont dat de koper betaalt voor werfgebruik, en beantwoordt zo de sterkste kritiek uit de pressure-test.
> - **KR3:** De mediane tijd van een probleem op de werf tot een geregistreerde RFI daalt van ~3 dagen naar minder dan 8 uur (A, startwaarde eerst meten).
>   - *Hoe gemeten:* de tijd tussen het moment dat een probleem op de werf wordt vastgelegd en het moment dat de RFI in Meridian staat.
>   - *Waarom het telt:* het toont waarde voor beide kanten: minder backofficewerk voor de werfleider, en projectleiding ziet dezelfde dag wat er op de werf gebeurt (Hoe winnen, punt 3).

## 4. AI pressure-test

**Meest terechte kritiek:** De strategie gaat ervan uit dat grote klanten werfgebruik genoeg waarderen om te verlengen of uit te breiden. De kopers zitten bij finance en projectleiding, en zij gebruiken Meridian al. Een raad van bestuur zal vragen: "Als de helft van de ploegbazen Meridian dagelijks gebruikt, wat levert dat Meridian op, en tegen wanneer?"

**Wat ik aanpas en wat ik verdedig:** Ik verdedig dat werfgebruik waarde heeft voor de koper, omdat het efficiëntie oplevert: minder overtypen, minder tijd om informatie na te jagen en snellere RFI's, dus meer werk met hetzelfde personeel. Die efficiëntie maak ik meetbaar: bij 5 pilotklanten meet ik de bespaarde tijd per week (A) en leg ik die voor aan de kopers. Ik pas KR2 aan naar een zakelijk resultaat (verlengingen met extra werflicenties), zodat we zien of de klant ervoor betaalt. Ik verdedig ook de keuze om eerst de werf te winnen, met een additieve aanpak: met 10 mensen kunnen we niet tegelijk de enterprise-diepgang uitbreiden en de werf winnen.
