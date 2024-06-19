Deze sprint was gefocused op het ontwerpen van een concept voor een nieuwe opdrachtgever waarbij we alles waar we hebben geleerd dit jaar toepassen in de oplossing. Voor de opdracht voor Dutch Digital Agency hebben wij 2 API's gekregen met informatie over de agencies en vacatures. Om de database nog extra te vullen heb ik in totaal 17 nieuwe agencies toegevoegd zodat de database een stuk voller zal zijn.

## Helpers

Ik heb 1 `./helper` bestand toegevoegd zodat ik op een makkelijkere manier data vanuit de database kan ophalen. Dit is de `fetchManager.js`

```js

// Functie om een HTTP-verzoek te doen met behulp van de Fetch API
export async function makeFetchRequest(url, method, body = null) {
  // Opties object om het fetch verzoek te configureren
  const options = {
    method, // HTTP-methode (GET, POST, DELETE, PATCH, etc.)
    headers: {
      'Content-Type': 'application/json' // Geef aan dat de request body JSON is
    }
  };
  // Als er een body is, voeg deze dan toe aan het opties object na het "stringiferen"
  if (body) {
    options.body = JSON.stringify(body);
  }
  // Doe het fetch verzoek met de opgegeven URL en opties
  const response = await fetch(url, options);
  // Geef het response terug
  return response;
}
```

Vanuit deze helper heb ik deze functie gebruikt zodat ik deze vaker kan ophalen:
```js

// Fetch de data van de API
const fetchFromApi = (endpoint) => {
  return makeFetchRequest(apiUrl + endpoint).then(response => response.json());
};
```

## Server

### Pagina laden

Voor elke pagina heb ik een foreach loop gemaakt zodat ik niet voor elke pagina opnieuw een `app.get()` hoef te gebruiken.
const pages = ['pagina1', 'pagina2', 'pagina3', 'pagina4', 'pagina5'];

```js

pages.forEach(page => {
  app.get(`/${page}`, (req, res) => {
    // Hier komt de data wat er in moet geladen op elke pagina
  });
});
```

