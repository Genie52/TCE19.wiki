Flask is a micro web framework written in Python. It is classified as a microframework because it does not require particular tools or libraries. It has no database abstraction layer, form validation, or any other components where pre-existing third-party libraries provide common functions. However, Flask supports extensions that can add application features as if they were implemented in Flask itself. Extensions exist for object-relational mappers, form validation, upload handling, various open authentication technologies and several common framework related tools. Extensions are updated far more regularly than the core Flask program. 

Links:
[Flask Homepage](http://flask.pocoo.org/) | [Flask on Wikipedia](https://en.wikipedia.org/wiki/Flask_%28web_framework%29)
 | [Web Dev with Python(Flask) and JS - from Harvard Uni - Videos](https://www.youtube.com/playlist?list=PLhQjrBD2T382hIW-IsOVuXP1uMzEvmcE5)

### **Exercise 01 - Flask App Server**

#01 - Start Atom

![](https://github.com/Genie52/TCE19/blob/master/images-git/2019-06-05%2020_10_44-Window.png)

#02 - Drop **_01-Flask-Basics_** directory to Atom 

![](https://github.com/Genie52/TCE19/blob/master/images-git/01%20-%20open%20in%20atom.png)

#03 - This will open the folder as Atom project (like this):

![](https://github.com/Genie52/TCE19/blob/master/images-git/2019-06-05%2020_17_48-Window.png)
lalal
<img src="https://github.com/Genie52/TCE19/blob/master/images-git/2019-06-05%2020_17_48-Window.png" width="100" height="100">
lalal2

#04 - Open [01-Flask-Basic-Start.py](https://github.com/Genie52/TCE19/blob/master/01%20-%20Flask%20Basics/01-Flask-Basic-Start.py) in Atom

![](https://github.com/Genie52/TCE19/blob/master/images-git/2019-06-05%2020_47_03-Window.png)

#05 - Copy/Paste the following code in the designated area

```python
def index():
    return '<h1>Hello Tabloids from TCE 19 Berlin!</h1>' #this is actual HTML code!
```
Example:

![](https://github.com/Genie52/TCE19/blob/master/images-git/2019-06-05%2022_08_01-Window.png)

If you miss something or can't copy or write the code file with *-Finish.py at the end is the full code version. So in this case would be [01-Flask-Basic-Start.py](https://github.com/Genie52/TCE19/blob/master/01%20-%20Flask%20Basics/01-Flask-Basic-Finish.py)


test

```html
<form method="POST">
    {{form.hidden_tag()}}
    <table style="width:300px;border: 1px solid black;" align="middle">
        <tr>
            <td>{{form.username.label}}{{form.username()}}</td><td></td>
        </tr>
        <tr>
            <td>{{form.password.label}} {{form.password()}}</td><td></td>
        </tr>
        <tr>
            <td align="middle">{{form.submitForm()}}</td>
        </tr>
    </table>
  </form>
```











