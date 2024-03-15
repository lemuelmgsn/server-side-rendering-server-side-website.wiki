# Maandag 4-3

## Analyse

Opdrachtomschrijving:

De aanleiding van de opdracht is dat Funda een onderbenutte functie heeft, deze functie heeft grote potentie voor een betere UX. Het gedeelte met opgeslagen huizen kan worden verbeterd naar een omgeving waar samenwerking en gegevens centraal staat voor de UX.
 
Graag wil Funda bij huizen beoordelingen en punten scores toevoegen zodat de gebruiker die zelf kan definiëren en daarop kan filteren en sorteren. Verder wordt een huis vaak in samenwerking tussen twee of meer mensen gezocht, daarom wil Funda het mogelijk maken om gebruikers samen te laten werken aan hun zoektocht. Hierbij willen ze dan een herontwerp van de "Favorieten" pagina.


## Ontwerpen

Deze dag heb ik een schets gemaakt voor de lay-out van de favorieten pagina en de detail pagina van een huis. Daarnaast ook voor beide een breakdownschets.

<img src="https://github.com/lemuelmgsn/server-side-rendering-server-side-website/assets/144004180/ba5d7da3-a3a8-48da-8ce1-b6e219046892" width="500" height="500">

<img src="https://github.com/lemuelmgsn/server-side-rendering-server-side-website/assets/144004180/32fe9a65-38ce-4bed-b010-fc807f67fbd4" width="500" height="500">



***


# Dinsdag 5-3

***


# Woensdag 6-3

## Ontwerpen

Deze dag heb ik een UML diagram en wireflow gemaakt

<img src="https://github.com/lemuelmgsn/server-side-rendering-server-side-website/assets/144004180/8e0af7af-dcc8-48ae-b50e-1f915a8d0414" width="500" height="500">

<img src="https://github.com/lemuelmgsn/server-side-rendering-server-side-website/assets/144004180/2d32be61-48f8-4ec7-8c69-fbfe6a4b77e0" width="500" height="600">

## Bouwen

Ook heb ik mijn eerste routes gemaakt voor de website.

https://github.com/lemuelmgsn/server-side-rendering-server-side-website/blob/aacab35aaf4976a26d16f1911720b52f208d3f80/funda.js#L28-L43

```
app.get('/', function(request, response) {
        fetchJson('https://fdnd-agency.directus.app/items/f_list').then((apiData) => {
            response.render('homepage', {data: apiData.data})
        });
})

app.get('/fav-lijst', function(request, response) {
    fetchJson('https://fdnd-agency.directus.app/items/f_list').then((apiData) => {
        response.render('fav-lijst', {data: apiData.data})
        });
})
```

***

# Donderdag 7-3

## Bouwen

Deze dag heb ik een begin gebouwd van de lay-out van de favorieten lijst. Hierbij heb ik forEach gebruikt om elke huis te tonen in de database. 

**HTML**
```
<%- include('./partials/head') %>

<main>

    <h1 class="fav-h1">Bewaarde huizen</h1>
    <form>
        <p>Filter op:</p>
        <select>
            <option>Prijs</option>
            <option>Bewaardatum</option>
            <option>Datum</option>
            <option>Plaats</option>
        </select>
    </form>
    <!-- <a href="http://localhost:8000/">Terug naar home</a> -->

</main>

<section class="house-template">    
    <% data.forEach(house => { %>
   
    <article class="houses">
    
    <ul>
        <li><img class="house-image" src="https://fdnd-agency.directus.app/assets/<%= house.poster_image %>" alt="image house"></li>
      <h2><%= house.street %> <%= house.house_nr %> <%= house.nr_addition %></h2>
      <li><%= house.postal_code %></li> 
      <li><%= house.city %></li> 
      <li class="price"> €<%= house.price %></li> 
      <li><%= house.agent %></li> 
    </ul>

    <form>
        <textarea placeholder="Schrijf een notitie..."></textarea>
        <button type="submit">Plaats notitie</button>
    </form>

    <button>Verwijderen x</button>

    </article>
   <% }); %>
</section> -->

```

***


# Vrijdag 8-3

***