#### Pagina laden met data
Bij dit voorbeeld maak ik gebruik van de [helper](#Helpers) functie om mijn data in te halen. Ik wil hier 1 gekozen agency inladen als je vanuit de vacature hier heen gaat of vanaf de groepen met alle leden hier heen gaat.

Uiteindelijk wordt de data ingeladen in de `data` item die ik daarna kan ophalen op de ejs pagina's.

```js

fetchFromApi('/dda_agencies/' + req.params.id + "?fields=*.*.*.*").then(data => {
  // Render de pagina voor elk lid en de data van de API
  res.render(page, { member: data.data || [] });
});
```

## Pagina laden met data met zoekresultaat
Bij dit voorbeeld maak ik gebruik van de [helper](#Helpers) functie om mijn data in te halen. Ik wil hier filteren op de lijst. Deze functie kan ik gebruiken voor zowel als de vacatures als de leden. 

De endpoint van de api is wat langer. Dit komt omdat ik zowel als de informatie van de agency op wil halen maar ook de vacatures informatie Dus je kan vanuit het zoeken van het leden vinden dat het eventueel een vacature heeft die bij dat bedrijf hoort.

Daarna gebruikt hij de helpers functie en laat het zien zoals ik doe als de rest van alle pagina's door middel van `res.render`

```js

if (req.query.s) {
  endpoint += `?filter[_or][0][title][_contains]=${req.query.s}&filter[_or][1][summary][_contains]=${req.query.s}&filter[_or][2][description][_contains]=${req.query.s}&filter[_or][3][vacancies][title][_contains]=${req.query.s}&filter[_or][4][vacancies][description][_contains]=${req.query.s}&filter[_or][5][vacancies][employment][_contains]=${req.query.s}`;
}
fetchFromApi(endpoint).then(data => {
  // Render the template for the members page with the data from the API
  res.render(page, { data: data.data || []});
})
```

## Pagina inladen van 1 vacature
In dit voorbeeld wil ik er voor zorgen dat je de gegevens en informatie van de agency ziet, maar ik wil er ook voor zorgen dat je naar de volgende agency kan drukken. 

Alleen wil ik er dus  ook voor zorgen dat als je de laatste agency hebt, dat je daarna weer terug gaat naar de eerste agency. Daarom heb ik de if statement gemaakt in deze functie.

Als dit allemaal gedaan is wordt ik weer geredirect naar hoe ik de member zelf in laad. Dit heb ik gedaan zodat ik niet opnieuw een functie hoef te schrijven om dit te moeten inladen.

```js

app.get('/member/next/:id', (req, res) => {
  fetchFromApi('/dda_agencies?fields=*.*.*.*').then(allMembersData => {
    const members = allMembersData.data;
    // Bekijk de huidige positie van het lid in de lijst
    const currentMemberIndex = members.findIndex(member => member.id == req.params.id);
        
    // Bepaal de positie van het volgende lid
    let nextMemberIndex;
    if (currentMemberIndex >= 0 && currentMemberIndex < members.length - 1) {
      nextMemberIndex = currentMemberIndex + 1;
    } else {
      nextMemberIndex = 0;
    }
        
    // Haal de ID van het volgende lid op
    const nextMemberId = members[nextMemberIndex].id;
        
    // Redirect naar de pagina van het volgende lid
    res.redirect(`/member/${nextMemberId}`);
  });
});
```

## 404 Pagina's
Voor de pagina's waar ik nog niet aan ben gekomen heb ik een 404 pagina aan toe gegeven. Hierdoor krijg ik geen pagina's die rare errors geven maar zal er een pagina laden waar er staat dat de pagina niet is gevonden.

```js

// Routes om pagina's weer te geven 404
const pages404 = ['apply', 'sitemap', 'privacy', 'cases', '/theme/darkmode', '/theme/lightmode'];

pages404.forEach(page => {
  app.get(`/${page}`, (req, res) => {
    res.render('404');
  });
});
```

## Applicatie starten

Om de applicatie te kunnen starten maak ik gebruik van `app.listen()`. Dit is hoe ik dit heb gedaan:
```js

// Set the port number
app.set('port', process.env.PORT || 8000);

// Start de Express server
app.listen(app.get('port'), function() {
  console.log(`Applicatie gestart op http://localhost:${app.get('port')}`);
});
```


## EJS

### Vacature component

In deze component laad ik de vacature op. Omdat ik deze op verschillende pagina's inlaad heb ik er voor gekozen om dit in te laden via een component.

#### De layout
Ik heb verschillende layout's geprobeerd. Ik had in het begin een layout die de hele breedte van de lijst gebruikte, alleen hier zag ik meer issues bijkomen. Er was aan de rechterkant geen informatie of blanke space die makkelijk gebruikt kon worden. Daarom heb ik besloten om er 2 naast elkaar te hebben zodat je meer content kunt zien en minder ver hoeft te scrollen.

Door middel van de svg foto's bij de details van de vacatures ziet de gebruiker sneller wat er wordt bedoeld. Dit helpt de gebruiker met lezen.

#### De Foto
Voor de vacature wordt automatisch de vacature foto ingeladen met de hoogte en breedte om layout shifts te voorkomen. [Lees hier meer](https://cloudinary.com/blog/guest_post/fix-layout-shifts-with-next-js-image-component). Ik heb ook er voor gezorgd dat de foto automatisch een andere kleur krijgt als de pagina moet inladen, Hierdoor kan je zien dat hier een foto hoort, maar deze nog niet is ingeladen. Ook heb ik een fallback gegeven aan de vacature pagina. Het kan zijn dat de gebruiker geen foto hiervoor heeft of deze is vergeten. Als dat zo is wordt de foto van de agency laten zien. Dit voorkomt foto's van niet inladen.

#### Datum
In de database werd de datum opgeslagen met tijd. Ik vond dit persoonlijk niet persee nodig dus  ik heb een kleine functie gemaakt die er voor zorgt dat de manier waarop de datum wordt laten zien anders wordt.

> Voor
```py
2022-09-16T12:00:00
```

> Na
```py
16 september 2022
```
Voor elke details wil ik dit laten zien als er daadwerkelijk content is toegevoegd dus ik heb bij elke detail een `if statement` toegevoegd. Hier is een voorbeeld:
```ejs

