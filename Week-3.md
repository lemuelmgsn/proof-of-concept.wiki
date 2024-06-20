# Integreren - fase 1

De website staat ook live gepubliceerd op: https://proof-of-concept-k9gs.onrender.com/

Voor het live zetten van de website heb ik Render gebruikt.

***


# Analyseren/Ontwerpen - fase 4 & fase 3

Doordat de svg zo groot is had ik moeite met het maken van de knopjes voor de interactie. Hiervoor heb ik samen met een docent (Sanne) gezeten om het makkelijker te maken. Hiervoor heeft hij in een (adobe)illustrator de svg geopend en heeft hij verschillende lagen gemaakt/bijgewerkt waarvan eentje voor de buttons id en eentje van de gehele template. Hier heeft hij met de illustrator de svg's bij elkaar geselecteerd en er een groep van gemaakt en heeft hij ook een eigen id meegegeven. Uiteindelijk worden die groepen svg's 1 button. Na dit kon ik verder met het maken van de website.

svg code voorbeeld van wat Sanne heeft aangepast.

```
<g id="buttons">
    <g id="recreatie">
      <path class="cls-89" d="M72,128.4h0c6.6,0,12,5.4,12,12h0c0,6.6-5.4,12-12,12h0c-6.6,0-12-5.4-12-12h0c0-6.6,5.4-12,12-12Z"/>
      <g class="cls-96">
        <path class="cls-90" d="M73.5,132.9h-2.5v6.5h-6.5v2.5h6.5v6.5h2.5v-6.5h6.5v-2.5h-6.5v-6.5Z"/>
      </g>
    </g>
    <g id="bakkerij">
      <path class="cls-89" d="M229,.4h0c6.6,0,12,5.4,12,12h0c0,6.6-5.4,12-12,12h0c-6.6,0-12-5.4-12-12h0c0-6.6,5.4-12,12-12Z"/>
      <g class="cls-98">
        <path class="cls-90" d="M230.5,4.9h-2.5v6.5h-6.5v2.5h6.5v6.5h2.5v-6.5h6.5v-2.5h-6.5v-6.5Z"/>
      </g>
    </g>
    <g id="wonen">
      <path class="cls-89" d="M196,197.4h0c6.6,0,12,5.4,12,12h0c0,6.6-5.4,12-12,12h0c-6.6,0-12-5.4-12-12h0c0-6.6,5.4-12,12-12Z"/>
      <g class="cls-101">
        <path class="cls-90" d="M197.5,201.9h-2.5v6.5h-6.5v2.5h6.5v6.5h2.5v-6.5h6.5v-2.5h-6.5v-6.5Z"/>
      </g>
    </g>
    <g id="industrie">
      <path class="cls-89" d="M381,90.4h0c6.6,0,12,5.4,12,12h0c0,6.6-5.4,12-12,12h0c-6.6,0-12-5.4-12-12h0c0-6.6,5.4-12,12-12Z"/>
      <g class="cls-100">
        <path class="cls-90" d="M382.5,94.9h-2.5v6.5h-6.5v2.5h6.5v6.5h2.5v-6.5h6.5v-2.5h-6.5v-6.5Z"/>
      </g>
    </g>
    <g id="bouw">
      <path class="cls-89" d="M291,99.4h0c6.6,0,12,5.4,12,12h0c0,6.6-5.4,12-12,12h0c-6.6,0-12-5.4-12-12h0c0-6.6,5.4-12,12-12Z"/>
      <g class="cls-99">
        <path class="cls-90" d="M292.5,103.9h-2.5v6.5h-6.5v2.5h6.5v6.5h2.5v-6.5h6.5v-2.5h-6.5v-6.5Z"/>
      </g>
    </g>
  </g>
</svg>
```

***

# Bouwen - fase 7

Na de nieuwe svg's heb ik met ze met CSS een hover effect gegeven, niet veel bijzonders.

```
/* hover styling voor buttons */

#bouw, #recreatie, #bakkerij, #wonen, #industrie:hover{
    background-color: #E5A378;
}

.cls-89:hover{
   fill: #E5A378;
   transition: .3s;
}
svg{
    max-width: 700px;
}
```
Daarnaast heb ik van de "buttons" links gemaakt voor Progressive Enhancement. Hierbij heb ik dan ook routes gemaakt in de server.js zodat je naar een aparte pagina wordt verstuurd.

Ik had hier beter de links met server-side JS kunnen doen. Inplaats van het handmatig invullen van de titels.

```
<!-- 5 -->
<a href="/Interpretatie-van-blootstellingsprofielen-op-de-werkplek">
  <g id="bakkerij">
      <path class="cls-89" d="M229,.4h0c6.6,0,12,5.4,12,12h0c0,6.6-5.4,12-12,12h0c-6.6,0-12-5.4-12-12h0c0-6.6,5.4-12,12-12Z"/>
    <g class="cls-98">
      <path class="cls-90" d="M230.5,4.9h-2.5v6.5h-6.5v2.5h6.5v6.5h2.5v-6.5h6.5v-2.5h-6.5v-6.5Z"/>
    </g>
  </g>  
</a>

<!-- 2 -->
<a href="/Kaarten-van-blootstelling-op-bevolkingsniveau">
  <g id="wonen">
    <path class="cls-89" d="M196,197.4h0c6.6,0,12,5.4,12,12h0c0,6.6-5.4,12-12,12h0c-6.6,0-12-5.4-12-12h0c0-6.6,5.4-12,12-12Z"/>
    <g class="cls-101">
    <path class="cls-90" d="M197.5,201.9h-2.5v6.5h-6.5v2.5h6.5v6.5h2.5v-6.5h6.5v-2.5h-6.5v-6.5Z"/>
    </g>
  </g>
</a>

<!-- 4 -->
<a href="/PM-sensor-met-in-line-chemische-identificatie">
  <g id="industrie">
    <path class="cls-89" d="M381,90.4h0c6.6,0,12,5.4,12,12h0c0,6.6-5.4,12-12,12h0c-6.6,0-12-5.4-12-12h0c0-6.6,5.4-12,12-12Z"/>
    <g class="cls-100">
    <path class="cls-90" d="M382.5,94.9h-2.5v6.5h-6.5v2.5h6.5v6.5h2.5v-6.5h6.5v-2.5h-6.5v-6.5Z"/>
    </g>
  </g>
</a>

<!-- 3 -->
<a href="/Kristallijn-silica-sensor">
  <g id="bouw">
    <path class="cls-89" d="M291,99.4h0c6.6,0,12,5.4,12,12h0c0,6.6-5.4,12-12,12h0c-6.6,0-12-5.4-12-12h0c0-6.6,5.4-12,12-12Z"/>
    <g class="cls-99">
    <path class="cls-90" d="M292.5,103.9h-2.5v6.5h-6.5v2.5h6.5v6.5h2.5v-6.5h6.5v-2.5h-6.5v-6.5Z"/>
    </g>
  </g>
</a>


server.js

app.get('/Persoonlijke-blootstellingsprofielen', function(request, response) {
  fetchJson(apiUrl).then((apiData) => {
    response.render('Persoonlijke blootstellingsprofielen', {
      tno: apiData.data})
  });
})
```
Tot slot heb ik de popups met media querys gemaakt voor desktop.

```
@media only screen and (min-width: 800px) {
    .card-content {
      display: flex;
      flex-direction: row-reverse;
    }
    .svg-image{
        max-height: 400px   ;
    }
    .popup-cards{
        position: absolute;
        top:   5%;
        left: 0%;
        right: 0%;
    }
  }
```



