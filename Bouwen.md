## Wat ik heb geleerd 🧑‍🎓 
Ik heb geleerd bij het maken van diverse micro interacties met verschillende **UI Events** dat er een aantal stappen zijn die je moet ondergaan om het gewenste resultaat te krijgen. 
* Het selecteren van het element wat je interactief wilt maken zodat Javascript weet welk element je bedoelt 
* De functie aangeven wanneer die uitgevoerd moet worden ( Bijvoorbeeld bij een dblClick, mouseOver of window.Open )
* En als laatste het koppelen van de actie (Als de functie uitgevoerd word wat moet er dan gebeuren? Bijvoorbeeld de achtergrondkleur veranderen of een vette animatie?)

***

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

