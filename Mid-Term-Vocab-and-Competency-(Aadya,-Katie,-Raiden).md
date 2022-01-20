# Binary/Hexadecimal, Bit, Nibble, Byte 
- **Binary:** based around a 2 digit system of 0s and 1s that represent data
- **Hexadecimal:** based around 0-9 and A-F characters that represent data
- **Byte:** consists of 8 bits
- **Bit:** unit of data that is made up of binary
- **Nibble:** Half of a byte (4 bits)
```
  function setConversions(binary) {
        document.getElementById('binary').innerHTML = binary;
        // DOM assignment to Octal conversion
        document.getElementById('octal').innerHTML = parseInt(binary, 2).toString(8);
        // DOM assignment to Hexadecimal conversion
        document.getElementById('hexadecimal').innerHTML = parseInt(binary, 2).toString(16);
        // DOM assignment to Decimal conversion
        document.getElementById('decimal').innerHTML = parseInt(binary, 2).toString(10);
```

**Data, Data Abstraction:** Reduces complexity, hides unnecessary details and helps us focus on the main idea.
```
   const BITS = '{{ BITS }}'; let max = '{{ MAX }}'; let MAX = parseInt(max, 10);
```

# Lossless/Lossy Compression
**Lossless compression** reduces the number of bits stored or transmitted while guaranteeing complete reconstruction of the original data. Everything in the data can be recovered as the original.

**Lossy compression** significantly reduces the number of bits stored or transmitted, only allowing for the reconstruction of the most important details. 

