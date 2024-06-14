De kern van het project ligt vooral aan het ontwerp van de pagina. Bij dit ontwerp heb ik met **mobile-first** de website gemaakt. Hierbij heb ik gefocussed op wat de gebruiker als eerste wilt zien.

HTML / EJS

Ik heb bij de homepagina eigenlijk op dit moment nog geen informatie staan. Ik wil evenementen ophalen en nieuws ophalen maar op dit moment staat het nog statisch op de website. Ik heb voor alle vacatures 1 functie gemaakt waarin ik de data doorgeeft en een html format terug krijg:

> / components/vacancy.ejs
```ejs
<li class="vacancy">
    <div class="title">
        <h3>
            <%= item.title %>
        </h3>
        <a class="btn primary" href="/vacancy/<%= item.id %>">Bekijk vacature</a>
    </div>
   
    <div class="details">
        <!-- Uren per week -->
        <% if (item.hours == null) { %>
            <p>- uur</p>
        <% } else { %>
            <p><%= item.hours %> uur</p>
        <% } %>

        <!-- Salaris -->
        <% if (item.salary == null) { %>
            <p>Salaris: -</p>
        <% } else { %>
            <p>Salaris: <%= item.salary %></p>
        <% } %>

        <!-- Baan -->
        <% if (item.employment == null) { %>
            <p>Baan: Onbekend</p>
        <% } else { %>
            <p>Baan: <%= item.employment %></p>
        <% } %>
    </div>
</li>
```

In de bestanden haal ik het op het hetvolgende op:
```ejs
<% data.forEach(item => { %>
    <%- include('components/vacancy', { item: item }) %>
<% }) %>  
```

## Server.js
Ik heb voor de server.js bestanden een simpele methode gebruikt om mijn pagina's in te laden. Dit doe ik omdat dit mij dan minder kost om deze paginas te maken, en dus  ook eventueel als ik de paginas wil uitbreiden.

Ik heb 2 verschillende functies gemaakt. Eentje met statische informatie en eentje waar ik custom data naar doorstuur.

> Statische functie
```js

// Routes om pagina's weer te geven met de thema voorkeur
const pages = ['vacancies', 'about', 'news', 'members', 'contact', 'cases'];

pages.forEach(page => {
  app.get(`/${page}`, (req, res) => {

    if (page === 'vacancies') {
      fetchFromApi('/dda_agencies_vacancies').then(data => {
        console.log(data);
        // Render de template voor elke pagina met het huidige thema en de data van de API
        res.render(page, { data: data.data });
      });
      return;
    } else if (page === 'members') {
      fetchFromApi('/dda_agencies').then(data => {
        // Render de template voor elke pagina met het huidige thema en de data van de API
        res.render(page, { data: data.data });
      });
      return;
    }
    // Render de template voor elke pagina met het huidige thema
    res.render(page);
  });
});
```


> Details functie
```js

const detailPages = ['member', 'vacancy'];

detailPages.forEach(page => {
  if (page === 'member') {
    app.get(`/${page}/:id`, (req, res) => {
      fetchFromApi('/dda_agencies/' + req.params.id + "?fields=*.*").then(data => {
        // Render the template for each page with the current theme and the data from the API
        res.render(page, { member: data.data})
      });
    });
  } else if (page === 'vacancy') {
    app.get(`/${page}/:id`, (req, res) => {
      fetchFromApi('/dda_agencies_vacancies/' + req.params.id + "?fields=*.*").then(data => {
        // Render the template for each page with the current theme and the data from the API
        res.render(page, { data: data.data})
      });
    });
  }
});
```





JavaScript
Op dit moment gebruik ik nog geen posts