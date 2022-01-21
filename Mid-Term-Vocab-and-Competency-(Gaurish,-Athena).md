Topics to Present




|  Terms  | Definitions | 
| ------------- | ------------- | 
| Binary/Hexadecimal, Bit, Nibble, Byte  | <ul><li>Binary: number system that uses only 0 and 1 to represent information. The base of a binary system is 2.</li><li>Hexadecimal: base 16</li></li><li>Bit: smallest unit of storage. Stores either a 0 or a 1.</li><li>Nibble: a collection of 4 bits</li><li>Byte: a collection of 8 bits</li></ul> | 

```Binary/Hexadecimal
        function add(n) {
            let binary = getBits();
            // convert to decimal and do math
            let decimal = parseInt(binary, 2);
            if (n > 0) {  // PLUS
                decimal = MAX === decimal ? 0 : decimal += n; // OVERFLOW or PLUS
            } else  {     // MINUS
                decimal = 0 === decimal ? MAX : decimal += n; // OVERFLOW or MINUS
            }
            // convert the result back to binary
            binary = decimal_2_base(decimal, 2);
            // update conversions
            setConversions(binary);
            // update bits
            for (let i = 0; i < binary.length; i++) {
                let digit = binary.substr(i, 1);
                document.getElementById('digit' + i).value = digit;
                if (digit === "1") {
                    document.getElementById('bulb' + i).src = "https://toppng.com/uploads/preview/ios-emoji-electric-light-bulb-11536089423qhg73fkoau.png";
                    document.getElementById('butt' + i).innerHTML = "Turn Off";
                } else {
                    document.getElementById('bulb' + i).src = "https://www.pngfind.com/pngs/m/108-1081118_free-png-download-transparent-light-bulb-clipart-png.png";
                    document.getElementById('butt' + i).innerHTML = "Turn On";
                }
            }
        }
```
![](https://i.ytimg.com/vi/gs4Sb4ar4qw/maxresdefault.jpg)
|  Terms  | Definitions |
| ------------- | ------------- | 
| Data, Data Abstraction  | <ul><li>Data: a form of stored information</li><li>Data abstraction: a reduction of data to a simplified representation. Example: lists</li></ul>  | 

```Lists
 var arr = ["Yummy Sushi", "Manna Korean BBQ",
            "China Max", "Pho Ca Dao & Grill", "Saigon on Fifth",
            "Amarin Thai Restaurant", "Spices Thai Cafe", "PB Sushi",
            "Full Moon Sushi & Kitchen Bar","The Joint",
            "Saiko Sushi", "Mizu", "Lotus Thai Cuisine", "Sushi Mori", "P.F. Chang's", "Alvaro's Mexican Food", "Turmeric Thai Kitchen",
            "Dumpling Inn", "Shiku",
            "Azuki Sushi", "Swaddee Thai Restaurant", "Din Tai Fung",
            "Sushi Deli 2 Restaurant", "Nobu San Diego", "Nobu San Diego",
            "Nobu San Diego","Harney Sushi"];
```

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

![](https://st3.depositphotos.com/1008801/15684/v/1600/depositphotos_156849170-stock-illustration-paper-shopping-bag-full-of.jpg)
|  Terms  | Definitions |
| ------------- | ------------- |
| Lossless/Lossy Compression  | <ul><li>Lossless Compression: a method of compressing data that allows the data to be fully recovered from the compressed data</li><li>Lossy Compression: a method of compressing data that discards some data from the original file; therefore, the original data cannot be fully recovered from the compressed data.</li></ul>  | <ul><li>item1</li><li>item2</li></ul>  |

```Lossless/ly

Lossless: ZIP file (.zip) & GNU tool (.gzip)
Lossly: TIFF (.tiff), GIF (.gif), and PNG (.png) files

```

![](https://www.primeinspiration.com/wp-content/uploads/2016/09/video-compression.jpg)
![Lossless](https://media1.popsugar-assets.com/files/thumbor/2VpLVXWnRiVajlnV5LzHPuKUdzw/fit-in/2048xorig/filters:format_auto-!!-:strip_icc-!!-/2012/08/35/3/301/3019466/4f78d9e280879d11_folded_notes/i/Passing-Origami-Style-Folded-Notes.jpeg)
![](https://16sparrows.typepad.com/.a/6a00d834515a1f69e2017d424ea9a3970c-800wi)
|  Terms  | Definitions |
| ------------- | ------------- |
| Metadata  | <ul><li>Metadata: data that describes other data. E.g. the metadata of an image: author, size, resolution of the image</li></ul>  | <ul><li>item1</li><li>item2</li></ul>  |

```Metadata

def image_data(path=Path("static/assets/"), img_list=None):  # path of static images is defaulted
    if img_list is None:  # color_dict is defined with defaults
        img_list = [
            {'source': "lovethispic.com", 'label': "Light Bulbs with Fence by name-of-author",
             'file': "35108-Pretty-Halloween-Bokeh.jpg",},
            {'source': "google.com", 'label': "Dark Nature", 'file': "Darknature6.jpg"},
             {'source': "google.com", 'label': "Rose", 'file': "rose.jpg"},
             {'source': "nature.jpg", 'label': "Nature", 'file': "nature.jpg"},
             {'source': "unsplash.com", 'label': "Flowers", 'file': "flowers.jpg"},
             {'source': "iconsdb.com", 'label': "White square", 'file': "white-square-16.png"},
        ]

```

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

![](https://media-cdn.tripadvisor.com/media/photo-s/0b/34/36/bf/in-the-museum-building.jpg)
|  Terms  | Definitions |
| ------------- | ------------- |
| Computer Network, Parallel/Distributed computing  | <ul><li>Computer network: connecting of two or more computers to share information</li><li>Parallel computing: computational method that breaks programs into smaller sequences that operates in parallel (at the same time)</li><li>Distributed computing: contains multiple devices that run as a single system.</li></ul>  | <ul><li>item1</li><li>item2</li></ul>  |

```
Computer Network: When we zoom together as a class and PUSD wifi sort of connects our computers.
Parallel Computing: The parts of like-new computers that will have several different parts, cores, and processors that work together. Perhaps like multiple programs working together on a computer.
Distributed computing: If we needed more than one device like bitcoin mining
```
![](https://content.fortune.com/wp-content/uploads/2021/05/GettyImages-1231875304-e1620921270403.jpg)
![](https://arc-anglerfish-washpost-prod-washpost.s3.amazonaws.com/public/MZ2KB5T3NQI6VIJQ35LTI2PQSQ.jpg)

|  Terms  | Definitions |
| ------------- | ------------- |
| Protocol, TCP/IP, HTTP, GET, POST  | <ul><li>Protocol: a set of procedure for transmitting data between devices</li><li>TCP: transmission control protocol. defines how to establish and maintain a network conversation</li><li>IP: internet protocol. a number given to every device that is connected to the internet</li><li>HTTP: HyperText Transfer Protocol. standard protocol used to exchange files on the internet. </li><li>GET: is a HTTP method. GET is used to request data from a specific source</li><li>POST: POST is a HTTP method. POST is used to send data to a server</li></ul>  | <ul><li>item1</li><li>item2</li></ul>  |

```
@app.route('/gaurish')
def gaurish():
    url = "https://jokes-by-api-ninjas.p.rapidapi.com/v1/jokes"

    headers = {
        'x-rapidapi-host': "jokes-by-api-ninjas.p.rapidapi.com",
        'x-rapidapi-key': "9fb1283360mshedc514375b603d6p156a26jsna7cd4ca5744a"
    }

    response = requests.request("GET", url, headers=headers)
    print(response.text)
    output = json.loads(response.text)
    return render_template("gaurish.html", result=output)
```

![](https://images.clipartlogo.com/files/istock/previews/1044/104439935-highway-communication-system-and-vehicles-front-view.jpg)
![](https://www.computerhope.com/jargon/p/protocol.jpg)

|  Terms  | Definitions |
| ------------- | ------------- |
| Library, Dependencies, Import  | <ul><li>Library: a set of pre-written code, collection of files</li><li>Dependencies: describes the relationship between activities & specifies the order in which the activities need to be performed</li><li>Import: To convert a file into the required format required by the application.</li></ul>  | <ul><li>item1</li><li>item2</li></ul>  |


```

from flask import render_template, Blueprint
from __init__ import app
import requests
import json

```

```
from flask import Blueprint, render_template, request, url_for, redirect, jsonify, make_response
from flask_restful import Api, Resource
import requests
from crud.model import Users
```

![](https://www.bbva.com/wp-content/uploads/2018/05/image_0-1.png)
![](https://blog-c7ff.kxcdn.com/blog/wp-content/uploads/2017/01/ML_Lie-01-compressed.jpg)
|  Terms  | Definitions |
| ------------- | ------------- |
| Web API, REST, FETCH, Async, Request, Response  | <ul><li>Web API: an interface that has a set of functions that allows programmers to access specific data of an application.</li><li>REST: aka REST API, RESTful API. an architectural style for an API that uses HTTP requests to access and use data.  </li><li>FETCH: provides a JavaScript interface for accessing and manipulating parts of the HTTP pipeline</li><li>Async API: application programming interfaces that return data for requests either immediately or at a later time</li><li>Request: receiving/requesting information from the server by the client application (e.g. mobile phone) </li><li>Response: the response of the API</li><li>In short, the user interface requests API for data and then the API passes a response to the user.</li></ul>  | <ul><li>item1</li><li>item2</li></ul>  |

```
 <form action="nutritional_info_api" id="search" method="POST" >
            <label for="search">Search!</label>
            <input name="search" id="search">
            <input type="submit" value="  Search for nutritional information  ">
            <!--<div style="height:1000px;width:1400px;overflow:auto;background-color:lightblue;color:white;scrollbar-base-color:gold;font-family:sans-serif;padding:10px;">
            {{ information }}
            </div>-->
        </form>


https://fire-alarm.tk/

```
![](https://images.idgesg.net/images/article/2018/04/futuristic_digital_tunnel_by_cetin_aydn_cetin_aydin_cc0_via_pixabay_1200x800-100756084-large.jpg?auto=webp&quality=85,70)
![](https://www.analyticsvidhya.com/wp-content/uploads/2016/11/Screen-Shot-2016-11-18-at-10.20.04-AM.png)
![](https://study.com/cimages/videopreview/videopreview-full/kg7jeue1w3.jpg)
|  Terms  | Definitions |
| ------------- | ------------- |
| Blueprints  | <ul><li>Blueprints: a high-level, general plan used in the development process of software</li></ul>  | <ul><li>item1</li><li>item2</li></ul>  |

```
app_crud = Blueprint('crud', __name__,
                     url_prefix='/crud',
                     template_folder='templates/crud/',
                     static_folder='static',
                     static_url_path='assets')
```
|  Terms  | Definitions |
| ------------- | ------------- |
| MVC  | <ul><li>MVC: stands for model view controller. is a design pattern for relating user interface with underlying data models. The model holds data, the view displays data in a web page, and the controller holds the main logic. </li></ul>  | <ul><li>item1</li><li>item2</li></ul>  |

```

https://fire-alarm.tk/crud/


# Default URL
@app_crud.route('/')
def crud():
    """obtains all Users from table and loads Admin Form"""
    return render_template("crud.html", table=users_all())


```
|  Terms  | Definitions |
| ------------- | ------------- |
| Code Sequence, Procedures/Functions, Procedural Abstraction  | <ul><li>Code Sequence: Order commands that are executed by a computer. Tasks are carried out in multiple sequential steps. This often means going from top to bottom and line by line as the code is read.</li><li>Procedures: A small section of a program that performs a specific task. This greatly simplifies code, making it easier for others to find errors in your programs. This is because it can be repeatedly used in the program. </li><li>Functions: Functions are sections of code designed for a specific task. They usually take in data, process it, and return a result.  </li><li>Procedural Abstraction: Procedures generalized by having variable parameters. Essentially, we as users give the specifications for what we want procedures to be carried out. </li></ul>  | <ul><li>item1</li><li>item2</li></ul>  |

```
 <script>
        // n is the unique image number
        function makeGray(n){
            if(document.getElementById("img"+n).src == document.getElementById("img_orig"+n).innerHTML){
                document.getElementById("img"+n).src = document.getElementById("img_gray"+n).innerHTML;
                }
            else {
                document.getElementById("img"+n).src = document.getElementById("img_orig"+n).innerHTML;
            }
        }
        /**function makeColor(){
            if(document.getElementById("img").src = document.getElementById("img_orig").innerHTML){
                ;

            }
            else {
                document.getElementById("img").src = document.getElementById("img_gray").innerHTML;
          }
       **/
        /* We only need one function. If the image displayed is the orginal then clicking the button will make it grayscale.
    Otherwise, clicking the button wil make non orginial image back into the original image.
    getElementById is basically a very efficent way to refer to the id names we list later in the hidden p tags and names of the buttons. */
    </script>
```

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

|  Terms  | Definitions |
| ------------- | ------------- |
| OOP, Class, Attribute, Method, Object  | <ul><li>OOP: Object-Oriented programming is a way that organizes the design of the software to be around data and objects rather than expressly functions and logic. Objects are data fields with unique characteristics.</li><li>Class: Written, defined structure to, ultimately, create an object for OOP. Class is, therefore, a code template for creating objects, giving initial values, and implementing behavior. Template definition of the method and variable particular to that object.</li><li>Attribute: Changeable attribute and component of the program that is interchanged for diff values. Therefore, defines a property of an object/element.</li><li>Method: The distinct logic sequence surrounding OOP.  A programmed procedure that’s part of the class and, as such, included in objects of that class</li><li>Object: Can have more than one method. But, at its core, is an abstract data type with elements of inheritance in some cases. Unlike code and data, OOS is based on integrating the two with the idea of the “object.”</li></ul>  | <ul><li>item1</li><li>item2</li></ul>  |

```
class Palindrome:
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
    def logger(self, front, back, result):
        self._analysis.append({"test": self._tests, "front": front, "back": back, "result": result})
```
|  Terms  | Definitions |
| ------------- | ------------- |
| CRUD  | <ul><li>Crud is Create, Read, Update, and Delete. These 4 terms are emblematic of the basic processes needed in a persistent storage application mechanism. Basically, it’s able to store data even when the device is powered off.</li></ul>  | <ul> ```CRUD  ```</ul>  |


```CRUD
app_crud = Blueprint('crud', __name__,
                     url_prefix='/crud',
                     template_folder='templates/crud/',
                     static_folder='static',
                     static_url_path='assets')

```
|  Terms  | Definitions |
| ------------- | ------------- |
| Sort, Search-Linear/Binary  | <ul><li>Sort: Puts the different elements of a list into a certain order (i.e. ascending or descending)</li><li>Linear Search: Scans one item at a time, does not skip any lines or such. As such, increasing the number of elements also increases the search time</li><li>Binary Search: Cuts search in half because the middle element is checked to see if it’s greater or less than the search value and so only needs to be done on either half of the list. Input data needs to be sorted in this type of search, while it does not in a linear search.</li></ul>  | <ul><li>item1</li><li>item2</li></ul>  |

```
function search_data() {
            // fetch standard requires data set to a name-value pair
            const term = document.getElementById("term");
            const body = {
                term: term.value
            };

            // fetch call with header options
            fetch('/crud/search/term/', {
                method: "POST",
                credentials: "include",
                body: JSON.stringify(body),
                cache: "no-cache",
                headers: new Headers({
                    "content-type": "application/json"
                })
            })
                // async then replies with response header
                .then(function (response) {
                    // prepare HTML search result container for new output
                    const resultContainer = document.getElementById("result");
                    // clean up from previous search
                    while (resultContainer.firstChild) {
                        resultContainer.removeChild(resultContainer.firstChild);
                    }
                    // trap error response from Web API
                    if (response.status !== 200) {
                        const errorMsg = 'Database response error: ' + response.status;
                        console.log(errorMsg);
                        const div = document.createElement("div");
                        div.innerHTML = errorMsg;
                        resultContainer.appendChild(div);
                        return;
                    }
                    // response contains valid result
                    response.json().then(function(data) {
                        // loop through JSON and build HTML output
                        for (let i = 0; i < data.length; i++) {
                            const div = document.createElement("div");
                            div.innerHTML = data[i].name + ' ' + data[i].fav_res;
                            resultContainer.appendChild(div);
                        }
                    })
                })
        }

```
![](https://blog.penjee.com/wp-content/uploads/2015/04/binary-and-linear-search-animations.gif)
![](https://cdn.educba.com/academy/wp-content/uploads/2019/09/Sorting-In-R.png.webp)