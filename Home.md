Layout 1 basic

```css
display: grid;
        gap: .5em;
        grid-template-columns: 1fr 1fr 1fr 1fr;
        grid-template-rows: 1fr 3fr 1fr;
        grid-template-areas:
        "header header header header"
        "nav main main main"
        "footer footer footer footer";
```

elke fr staat voor een lijn. het getal ervoor bepaald de grootte in vergelijking tot de rest.
bij grid-template-rows staat in het midden 3fr zodat de nav en main 60 procent zijn van het scherm.

Bij elke basic layout opdracht pas je deze waardes aan en het aantal lijnen. Zo kan je elke basic layout creëren.