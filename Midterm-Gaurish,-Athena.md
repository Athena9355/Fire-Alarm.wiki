<table>
<tr>
<td> Terms </td> <td> Definitions </td> <td> Examples </td>
</tr>
<tr>
<td> Binary/Hexadecimal, Bit, Nibble, Byte </td>
<td> 
<ul><li>Binary: number system that uses only 0 and 1 to represent information. The base of a binary system is 2.</li><li>Hexadecimal: base 16</li></li><li>Bit: smallest unit of storage. Stores either a 0 or a 1.</li><li>Nibble: a collection of 4 bits</li><li>Byte: a collection of 8 bits</li></ul>
</td>
<td> column 3</td> 
</td>
</tr>
</tr>
<tr>
<td> Data, Data Abstraction </td>
<td> <ul><li>Data: a form of stored information</li><li>Data abstraction: a reduction of data to a simplified representation. Example: lists</li></ul> </td>
<td> 

```
if __name__ == "__main__":
    candidate = ["hello", "race car"]
    for word in candidate:
        palindrome = Palindrome(word)
        print(word)
        print(palindrome.analysis)
        print(palindrome.isPalindrome)
```

This code is from the Palindrome test extra credit. The list of words that are being tested are made into a list called candidate. The code that comes after runs every element in the list through the for loop. This is an example of data abstraction because instead of having the same code copied with a different candidate to test both candidates, list provides a simplified representation for both words.
</td> 
</td>
</tr>
</tr>
<tr>
<td> Lossless/Lossy Compression </td>
<td> <ul><li>Lossless Compression: a method of compressing data that allows the data to be fully recovered from the compressed data</li><li>Lossy Compression: a method of compressing data that discards some data from the original file; therefore, the original data cannot be fully recovered from the compressed data.</li></ul> </td>
<td> column 3 </td> 
</td>
</tr>
</tr>
<tr>
<td> Metadata </td>
<td> <ul><li>Metadata: data that describes other data. E.g. the metadata of an image: author, size, resolution of the image</li></ul> </td>
<td>

```
{% for image in images %}
                    <tr>
                        <td>
                            <div>{{image.label}}
                                <meta name="viewport" content="width=device-width, initial-scale=1">

                                </head>
                            </div>
```

In the RGB lab, the code from above codes for the display of the metadata of the images. 
</td> 
</td>
</tr>
</tr>
<tr>
<td> Computer Network, Parallel/Distributed computing </td>
<td> <ul><li>Computer network: connecting of two or more computers to share information</li><li>Parallel computing: computational method that breaks programs into smaller sequences that operates in parallel (at the same time)</li><li>Distributed computing: contains multiple devices that run as a single system.</li></ul> </td>
<td> column 3 </td> 
</td>
</tr>
</tr>
<tr>
<td> Protocol, TCP/IP, HTTP, GET, POST </td>
<td> <ul><li>Protocol: a set of procedure for transmitting data between devices</li><li>TCP: transmission control protocol. defines how to establish and maintain a network conversation</li><li>IP: internet protocol. a number given to every device that is connected to the internet</li><li>HTTP: HyperText Transfer Protocol. standard protocol used to exchange files on the internet. </li><li>GET: is a HTTP method. GET is used to request data from a specific source</li><li>POST: POST is a HTTP method. POST is used to send data to a server</li></ul> </td>
<td> column 3 </td> 
</td>
</tr>
</tr>
<tr>
<td> Library, Dependencies, Import </td>
<td> <ul><li>Library: a set of pre-written code, collection of files</li><li>Dependencies: describes the relationship between activities & specifies the order in which the activities need to be performed</li><li>Import: To convert a file into the required format required by the application.</li></ul> </td>
<td>

```
from flask import Blueprint, render_template, request, url_for, redirect, jsonify, make_response
from flask_restful import Api, Resource
import requests
from crud.model import Users
```

in app_crud.py, 
</td> 
</td>
</tr>
</tr>
<tr>
<td> Web API, REST, FETCH, Async, Request, Response </td>
<td> <ul><li>Web API: an interface that has a set of functions that allows programmers to access specific data of an application.</li><li>REST: aka REST API, RESTful API. an architectural style for an API that uses HTTP requests to access and use data.  </li><li>FETCH: provides a JavaScript interface for accessing and manipulating parts of the HTTP pipeline</li><li>Async API: application programming interfaces that return data for requests either immediately or at a later time</li><li>Request: receiving/requesting information from the server by the client application (e.g. mobile phone) </li><li>Response: the response of the API</li><li>In short, the user interface requests API for data and then the API passes a response to the user.</li></ul> </td>
<td>

