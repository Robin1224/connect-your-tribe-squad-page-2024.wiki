## Individuele project

In mijn individuele project heb ik in de bouwfase niet heel veel bijzonders gedaan. Wel heb ik een likes functie gemaakt als post-component.

```js
// Post route voor likes
app.post("/detail/:id/like", function (request, response) {
  // Gebruik de request parameter id en haal de juiste persoon uit de WHOIS API op
  fetchJson("https://fdnd.directus.app/items/person/" + request.params.id).then(
    (apiData) => {
      // Zet de JSON om tot een javascript object zodat we er iets mee kunnen doen
      try {
        apiData.data.custom = JSON.parse(apiData.data.custom);
      } catch (error) {
        apiData.data.custom = {};
      }

      // Check of er al een likes veld in de custom data zit
      if (apiData.data.custom.fmlikes) {
        // Zo ja, verhoog het aantal likes met 1
        apiData.data.custom.fmlikes = apiData.data.custom.fmlikes + 1;
      } else {
        // Zo nee, maak een likes veld aan en zet het aantal likes op 1
        apiData.data.custom.fmlikes = 1;
      }

      // Stuur de aangepaste data terug naar de WHOIS API
      fetchJson("https://fdnd.directus.app/items/person/" + request.params.id, {
        method: "PATCH",
        headers: {
          "Content-Type": "application/json; charset=utf-8",
        },
        // Zet het custom data object weer om naar een string zodat we het kunnen versturen
        body: JSON.stringify({
          custom: JSON.stringify(apiData.data.custom),
        }),
      }).then(() => {
        response.redirect(303, "/");
      });
    }
  );
});
```

Hopelijk spreken de comments voor zich, en leggen deze de code voldoende uit.

Ik heb een post route aangemaakt in mijn `server.js` bestand. Hier neem ik het `id` parameter uit de URL, en update ik het custom veld van de persoon met dit `id`. Hiervoor heb ik de naam `fmlikes` gebruikt, zodat ik hopelijk niet de likes systemen van andere mensen in de weg zit.

In mijn index.ejs render ik dan bij iedere persoon het volgende form:

```ejs
<form method="POST" action="/detail/<%= person.id %>/like">
  <span><%= person.custom?.fmlikes ? person.custom.fmlikes : 0 %></span>
  <button type="submit" name="like">Like</button>
</form>
```

De form krijgt de method POST, met als action de route die ik aangemaakt heb in `server.js`. Dit betekent dat als er op de submit knop gedrukt wordt, 