<% if (item.locatie !== null) { %>
  <div class="tag">
    <svg>
    <p><%= item.locatie %></p>
  </div>
<% } %>
```

#### Inladen op een pagina
Voor elke vacature wil ik een component aanmaken zodat je niet elke keer `copy/paste` moet doen voor elke component. Hier is hoe ik dit heb gedaan door middel van een `foreach` loop

```ejs

<% data.forEach(item => { %>
  <%- include('components/vacancy', { item: item }) %>
<% }) %> 
```


Bekijk hier de vacature layouten hoe ik dit uiteindelijk samen heb kunnen toevoegen.


```ejs

<li class="vacancy">
    <div class="image">
        <% if (item.photo && item.photo.id) { %>
        <img src="https://fdnd-agency.directus.app/assets/<%= item.photo.id %>" alt="<%= item.title %>" width="<%= item.photo.width %>" height="<%= item.photo.height %>">
        <% } else { %>
            <img src="https://fdnd-agency.directus.app/assets/<%= item.agency_id.photo.id %>" alt="<%= item.title %>" width="<%= item.agency_id.photo.width %>" height="<%= item.agency_id.photo.height %>">
        <% } %>
    </div>

    <article class="content">
        <div class="title">
            <h3><%= item.title %></h3>
        </div>

        <div class="subtitle">
            <b><a aria-label="Bekijk vacature" href="/member/<%= item.agency_id.id %>"><%= item.agency_id.title %></a> · </b>

            <% 
                let date = new Date(item.date_posted);
                if (!isNaN(date.getTime())) { 
                    let options = { year: 'numeric', month: 'long', day: 'numeric' };
                    let formattedDate = date.toLocaleDateString('nl-NL', options);
            %>
                    <%= formattedDate %>
            <% } else { %>
                    Invalid Date
            <% } %>
        </div>
        
        <div class="details vacancy">
            <!-- Locatie -->
            <% if (item.locatie !== null) { %>
                <div class="tag">
                    <svg>
                    <p><%= item.locatie %></p>
                </div>
            <% } %>

            <!-- Employment -->
            <% if (item.employment !== null) { %>
                <div class="tag">
                    <svg>
                    <p><%= item.employment %></p>
                </div>
            <% } %>

            <!-- Salary -->
            <% if (item.salary !== null) { %>
                <div class="tag">
                    <svg>
                    <p><%= item.salary %></p>
                </div>
            <% } %>

            <!-- Colleges -->
            <% if (item.agency_id.colleagues !== null) { %>
                
                <div class="tag">
                    <svg>

                    <p><%= item.agency_id.colleagues %>+ Collega's</p>
                </div>
            <% } %>
        </div>
        <a aria-label="Bekijk vacature" class="btn primary" href="/vacancy/<%= item.id %>">Bekijk vacature</a>
    </article>
</li>
```

### Agency component/geen component
Voor de agency heb ik geen component gemaakt omdat ik deze maar voor 1 pagina gebruik en niet op verschillende pagina's gebruik.

Hier is mijn Agency component:
```ejs

<% data.forEach(item=> { %>
  <li>
    <div class="banner">
      <picture class="banner">
        <img src="https://fdnd-agency.directus.app/assets/<%= item.photo %>" alt="">
      </picture>
      <picture class="logo">
        <img src="https://fdnd-agency.directus.app/assets/<%= item.logo %>" alt="">
      </picture>
    </div>
    <h3>
      <%= item.title %>
    </h3>
    <div class="description">
      <%- item.summary || "<p>Er is momenteel geen intro beschrijving voor dit bedrijf.</p>" %>
    </div>
    <p>
      Open vacatures: <%= item.vacancies.length %>
    </p>
    <div class="buttons">
      <a aria-label="Bekijk alle vacatures" class="btn secondary line-animation" href="/member/<%= item.id %>#vacancies">Bekijk open vacatures</a>
      <a aria-label="Bekijk profiel" class="btn primary" href="/member/<%= item.id %>">Bekijk profiel</a>
    </div>
  </li>
<% }) %>
```


## Javascript
Voor dit project heb ik javascript gebruikt zodat als er een pagina wordt ingeladen met html, dat als er ergens een link wordt toegevoegd dat deze de styling zullen krijgen met `line-animation`.
```js

document.querySelectorAll(".members .content .description a").forEach(function(link) {
  link.classList.add("line-animation");
});
```