```import requests

def get_word(input_word):
    input_word = str(input_word)
    url = "https://dictionary-by-api-ninjas.p.rapidapi.com/v1/dictionary"

    querystring = {"word": input_word}

    headers = {
        'x-rapidapi-host': "dictionary-by-api-ninjas.p.rapidapi.com",
        'x-rapidapi-key': "53c0bdc20bmshd40bff3eddbed53p11401djsn6beee195a713"
    }

    response = requests.request("GET", url, headers=headers, params=querystring)

    return response.text
```

This is an example WebAPI that allows the programmers (us) to pull the corresponding data from the website from the user's input and display the output in HTML form.
</td> 
</td>
</tr>
</tr>
<tr>
<td> Blueprints </td>
<td> <ul><li>Blueprints: a collection of routes and other app-related functions that can be registered on a real application later</li></ul> </td>
<td> column 3 </td> 
</td>
</tr>
</tr>
<tr>
<td> MVC </td>
<td> <ul><li>MVC: stands for model view controller. is a design pattern for relating user interface with underlying data models. The model holds data, the view displays data in a web page, and the controller holds the main logic. </li></ul> </td>
<td> column 3 </td> 
</td>
</tr>
</tr>
<tr>
<td> Code Sequence, Procedures/Functions, Procedural Abstraction </td>
<td> <ul><li>Code Sequence: the sequence of code. can affect </li><li>Procedures: a section of a program that performs a specific task</li><li>Functions: a block of code that is used to perform a single action. Functions can later be called and reused. </li><li>Procedural Abstraction: knowing the function of a procedure without knowing exactly how it performs the function. </li></ul> </td>
<td>
Example of Function:

```        
function drawSnakePart(snakePart) { /*draws the new boxes of snake, i.e. parts of snake*/

        snakeboard_ctx.fillStyle = snake_col; /*color of new part is the same as snake_col defined before*/

        snakeboard_ctx.strokestyle = snake_border; /*color of the border of new part is the same as snake_border defined before*/

        snakeboard_ctx.fillRect(snakePart.x, snakePart.y, 10, 10);
        /*fills in the new part with color + locate the color of the new part to the end of the snake*/

        snakeboard_ctx.strokeRect(snakePart.x, snakePart.y, 10, 10);
        /*draws a border aroudn the new part + locate the border to the end of the snake */
    }
```

Under snakegame.html, the functions drawSnakePart draws boxes, color the boxes, and align them in a line. The function drawSnakePart is later called and reused in other parts of the code.
</td> 
</td>
</tr>
</tr>
<tr>
<td> OOP, Class, Attribute, Method, Object </td>
<td> <ul><li>OOP: Object-Oriented programming is a way that organizes the design of the software to be around data and objects rather than expressly functions and logic. Objects are data fields with unique characteristics.</li><li>Class: Written, defined structure to, ultimately, create an object for OOP. Class is, therefore, a code template for creating objects, giving initial values, and implementing behavior. Template definition of the method and variable particular to that object.</li><li>Attribute: Changeable attribute and component of the program that is interchanged for diff values. Therefore, defines a property of an object/element.</li><li>Method: The distinct logic sequence surrounding OOP.  A programmed procedure that’s part of the class and, as such, included in objects of that class</li><li>Object: Can have more than one method. But, at its core, is an abstract data type with elements of inheritance in some cases. Unlike code and data, OOS is based on integrating the two with the idea of the “object.”</li></ul> </td>
<td>

```
    class _Delete(Resource):
        def delete(self, userid):
            po = user_by_id(userid)
            if po is None:
                return {'message': f"{userid} is not found"}, 210
            data = po.read()
            po.delete()
            return data
```

under app_crud.py, the class delete is created and defined.
</td> 
</td>
</tr>
</tr>
<tr>
<td> CRUD </td>
<td> <ul><li>Crud is Create, Read, Update, and Delete. These 4 terms are emblematic of the basic processes needed in a persistent storage application mechanism. Basically, it’s able to store data even when the device is powered off.</li></ul> </td>
<td> column 3 </td> 
</td>
</tr>
</tr>
<tr>
<td> Sort, Search-Linear/Binary </td>
<td> <ul><li>Sort: Puts the different elements of a list into a certain order (i.e. ascending or descending)</li><li>Linear Search: Scans one item at a time, does not skip any lines or such. As such, increasing the number of elements also increases the search time</li><li>Binary Search: Cuts search in half because the middle element is checked to see if it’s greater or less than the search value and so only needs to be done on either half of the list. Input data needs to be sorted in this type of search, while it does not in a linear search.</li></ul> </td>
<td> column 3 </td> 
</td>
</tr>
</tr>


</table>