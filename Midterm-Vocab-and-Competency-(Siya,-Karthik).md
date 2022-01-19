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
'''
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
'''

Controller (query selector that matches page with darkmode css onclick)
'''
    document.querySelector('[data-switch-dark]').addEventListener('click', function() {
        document.body.classList.toggle('dark');
    });
'''

View (Dark mode Swith)
'''
<button class="switch" id="darklight" onclick="dark()" data-switch-dark>
    Light
</button>
'''

* Code Sequence, Procedures/Functions, Procedural Abstraction
* OOP, Class, Attribute, Method, Object
* CRUD
* Sort, Search-Linear/Binary