## Voorbeeld Button 1 

> Bron [UI Double click event](https://developer.mozilla.org/en-US/docs/Web/API/Element/dblclick_event)

``` javascript
Javascript 

//Selecteren van het element
let frontend = document.querySelector('#first')

//Functie toevoegen
frontend.addEventListener("dblclick", function () {

// Koppelen van een actie
  frontend.classList.add("changeColor");
})

