Ik vond het nog erg moeilijk te volgen, maar ik snapte wel ongeveer waarom je  bepaalde code schreef. Ik heb ook comments erbij gezet waarbij het duidelijker word wat er met die code word gedaan.

## De code
```    <script>
      function playSound(e) {
        const audio = document.querySelector(`audio[data-key="${e.keyCode}"]`);
        const key = document.querySelector(`.key[data-key="${e.keyCode}"]`);
        if (!audio) return; //stop the function from running
        audio.currentTime = 0; //rewind to the start (je kan heel snel de toets weer klikken)
        audio.play();
        key.classList.add("playing");
      }

      function removeTransition(e) {
        if (e.propertyName !== "transform") return; //Skip it if it's not a transform
        this.classList.remove("playing");
      }

      const keys = document.querySelectorAll(".key");
      keys.forEach((key) =>
        key.addEventListener("transitionend", removeTransition)
      );
      window.addEventListener("keydown", playSound);
    </script>
```


Wat ik heb geleerd:
* Dat je met; "if (!audio) return;" een actie kunt stop zetten. 
* Dat je een transition nodig hebt in je CSS
* Dat je een class .playing nodig hebt die laat zien wat er moet veranderen als je ergens iets mee doet.
* Om deze class aan te spreken of ergens aan toe te voegen gebruik je: key.classList.add("playing");
* Om deze class weer ergens van de verwijderen gebruik je: this.classList.remove("playing"); (this spreekt de key aan)