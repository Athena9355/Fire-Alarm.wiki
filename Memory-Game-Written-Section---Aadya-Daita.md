### Written Section of the Performance Task
_**4A (purpose)**_:
Many young kids, today are addicted to screens and are not as experienced at solving puzzles or playing other brain games. My memory game **project helps mitigate** this issue, as kids are challenged to remember pictures by visual recognition and match all the cards with their pairs. This ultimately contributes to increasing their brainpower. The **input** is the user clicking the cards with their mouse, and the **output** is the cards displaying themselves. When two cards are clicked, the **output** is responsible for matching the two cards. If the cards are the same, they are inactive throughout the rest of the game. If they are not the same, both cards are flipped over.

_**3B (data abstraction)**_:
Here is an example of data attraction: all the images for the cards used in the game are stored under a section list called "memory-game", and each singular card is an element, "memory-card". Each element has a value assigned to it, to recognize its identity. 

```
<section class="memory-game">
    <div class="memory-card" data-value="aurelia">
        <img class="front-face" src="/static/images/aurelia.svg" alt="Aurelia" />
        <img class="back-face" src="/static/images/Card_back_10.svg" alt="JS Badge" />
    </div>
    <div class="memory-card" data-value="aurelia">
        <img class="front-face" src="/static/images/aurelia.svg" alt="Aurelia" />
        <img class="back-face" src="/static/images/Card_back_10.svg" alt="JS Badge" />
    </div>

    <div class="memory-card" data-value="vue">
        <img class="front-face" src="/static/images/vue.svg" alt="Vue" />
        <img class="back-face" src="/static/images/Card_back_10.svg" alt="JS Badge" />
    </div>
    <div class="memory-card" data-value="vue">
        <img class="front-face" src="/static/images/vue.svg" alt="Vue" />
        <img class="back-face" src="/static/images/Card_back_10.svg" alt="JS Badge" />
    </div>

    <div class="memory-card" data-value="angular">
        <img class="front-face" src="/static/images/angular.svg" alt="Angular" />
        <img class="back-face" src="/static/images/Card_back_10.svg" alt="JS Badge" />
    </div>
    <div class="memory-card" data-value="angular">
        <img class="front-face" src="/static/images/angular.svg" alt="Angular" />
        <img class="back-face" src="/static/images/Card_back_10.svg" alt="JS Badge" />
    </div>

    <div class="memory-card" data-value="ember">
        <img class="front-face" src="/static/images/ember.svg" alt="Ember" />
        <img class="back-face" src="/static/images/Card_back_10.svg" alt="JS Badge" />
    </div>
    <div class="memory-card" data-value="ember">
        <img class="front-face" src="/static/images/ember.svg" alt="Ember" />
        <img class="back-face" src="/static/images/Card_back_10.svg" alt="JS Badge" />
    </div>

    <div class="memory-card" data-value="backbone">
        <img class="front-face" src="/static/images/backbone.svg" alt="Backbone" />
        <img class="back-face" src="/static/images/Card_back_10.svg" alt="JS Badge" />
    </div>
    <div class="memory-card" data-value="backbone">
        <img class="front-face" src="/static/images/backbone.svg" alt="Backbone" />
        <img class="back-face" src="/static/images/Card_back_10.svg" alt="JS Badge" />
    </div>

    <div class="memory-card" data-value="react">
        <img class="front-face" src="/static/images/react.svg" alt="React" />
        <img class="back-face" src="/static/images/Card_back_10.svg" alt="JS Badge" />
    </div>
    <div class="memory-card" data-value="react">
        <img class="front-face" src="/static/images/react.svg" alt="React" />
        <img class="back-face" src="/static/images/Card_back_10.svg" alt="JS Badge" />
    </div>
</section>

```

