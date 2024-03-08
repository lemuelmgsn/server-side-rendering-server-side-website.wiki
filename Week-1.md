# Maandag 4-3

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

***


# Vrijdag 8-3

***
