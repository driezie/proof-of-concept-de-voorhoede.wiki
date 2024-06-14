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

JavaScript
Op dit moment gebruik ik nog geen posts