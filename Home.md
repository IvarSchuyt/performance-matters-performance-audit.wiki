# Performance audit
Link: https://pagespeed.web.dev/analysis/https-www-ado20-nl/whrmygoidm?form_factor=mobile

## Metrics
* Largest Contentful Paint (LCP)

Grootste weergave met content (LCP) geeft het tijdstip aan waarop de grootste tekst of afbeelding is weergegeven.
Hier presteert de site het slechtst, het duurt maar liefst 7.4 seconden om het grootste element van de site in te laden.

* Cumulative Layout Shift (CLS)

Cumulatieve indelingsverschuiving (CLS) meet de beweging van zichtbare elementen binnen de viewport.

* First Contentful Paint (FCP)

Eerste weergave met content (FCP) geeft de tijd aan waarbinnen de eerste tekst of afbeelding wordt weergegeven.
Deze site presteert ook heel slecht op dit vlak; het duurt vier seconden tot er iets wordt laten zien na het laden van de pagina.

* Speed Index (SI)

Snelheidsindex laat zien hoe snel de content van een pagina zichtbaar is. Dus niet alleen ingeladen, maar ook echt zichtbaar. Op desktop presteert de site hier goed, terwijl het op mobiel een stuk slechter gaat.

* Total Blocking Time (TBT)

Som van alle perioden tussen eerste tekenbewerking met content (FCP) en Tijd tot interactief, als de taaklengte langer duurt dan 50 ms. Op dit punt presteert de site prima.

## Aanbevelingen
* Verwijder bronnen die de weergave blokkeren (FCP, LCP)
* Beperk niet-gebruikte Javascript (LCP)
* Lever afbeeldingen in moderne indelingen.

## Diagnostische gegevens
* Zorg ervoor dat tekst zichtbaar blijft tijdens het laden van weblettertypen (FCP, LCP)
* De impact van code van derden beperken (TBT)
* Afbeeldingselementen hebben geen expliciete width en height (CLS)
* Vermijd een overmatig grote DOM (TBT)


