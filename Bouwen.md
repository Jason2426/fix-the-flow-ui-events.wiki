## Wat ik heb geleerd 🧑‍🎓 
Ik heb geleerd bij het maken van diverse micro interacties met verschillende **UI Events** dat er een aantal stappen zijn die je moet ondergaan om het gewenste resultaat te krijgen. 
* Het selecteren van het element wat je interactief wilt maken zodat Javascript weet welk element je een functie wilt geven. 
* De functie aangeven wanneer die uitgevoerd moet worden ( Bijvoorbeeld bij een dblClick, mouseOver of window.Open )
* En als laatste het koppelen van de actie (Als de functie uitgevoerd word wat moet er dan gebeuren? Bijvoorbeeld de achtergrondkleur veranderen of een vette animatie?)

Natuurlijk is dit de basis en is er nog veel meer mogelijk op ander manieren maar dit is wat ik van deze opdracht heb geleerd en ik begrijp de code veel beter als voorheen. 

Naast de stappen die ik hierboven heb beschreven...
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
```

## Wat ik lastig vond / waar ik tegen aan liep ❌ 
De meer advanced UI events zoals DeviceMotion vond ik lastig en heb ik uiteindelijk niet gedaan omdat ik de uitleg ervan simpelweg niet begreep.






