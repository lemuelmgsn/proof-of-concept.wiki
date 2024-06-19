# Bouwen - fase 2

CSS:

Deze dag heb ik met CSS styling gedaan om de huisstijl/voorbeeld na te maken van het [DPI Figma Design](https://www.figma.com/design/q5XRoiFZq9mxwyUWTVFjsQ/Infographic-Exposense?node-id=822-73028&t=O0QyPhTv8Qlx9AIp-0). Daarnaast ben ik ook mobile first begonnen. Hierbij heb ik ook al hover states gemaakt.

***

# Analyseren/Ontwerpen - fase 2

Hier hebben we de eerste svg's gekregen om aan onze website te werken. 

Hierbij kregen we voor elke sectie van de complete svg een svg.
: https://github.com/fdnd-task/proof-of-concept/commit/1c0810694c863871b042f09909efcffd7f2780c6#diff-0315da82b90e6e467d86622a946522aa33d6a5b8b1d4f9155eeee11f65b927aa

Ik had als idee om de base-template te gebruiken en daarop alle svg's te plaatsen. 

***

# Bouwen - fase 3 & Testen - fase 1

Ik heb bij het bouwen van de complete svg geprobeerd om dus alle svg's op 1 template te plaatsen maar dat was bij niemand gelukt en ook waren alle svg's die we nodig hadden nog niet compleet. Hiervoor hebben we als groep aan de opdrachtgever gevraagd of we alle complete svg's konden krijgen en was ik eerst met iets anders begonnen voordat we de juiste svg's hadden gekregen.

***

# Analyseren - fase 3

Omdat we dus nog niet alle svg's hebben gekregen heb ik besloten om te beginnen met een ander component van de website waar er nog geen svg's nodig voor waren. Hiervoor wilde de opdrachtgever bijvoorbeeld een pop-up voor alle buttons op de infographic (kaart met buttons). Ze hadden al een ontwerp hiervoor dus ik hoefde alleen maar een breakdownschets te maken. : https://github.com/lemuelmgsn/proof-of-concept/wiki/Week-1#breakdownschets


***

# Bouwen - fase 4

Bij het bouwen van de popup ben ik eerst begonnen met de html. Hiervoor heb ik een for each loop gebruikt om alle kaarten te tonen.


## HTML

```
<section class="intro">

    <% tno.forEach(tno => {%>
      <h1>Exposense</h1>
        <p><%= tno.intro %></p>
        <p><%= tno.content %></p>

    <% tno.chapters.forEach(chapter => {%>

        <article class="popup-cards">
            <button class="close-btn">x</button>
            <h2><%= chapter.title %></h2>
            <p><%- chapter.content %></p>
            <a href="/">Bekijk de video -></a>
        </article>
        <%}) %>
   
    
    <%}) %>

</section>
    <%- include('./partials/svg') %>
</section>
```
Daarna ben ik begonnen met de styling ervan:

## CSS:

```
.popup-cards{
    display: block;
    max-width: 30em;
    margin: 1em;
    padding: 1em;
    background-color: var(--primary-grey);

    & h2{
        color: var(--primary-blue);
    }

    & p{
        color: var(--primary-black);
    }
}
.close-btn{
    background-color: transparent;
    border: none;
    font-size: 1.5em;
    margin-left: auto;
    width: 1em;
}
a{
    color: var(--primary-blue);
    background-color: white;
    text-decoration: none;
    padding: .5em 1em;
    border-radius: 1em;
    margin-left: auto;
    font-weight: 600;
}
```

***

# Testen - fase 2

Het bouwen van de popup is er uiteindelijk zo uit gaan zien:

Dit is niet helemaal wat ik wilde omdat de close button en "bekijk de video" button van het Figma design aan de rechter kant van het kaartje zitten. Ik wist nog niet hoe ik dat aan de rechter kant kon verplaatsen.

<img src="https://github.com/lemuelmgsn/proof-of-concept/assets/144004180/1b227d9c-0db1-4bf4-b22b-67c116b02b21" width="300" height="400">

***





