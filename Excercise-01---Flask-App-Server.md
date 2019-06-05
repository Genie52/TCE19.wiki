### **Exercise 01 - Flask App Server**

#01 - Start Atom

![](https://github.com/Genie52/TCE19/blob/master/images-git/2019-06-05%2020_10_44-Window.png)

#02 - Drop **_01-Flask-Basics_** directory to Atom 

![](https://github.com/Genie52/TCE19/blob/master/images-git/2019-06-05%2020_16_14-Window.png)

#03 - This will open the folder as Atom project (like this):

![](https://github.com/Genie52/TCE19/blob/master/images-git/2019-06-05%2020_17_48-Window.png)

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











