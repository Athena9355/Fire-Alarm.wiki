### Overview of the CB  "Create Performance Task"
* Students (us) will design and implement a program that has a goal to solve a problem, enable innovation, or express creativity.
* Our submission will include the elements listed below.
> * PDF file that contains the code
> * a video
> * written response
* We will be working in teams of two: Athena and Gaurish. We will work together on the program. 


### Rubric from CB
![image](https://user-images.githubusercontent.com/89221238/153533327-a417dc54-246a-4516-a4b6-0a90b661281e.png)
![image](https://user-images.githubusercontent.com/89221238/153533372-e12d624a-8888-42da-8ac0-60b1bf5f37a0.png)
![image](https://user-images.githubusercontent.com/89221238/153533386-3b97dbc5-b9a7-4863-a407-cde5ce5012a0.png)
![image](https://user-images.githubusercontent.com/89221238/153533400-ea9b171f-161d-452a-a344-47706fff6f2a.png)



### Description and Outline
* In my create task project, I intended to create a memory game to improve my brain power. It enhances one’s memory through a fun and interactive game. 
* The purpose of it is a memory game, where an array of 4 by 4 cards will be displayed. As there will be 16 cards total, there will be 8 unique images. The user must find the pairs for all the images by flipping 2 cards one by one. 
  * If the cards match up, then those cards will disappear. 
  * If the 2 cards do not match up, then both the cards will be flipped over again, and the user will be prompted to try again. 
* This is repeated until the user is able to pair all the cards with their matching images. 
* The cards will be created through HTML, as well as the images, and all the scripting will be done is JavaScript. 
  * When the cards are clicked, the generic card image will be replaced with the unique image. 
    * JS: if (image_card1) == (image_card2), then card1 and card2 disappear. 
    * If not, return back the generic cards of the 2 cards. 
  * Using JS, I also need to make sure that all the other cards will be unclickable if 2 cards are already showing. 
* Features that I hope to add is a timer, that records how long the user takes to play the game. 
I also hope to jumble the cards upon refresh of the page, so the user can play it multiple times. 


### Progress for Weeks 9 and 10: my commits for [create task](https://github.com/Athena9355/Fire-Alarm/commits?author=AadyaDaita). 
* In Week 9 and 10, I created the basic cards set up. When you click on the cards, the images will be replaced with a card image. However, the code is a bit long and repetitive, so this weekend, I hope to make the code more efficient but creating only 1 function instead of 6
* In addition to this, I also created a function where you were to give it a min and max value, then it would generate a random card_back#
* So far, from the requirements, I have:
  * an input and output, where the input is clicking and the and output is changing the image.
  * I have data attraction, in the form of variables. Each of the card images are being referenced with a variable. I plan on adding a list of cards, instead of having a bunch of image tags. This meets the video requirements from the college board!. 
* So far, the PBL integration:
  * in my code comes from the image swap function. I reused some of the code from my about me page. 
  * I used functions/procedures and followed the steps of creating one. These include naming it, setting the parameters, and having a defined output. 
  * I also used data abstraction by variables. I have an integer and string abstracted. 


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

_**3C (managing complexity)**_: This list activity is extremely crucial to my code, as it excellently manages the complexity of the program. The existence of the list allows for me to easily access each element of the list, and sequentially assign a value, or function to each of the card elements. I am doing this using the forEach method, as it allows to loop through each card. If the list was not present in my code, I would have had to manually add the eventListener each image, making the code overbearing, and redundant. It would also create immense room for error, causing any small typo to break the code. 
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

_**4C (testing)**_: fhejsk