List of tech terms required to show year-to-date competency
* Binary/Hexadecimal, Bit, Nibble, Byte 
Binary is a 
* Data, Data Abstraction
* Lossless/Lossy Compression
* Metadata
* Computer Network, Parallel/Distributed computing
* Protocol, TCP/IP, HTTP, GET, POST
* Library, Dependencies, Import
* Web API, REST, FETCH, Async, Request, Response
     * API - Application Programming Interface
     * Fetch - Used to pull a server, library, or data and load the information on to your page.
     * Async
          * The function operates asynchronously via event loop
          * It uses an implicit Promise to return the result
Example: API using Fetch as an async-await function 
```
    async function getLatestCOVID19Data()
    {
        await fetch("https://covid-193.p.rapidapi.com/statistics", {
            "method": "GET",
            "headers": {
                "x-rapidapi-host": "covid-193.p.rapidapi.com",
                "x-rapidapi-key": "9fb1283360mshedc514375b603d6p156a26jsna7cd4ca5744a"
            }
        })
            .then(response => response.json())
            .then(response => {
                console.log("COVID 19 API object:");
                console.log(response);
                console.log("\n");
```



* Blueprints
* MVC
     * Model View Control, which explains how the three entities work together. 
     * Model 
          * Handles the data
          * The Controller gets all of its data information from the Model

     * Controller 
          * Handles information between the model and the view
          * Deals with user handles

     * View 
          * Handles presenting the information
          * Front-end HTML Pages 

Ex: Darkmode SCSS

Model (SCSS Darkmode data)
```
:root {
  --color-page-background: #{$color-gray-dark};
  --color-text: #{$color-black};
  --color-border: #{$color-black};
}
.dark {
  --color-page-background: #{$color-black};
  --color-text: #{$color-white};
  --color-border: #{$color-white};
}
```

Controller (query selector that matches page with darkmode css onclick)
```
    document.querySelector('[data-switch-dark]').addEventListener('click', function() {
        document.body.classList.toggle('dark');
    });
```

View (Dark mode Swith)
```
<button class="switch" id="darklight" onclick="dark()" data-switch-dark>
    Light
</button>
```

* Code Sequence, Procedures/Functions, Procedural Abstraction
* OOP, Class, Attribute, Method, Object
     * Object Oriented Programming
     * Class - Design where everything is defined
     * Object - an instance of a class
     * Attribute - a variable stored in a class
     * Method - a function stored in a class

* CRUD
* Sort, Search-Linear/Binary