And here is a place where the memory game list is invoked. The first line defines the variable cards (each card in the "memory-game" list or each "memory-card". The second line loops through all the elements in the "memory-game" list and are assigned an eventListener to them, so if any of the cards are clicked, flipCard will be invoked. 

```
const cards = document.querySelectorAll('.memory-card');
cards.forEach(card => card.addEventListener('click', flipCard))
```

_**3C (managing complexity)**_: This list activity is extremely crucial to my code, as it manages the complexity of the program. The existence of the list allows for me to easily access each element of the list, sequentially assign a value, or invoke a function on any of the list elements (cards). I am doing this using the forEach method, as it allows me to loop through each card. If the list were not present in my code, I would have to manually add the eventListener for every card (image), making the code overbearing, and redundant. It would also create immense room for error, causing any small typo to break the code. 
```
cards.forEach(card => card.addEventListener('click', flipCard))
```

_**3B(procedural abstraction)**_:  

Here is the function uses parameters:
```
cards.forEach(card => card.addEventListener('click', flipCard))
 function flipCard() {
        this.classList.toggle('flip');
}

```

Using the card.addEventListener, when a card is clicked, all the information about which card is clicked is known. This information is sent to flipCard as a **parameter**, causing the flipCard function to toggle the clicked card. This essentially reveals the clicked card or rotates in 180 degrees. This means we used it as a parameter to flipCard, a step that is crucial to play the memory game. 

Here is a function that is being invoked:
```
  function flipCard() {
        this.classList.toggle('flip');


        //first card
        if (!hasFlippedCard) {
            hasFlippedCard = true;
            firstCard = this;

        }
            //second card
           else{
                hasFlippedCard = false
            secondCard = this

            console.log(firstCard.dataset.value);
            console.log(secondCard.dataset.value);
            checkMatch()
            }
    }

 function checkMatch(){

        if(firstCard.dataset.value === secondCard.dataset.value) {
            //if it a match
           disableCards()
        }
        else{
            //cards did not match
            unflip()
            console.log("cards did not match")
        }


    }
```
In the flipCard function, we are accounting for two cards to be clicked and then result in them being flipped. When two of the cards are flipped, then a checkMatch function is **invoked**. This checkMatch function checks if the two flipped cards are the same or not. The checkMatch function invokes a function if the cards are the same, and invokes a separate function if they are not. As seen, checkMatch is being invoked else wherein the code, causing it to run it. This function is crucial to the program, as it is necessary that we check if the cards match to proceed in the game. 


_**2B (algorithmic implementation)**_: The below code segment utilizes the basic steps of an algorithm: sequencing, selection, and iteration. In this segment, the **sequencing** is seen through the code being run in the exact order that was typed. Here, hasFlippedCard is set to false, before the flipCard function is called. After it is called, hasFlippedard is set to true, meaning the first card was clicked. If a card is clicked again, it would go into the flipCard function again. However, this time, hasFlippedCard will be true. There is an if conditional for this case; if it is true, then hasFlippedCard is false again. This would signify the second card is clicked. After two cards have been flipped, we need to check if the cards match, so the checkMatch function is invoked. As seen, the code is following order, as it goes straight down, like a list. 

Moving on to the **selection**, let's explore inside the checkMatch function. There is selection being displayed, as a decision is taken, according to the circumstances. If the two cards match, then we must invoke the function disableCards. The disableCards() makes sure the matching cards are frozen, and are no longer clickable. Else, if they don't match, then the unflip function would be invoked. The unflip() unflips both the cards, do they have hidden again. This selection is done through an if/else condition.

Lastly, I used **iteration**. As each card in the memory game list is assigned an eventListener, so, when the card is clicked, the below functions are evaluated for them. We are looping through all the cards, making this iteration. 


```
cards.forEach(card => card.addEventListener('click', flipCard))
 let firstCard, secondCard;
let hasFlippedCard = false;
    function flipCard() {
        this.classList.toggle('flip');


        //first card
        if (!hasFlippedCard) {
            hasFlippedCard = true;
            firstCard = this;

        }
            //second card
           else{
                hasFlippedCard = false
            secondCard = this

            console.log(firstCard.dataset.value);
            console.log(secondCard.dataset.value);
            checkMatch()
            }
    }

    function checkMatch(){

        if(firstCard.dataset.value === secondCard.dataset.value) {
            //if it a match
           disableCards()
        }
        else{
            //cards did not match
            unflip()
            console.log("cards did not match")
        }


    }

    function disableCards(){
        firstCard.removeEventListener('click', flipCard)
        secondCard.removeEventListener('click', flipCard)
        console.log("cards matched!");

    }

    function unflip(){
        setTimeout(() => {
            firstCard.classList.remove('flip')
            secondCard.classList.remove('flip')

        }, 300);

    }

```

_**4C (testing)**_: Using the list in 3C, below are the two calls that pass different arguments. 

```
        document.getElementById("demo").addEventListener("click", reload);
        function reload() {
            location.reload();
        }

```

At the bottom of the page, I have a javascript button. The **argument** in this situation is the clicking of the button. When the button is clicked, it is a call for the reload function to be executed. The **condition** that is being tested is whether or not the button is clicked. The end **result** of this is the page being reloaded, which resets all the values of the list elements (cards). 

```
cards.forEach(card => card.addEventListener('click', flipCard))
 function flipCard() {
        this.classList.toggle('flip');
}
```
Here is the flipCard call, which uses the list in 3C as an **argument**. Essentially, the addEventListener on each card is assigned through the forEach. Then, if a card is clicked, the value of the card is given to the flipCard call. This means that the value of the card is an argument for the flipCard call. When flipCard is invoked, the **condition** is whether the card is toggled or not. The **result** is the clicked card being toggled or is flipped 180 degrees. 