**Metadata:** Data, or background information about certain data. 
- **Ex:** [RGB Lab Code](https://drive.google.com/file/d/1l8uRnTh6FGXMLXf24Frtr56xy2bbJlj_/view?usp=sharing) and [RGB image on website](https://drive.google.com/file/d/1WKKz2eWaX_v9P92rXh2PeYQ86zHK-QTl/view?usp=sharing)


**TCP/IP:** The two primary components of the Internet Protocol suite and allows for computers to communicate across the Internet and networks.

**Hypertext Transfer Protocol:** a protocol that lets us view and uploads web pages and files on the Web

**Parallel Computing:** Breaking a task into smaller parts by using several processors or computers all working on the same task, similar to distributed computing but includes processors

**Distributed Computing:**  Multiple computers running on the same system

**Computer Network:** Interconnected computer networks that can exchange data and share resources with each other. 

**Library:** A library lets coders use already existing code in collections to make coding easier and more efficient. Coders can also code with confidence. 

```
from flask import Blueprint, render_template, request, url_for, redirect, jsonify, make_response
```


**Dependencies:** A specific function or library required for a part of the code to run properly
```
    {% extends "layouts/about_us.html" %}
```

**GET and POST:**
- **Get:** Requests data from the server
- **Post:** Submits data into the server 
- **Ex:** [main.py](https://github.com/Tyler929/WalkieTalkies/blob/main/main.py#L65)

**Import:** Importing allows references to external code or libraries, which makes coding much easier.
```

import requests
def get_numberfact(english_test):
```



# Web API, REST, FETCH, Async, Request, Response
**API:** Application Program Interface, more specifically a web API is one that is accessed over the internet by HTTP. It’s similar to a library in the fact that it is technically stored externally in a different location, but different in that it requires a connection to use it, whereas if the library is already installed, the program should be able to run it. One example of this is rapidapi APIs. In this example specifically, it grabs it from the “url = https://trivia-by-api-ninjas.p.rapidapi.com/v1/trivia” part and has parameters afterwards to set up the rest of the API for the person to use on their website before returning it to the frontend HTML page.

```
  url = "https://trivia-by-api-ninjas.p.rapidapi.com/v1/trivia"
    querystring = {"category":"sciencenature","limit":"1"}
    headers = {
        'x-rapidapi-host': "trivia-by-api-ninjas.p.rapidapi.com",
        'x-rapidapi-key': "6279ac9b7amsh7dc015c7d7746fbp1f4d65jsn125b0c500438"
    }
    response = requests.request("GET", url, headers=headers, params=querystring)
    output = json.loads(response.text)
    print(output)
    return render_template("profiles/kurtis.html", question=output)
```

**REST:** Somewhat of a standardization of APIs(from what I know) and is simply a set of constraints for APIS. Can use, GET, PUT, POST, DELETE which is similar to the CRUD model of Create, Read, Update, Delete.

**FETCH/Async:** With Fetch, you get a response and then process that response to look at data within it. Fetch also allows for an asynchronous operation between Javascript and backend where you don't have to wait for the result. Asynchronous data access occurs within our database, and here's a link to our 
```
 def create(self):
        try:
            # creates a person object from Users(db.Model) class, passes initializers
            db.session.add(self)  # add prepares to persist person object to Users table
            db.session.commit()  # SqlAlchemy "unit of work pattern" requires a manual commit
            return self
        except IntegrityError:
            db.session.remove()
            return None

    # CRUD read converts self to dictionary
    # returns dictionary
    def read(self):
        return {
            "userID": self.userID,
            "name": self.name,
            "email": self.email,
            "password": self.password,
            "phone": self.phone,
            "query": "by_alc"  # This is for fun, a little watermark
        }

    # CRUD update: updates users name, password, phone
    # returns self
    def update(self, name, password="", phone=""):
        """only updates values with length"""
        if len(name) > 0:
            self.name = name
        if len(password) > 0:
            self.password = password
        if len(phone) > 0:
            self.phone = phone
        db.session.commit()
        return self

    # CRUD delete: remove self
    # None
    def delete(self):
        db.session.delete(self)
        db.session.commit()
        return None
```


**Request/Response:** They go hand-in-hand similar to GET and POST

```
@app.route('/aadya_aboutme_api', methods=['GET', 'POST'])
```

**Blueprints:** In terms of how it goes with Flask, a Blueprint is similar to the {% extends ____.html %} but at a much greater degree in a sense that it will rewrite the overall application or website that exists depending on the blueprint. For instance in both init.py(initialization python files) for the nighthawk_csp website,  it imports and utilizes Blueprints to change the directory to use as its static, template, and main folder.

```# Default URL
@app_crud.route('/')
def crud():
    """obtains all Users from table and loads Admin Form"""
    return render_template("crud.html", table=users_all())
```
**MVC:** Model-View-Control, a design approach/pattern. The model represents the backend, javascript, or python function handling the data. The View part is mainly the HTML, which takes in the input. The Control sends the input value to the backend and returns the output. 
* Our whole CRUD Database is an example of this: The model is the backend code of the database, the view is the crud.html and search.html pages. Lastly, the Control is entering the input and receives the output. [MVC Implemented in CRUD](https://github.com/Athena9355/Fire-Alarm/commit/af58b7e43a8cabb66942afd01b8e6c66e0d2d7bf)

# Procedures/Procedural Abstraction/ Code Sequence
**Procedures**: Procedures contain 3 main steps. The first step is naming the procedure, which you need to do because you want to name it something logical based on what the procedure does. The next step is determining the parameters. Parameters are numbers within the parentheses in a procedure. An example of a procedure is add(3,4), where 3 and 4 are the arguments, and summarize(num1, num2), where num1 and num2 are the parameters. The last step in the procedure is to add a return value, which ends the procedure. The return value is basically an output.
```
def get_numberfact(english_test):
```

**Procedural Abstraction:** Is simply the act of creating and utilizing procedures. For instance in [this file](https://github.com/MadCacti/PARK-tech/blob/main/main.py) throughout lines 86 to 216, there is a frequently used algorithm that essentially averages values, but is used repetitively. Instead what can be done is that a procedure can be used and called whenever that calculation is needed. A procedure in here is in fact being made in lines 78-83, but was commented out to experiment with how to use the procedure properly.

**Code Sequence:** The intended way code should run in step by step directions. For example, you can’t display a sum before the calculation is done. If display(sum) was shown before “sum = x + y” you would simply only get an output of 0, which is not the intended outcome.
Example: 
```
sum = 0
x = 2
y = 4
sum = x + y
display(sum) 
```

# OOP, Class, Attribute, Method, Object
**OOP:** Object Oriented Programming, essentially a programming language in which is based around Classes and Objects, which are the variables and such that are ‘utilized’ by functions and in a sense generalized by Classes based on what happens to those objects.

**Class:** data and functions library
```
class Users(db.Model):
    # define the Users schema
    userID = db.Column(db.Integer, primary_key=True)
    name = db.Column(db.String(255), unique=False, nullable=False)
    fav_res = db.Column(db.String(255), unique=False, nullable=False)
    fav_food = db.Column(db.String(255), unique=False, nullable=False)
```


**Attribute:** Anything that defines an object, element or file in code. It could be set to specific values or simply a name for later usage. For example in javascript, the line “var x = document.getElementById(id)” will assign the variable x to whatever value is given in some part of the html part itself. An example in one of our code is 
```
 var isbn = document.getElementById('isbninput').value;
```

where the variable “isbn” is assigned whatever value is imputed into the <input> with the id of “isbninput”.

**Method:** A method is like a function in javascript where it is only to run when it is called. In the same example for Attribute, the function “initialize” is a method that is called on the click of the button “Find”.
