List of tech terms required to show year-to-date competency
* **Binary/Hexadecimal, Bit, Nibble, Byte**
Binary is a

***
 
* **Data, Data Abstraction**

***

* **Lossless/Lossy Compression**

***

* **Metadata**

***

* **Computer Network, Parallel/Distributed computing**

***

* **Protocol, TCP/IP, HTTP, GET, POST**

***

* **Library, Dependencies, Import**

***

* **Web API, REST, FETCH, Async, Request, Response**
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
                "x-rapidapi-key": "xxxxxxxxxxxx"
            }
        })
            .then(response => response.json())
            .then(response => {
                console.log("COVID 19 API object:");
                console.log(response);
                console.log("\n");
```


***


* **Blueprints**
     * Connects a collection of files and other elements to the application
```
# blueprint defaults https://flask.palletsprojects.com/en/2.0.x/api/#blueprint-objects
app_crud = Blueprint('crud', __name__,
                     url_prefix='/crud',
                     template_folder='templates/crud/',
                     static_folder='static',
                     static_url_path='assets')
```

* **MVC**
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

***

* **Code Sequence, Procedures/Functions, Procedural Abstraction**
     * Order in which code is executed
     * A function is a procedure that returns a value
     * Procedural Abstraction - Deletes duplicate code --> the act of using functions and procedures efficiently
```
$(document).ready(function(){
            $('#eatery').on('change', function() {
                // in-n-out
                if ( this.value == '0')
                {
                    $("#innout").show();
                }
                else
                {
                    $("#innout").hide();

                    // breakfast republic
                    if ( this.value == '1')
                    {
                        $("#br").show();
                    }
                    else
                    {
                        $("#br").hide();
                    }
``` 
```
    function sum(){
        var val1 = document.getElementById('inc').value;
        var val2 = document.getElementById('inc1').value;
        var sum = Number(val1) + Number(val2);
        document.getElementById('total').value = sum;
    }
```

***

* **OOP, Class, Attribute, Method, Object**
     * Object Oriented Programming
     * Class - Design where everything is defined
     * Object - an instance of a class
     * Attribute - a variable stored in a class
     * Method - a function stored in a class
```
class Palindrome:
    # palindrome initializer method
    def __init__(self, candidate):
        # input values
        self._candidate = candidate  # input string
        self._length = len(candidate)  # input length
        # analysis values
        self._is_a_palindrome = False  # initialize status
        self._az09 = re.sub(r'[^a-zA-Z0-9]', '', self._candidate)  # alpha numeric characters
        self._analysis = []  # array of tests
        self._tests = 0  # counter of tests performed
        # evaluate for palindrome
        self.is_palindrome()

    # palindrome tester method
    def is_palindrome(self):
        c = self._az09
        # Run loop from 0 to len/2 of string (middle is exit point)
        tests = int(len(c) / 2)
        for i in range(0, tests):
            front = c[i];
            back = c[len(c) - i - 1]
            if front.lower() == back.lower():
                self.logger(front, back, True)
                self._tests += 1
            else:
                self.logger(front, back, False)
                return
        self._is_a_palindrome = True
        return

     # instantiate the Palindrome class
     Mom = Palindrome("Mom")
     Woo = Palindrome("Woo")

    # access the class attributes
    print(f"Mom is {Mom._is_a_palindrome}")
    print(f"Woo is {Woo._is_a_palindrome}")
```

***

* **CRUD**
     * Create, Read, Update, and Delete
          - Create: New data being added to the database
          - Read: See all the database
          - Update: Change information in data
          - Delete: Remove certain data with values to identify it 
```
# CRUD create/add
@app_crud.route('/create/', methods=["POST"])
def create():
    """gets data from form and add it to Users table"""
    if request.form:
        po = Users(
            request.form.get("name"),
            request.form.get("fav_res"),
            request.form.get("fav_food"),
        )
        po.create()
    return redirect(url_for('crud.crud'))
```

```
# CRUD read
@app_crud.route('/read/', methods=["POST"])
def read():
    """gets userid from form and obtains corresponding data from Users table"""
    table = []
    if request.form:
        userid = request.form.get("userid")
        po = user_by_id(userid)
        if po is not None:
            table = [po.read()]  # placed in list for easier/consistent use within HTML
    return render_template("crud.html", table=table)
```

```
# CRUD update
@app_crud.route('/update/', methods=["POST"])
def update():
    """gets userid and name from form and filters and then data in  Users table"""
    if request.form:
        userid = request.form.get("userid")
        name = request.form.get("name")
        po = user_by_id(userid)
        if po is not None:
            po.update(name)
    return redirect(url_for('crud.crud'))
```
          
```
# CRUD delete
@app_crud.route('/delete/', methods=["POST"])
def delete():
    """gets userid from form delete corresponding record from Users table"""
    if request.form:
        userid = request.form.get("userid")
        po = user_by_id(userid)
        if po is not None:
            po.delete()
    return redirect(url_for('crud.crud'))
```

***
 
* **Sort, Search-Linear/Binary**
     * Sort: Puts the different elements of a list into a certain order
     * Linear Search: Scans one item at a time, does not skip any lines or such.
     * Binary Search: Cuts search in half and checks the middle element if it’s greater or less than the search value
![Binary Search](https://hackernoon.com/hn-images/1*DOR__3reJYPwGuyytG520g.jpeg)