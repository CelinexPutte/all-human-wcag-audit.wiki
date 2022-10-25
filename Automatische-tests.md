De resultaten van de automatische toegankelijkheidstest van de website van [VSO Daaf Geluk](https://www.vsodaafgeluk.nl/).

# Lighthouse score

![Lighthouse-test-DG](https://user-images.githubusercontent.com/112859814/197485867-53a24e05-8910-4839-8b63-23fa5e50e16b.png)

## Problemen

**Best practices**

![Lighthouse-test-DG-problem-1](https://user-images.githubusercontent.com/112859814/197487004-d4774783-aaed-45ba-8029-87216e205069.png)

Het document mag niet de parameter `user-scalable="no"` in het `<meta name="viewport">` element gebruiken of een `maximum-scale` parameter van minder dan 2 hebben omdat deze het schalen van de tekst en het zoomen uitschakelt, wat van belang is voor gebruikers met een visuele beperking.

_Oplossing_

Verwijder de parameter `user-scalable="no"` uit het `<meta name="viewport">` element zodat de gebruiker kan zoomen en zorg dat de `maximum-scale` parameter niet minder is dan 2.


**Contrast**

![Lighthouse-test-DG-problem-2a](https://user-images.githubusercontent.com/112859814/197487011-0753e865-2407-4362-8c74-ed23e21a78a6.png)

![Lighthouse-test-DG-problem-2b](https://user-images.githubusercontent.com/112859814/197487014-4b8be938-2692-441f-96f4-c7f31386de4a.png)

Alle elementen met tekst moeten een aanzienlijk contrast tussen de tekst in de voorgrond en achtergrondkleuren erachter hebben volgens het WCAG AA contrast ratio.

_Oplossing_

Zorg ervoor dat het kleurcontrast minimaal 4.5:1 voor kleine tekst en 3:1 voor grote tekst is, zelfs als de tekst onderdeel is van een afbeelding. Gebruik ook een contrast checker zoals bijvoorbeeld op de site van [webaim](https://webaim.org/resources/contrastchecker/).

## Goede uitkomsten

* **[aria-*] attributes match their roles**
* **[aria-hidden="true"] is not present on the document `<body>`**
* **[role]s have all required [aria-*] attributes**
* **[role] values are valid**
* **[aria-*] attributes have valid values**
* **[aria-*] attributes are valid and not misspelled**
* **ARIA IDs are unique**
* **Image elements have [alt] attributes**
* **Form elements have associated labels**
* **button, link, and menuitem elements have accessible names**
* **The page contains a heading, skip link, or landmark region**
* **Document has a `<title>` element**
* **`<frame>` or `<iframe>` elements have a title**
* **`<html>` element has a [lang] attribute**
* **`<html>` element has a valid value for its [lang] attribute**
* **Links have a discernible name**
* **Lists contain only `<li>` elements and script supporting elements (`<script>` and `<template>`)**
* **List items (`<li>`) are contained within `<ul>` or `<ol>` parent elements**
* **No element has a [tabindex] value greater than 0**
* **Heading elements appear in a sequentially-descending order**
