# Analyseren - fase 1

Ontwikkel een interactieve tool die de statische infographic van TNO transformeert naar een dynamische omgeving.

De core funcionaliteit is dan om een pop up te maken waar er meer informatie wordt getoont



[Debriefing](https://github.com/lemuelmgsn/proof-of-concept/wiki/Debriefing)

***

# Schetsen - fase 1 

Voor deze pagina hebben we eigenlijk 1 pagina nodig maar voor het geval dat JavaScript uitstaatn en de pop-ups niet meer werken hebben we een sitemap gemaakt zodat je naar een andere pagina wordt verstuurd.

## Sitemap
![Afbeelding van WhatsApp op 2024-06-05 om 11 11 31_3b7a16ca](https://github.com/lemuelmgsn/proof-of-concept/assets/144004180/a207aeea-0acd-426a-8d11-78d55c049b50)

## Wireflow

Als wireflow hebben we een Figma design gekregen: 

https://www.figma.com/design/q5XRoiFZq9mxwyUWTVFjsQ/Infographic-Exposense?node-id=1-9&t=xpp6uuZDW1dvH86M-0

## Breakdownschets

### Voor desktop is het hetzelfde maar dan breder.

![image](https://github.com/lemuelmgsn/proof-of-concept/assets/144004180/80a7e6e3-ee25-4c3c-9c6d-13ce4300442a)


### Breakdownschets voor de popup op desktop:

![image](https://github.com/lemuelmgsn/proof-of-concept/assets/144004180/167dd8d0-ffb8-4bb3-9475-322a3852b53a)



***

# Ontwerpen

Voor de afbeeldingen moeten we de vaste hoogte en breedte gebruiken

Voor mobile is het:

![image](https://github.com/lemuelmgsn/proof-of-concept/assets/144004180/5436086e-407a-47a9-bcd0-c2ba8b84aa1b)

Voor desktop is het:

![image](https://github.com/lemuelmgsn/proof-of-concept/assets/144004180/4cd7409b-8e8c-4791-90e5-2bb6df4a051b)

***

# Bouwen - fase 1

Ik ben als eerst begonnen in de server.js met het aanmaken van routes om de data op te halen uit de api.

```
const apiUrl = 'https://fdnd-agency.directus.app/items/DPI_TNO?fields=*.*.*.*'

app.get('/', function(request, response) {
  fetchJson(apiUrl).then((apiData) => {
    response.render('index', {
      tno: apiData.data})
  });
})

```

# Bouwen - fase 2

### HTML:

Met het bouwen ben ik als eerst begonnen met de HTML structuur. 

Hierbij heb ik partials gebruikt voor de header en footer en heb ik ook een partial gebruikt voor de svg van de button.

```
<%- include('./partials/head') %>

<main>

<section class="intro">
    <% tno.forEach(tno => {%>
        <div class="intro-div">
            <h1>Exposense</h1>
            <p><%= tno.intro %></p>
            <p><%= tno.content %></p>
        </div>
       
        <% tno.chapters.forEach(chapter => {%>

        <article class="popup-cards">
            <button class="close-btn"><%- include('./partials/close-btn') %></button>
            <h2><%= chapter.title %></h2>
            <p><%- chapter.content %></p>
            <a href="/" class="bekijk-video">Bekijk de video -></a>
        </article>

        <%}) %>

    <%}) %>
</section>

```

### CSS:

Hiernaast heb ik ook met CSS de styling gedaan om de huisstijl/voorbeeld na te maken van het [DPI Figma Design}(https://www.figma.com/design/q5XRoiFZq9mxwyUWTVFjsQ/Infographic-Exposense?node-id=822-73028&t=O0QyPhTv8Qlx9AIp-0). Hierbij heb ik ook al hover states gemaakt.


