Flask is a micro web framework written in Python. It is classified as a microframework because it does not require particular tools or libraries. It has no database abstraction layer, form validation, or any other components where pre-existing third-party libraries provide common functions. However, Flask supports extensions that can add application features as if they were implemented in Flask itself. Extensions exist for object-relational mappers, form validation, upload handling, various open authentication technologies and several common framework related tools. Extensions are updated far more regularly than the core Flask program. 

Useful Links for more information:

[Flask Homepage](http://flask.pocoo.org/) | [Flask on Wikipedia](https://en.wikipedia.org/wiki/Flask_%28web_framework%29)
 | [Web Dev with Python(Flask) and JS - from Harvard Uni - Videos](https://www.youtube.com/playlist?list=PLhQjrBD2T382hIW-IsOVuXP1uMzEvmcE5) | [Flask on Tutorialspoint](https://www.tutorialspoint.com/flask/index.htm)

![](https://github.com/Genie52/TCE19/blob/master/images-git/flask-python.png)

### **Exercise 01 -  Flask Web Server Basics**

With this exercise we want to show how easily is to build your own Flask web server and run the first web page (created in python - not using any HTML file yet!)

#01 - Start Atom

![](https://github.com/Genie52/TCE19/blob/master/images-git/2019-06-05%2020_10_44-Window.png)

#02 - Drop **_Labs TCE19_** directory in Atom 

![](https://github.com/Genie52/TCE19/blob/master/images-git/01%20-%20open%20in%20atom.png)

#03 - This will open the folder as Atom project (like this):

![](https://github.com/Genie52/TCE19/blob/master/images-git/03%20-%20Projects%20in%20Atom.png)

#04 - Open [01-Flask-Basic-Finish.py](https://github.com/Genie52/TCE19/blob/master/01%20-%20Flask%20Basics/01-Flask-Basic-Finish.py) from _**01 - Flask Basics**_ directory in Atom. You will notice that all files have **FINISH** or **START** at the end. 

* FINISH ones is the code we want to have at the end of the exercise - also we can always start that code first so we can also see what will be the end result for a user. 
* START ones is the template code that we want to expand with the additional snippets of code - this is where you learn the most important aspects for the current exercise. 

![](https://github.com/Genie52/TCE19/blob/master/images-git/04%20-%20Open%20File%20-%20Finish.png)

In the example above you can see that FINISH file has a placeholder with the guide where to paste the code AND in this case the code is already there. 

```python
#------- PASTE CODE HERE!! <<< START >>> ------------------
def index():
    return '<h1>Hello Tabloids from TCE 19 Berlin!</h1>' #this is actual HTML code!
#------- PASTE CODE HERE!! <<< END >>> ------------------
```

when you open the START file you will find the space for you to write/paste the code
```python
#------- PASTE CODE HERE!! <<< START >>> ------------------


#------- PASTE CODE HERE!! <<< END >>> ------------------
```

#05 - Open [01-Flask-Basic-Start.py](https://github.com/Genie52/TCE19/blob/master/01%20-%20Flask%20Basics/01-Flask-Basic-Start.py) in Atom to see where you need to write/paste the code

![](https://github.com/Genie52/TCE19/blob/master/images-git/04%20-%20Open%20File%20-%20START.png)



#06 - Write (preferred way to make this stick with you) or copy/paste the following code in the designated area of 01-Flask-Basic-Start.py file

```python
def index():
    return '<h1>Hello Tabloids from TCE 19 Berlin!</h1>' #this is actual HTML code!
```
Example:

![](https://github.com/Genie52/TCE19/blob/master/images-git/05%20-%20copy-paste.png)

If for some reason you are not able to make your code work properly - do not worry. As said in the beginning you can always open the file with FINISH at the end for the given exercise and you will have a working file. In this case it would be [01-Flask-Basic-Finish.py](https://github.com/Genie52/TCE19/blob/master/01%20-%20Flask%20Basics/01-Flask-Basic-Finish.py)

#07 - Once you have copy/paste the code and saved it, you have now a ready file to start - 01-Flask-Basic-Start.py (it's no longer empty!). To do that you must be in the folder where the file is saved and run it with the command:

```
python 01-Flask-Basics-Start.py
```
Example:

![](https://github.com/Genie52/TCE19/blob/master/images-git/06%20-cmd.png)

and if everything goes well the result is:

![](https://github.com/Genie52/TCE19/blob/master/images-git/07%20-%20result.png)

That means we just have a living, working, amazing web server running on **http://127.0.0.1:5000/** or **http://localhost:5000/** 

![](https://github.com/Genie52/TCE19/blob/master/images-git/08%20-%20web.png)

And all of that with just 7 LINES OF CODE!!

![](https://github.com/Genie52/TCE19/blob/master/images-git/suprised%20pikachu.png)

When done you can press **CRTL + C** in CMD window with Flask running to quit the Flask server. 

![](https://github.com/Genie52/TCE19/blob/master/images-git/06%20-cmd%20-%20quit.png)











