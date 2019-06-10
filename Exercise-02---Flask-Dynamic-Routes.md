In this exercise we are focusing on routing and variable rules.

To see Routing and Variables in action first review and start [02-Flask-DynamicRoutes-Finish.py](https://github.com/Genie52/TCE19/blob/master/01%20-%20Flask%20Basics/02-Flask-DynamicRoutes-Finish.py) from 01 - Flask Basics directory. As you saw in previous exercise this will start Flask Web Server with some nice surprises!

````
python 02-Flask-DynamicRoutes-Finish.py
````
Then check what we can see hosted in our Flask web server with the following URLs:

* http://localhost:5000/
* http://localhost:5000/tableauinfo
* http://localhost:5000/participant/Sophie -> change the name after to anything you like!

![](https://github.com/Genie52/TCE19/blob/master/images-git/01%20-%20urls.gif)

When you are finished do not forget to **CTRL + C** on your currently running Flask Web Server. 

**Routing**

Modern web applications use meaningful URLs to help users. Users are more likely to like a page and come back if the page uses a meaningful URL they can remember and use to directly visit a page.

Use the route() decorator to bind a function to a URL.

Example:
````python
#this is the URL path we gonna use to access this page! 
# eg. http://localhost:5000/tableauinfo

@app.route('/tableauinfo') 
def tableauinfo():
    return '<h1>Tableau is the Best!</h1>'
````
**Variable Rules**

You can add variable sections to a URL by marking sections with _<variable_name>_. Your function then receives the _<variable_name>_ as a keyword argument.

Example:
````python
# this is a dynamic URL that expects a parameter
# eg. http://localhost:5000/participant/Sophie
@app.route('/participant/<name>')
def participant(name):
    return '<h1>Hello {}, welcome to TCE 19!<h1>'.format(name)
````

Now its the time to edit our START file. Open [02-Flask-DynamicRoutes-Start.py](https://github.com/Genie52/TCE19/blob/master/01%20-%20Flask%20Basics/02-Flask-DynamicRoutes-Start.py) in Atom and look at the code - you can see we are missing par that will give us routing with variable _<name>_ (variable rules).

Copy/paste or write the following code to the appropriate placeholder:
````python
@app.route('/participant/<name>')
def participant(name):
    return '<h1>Hello {}, welcome to TCE 19!<h1>'.format(name)
````
Example (after this I believe you got the idea how its going to work in all the exercises):

![](https://github.com/Genie52/TCE19/blob/master/images-git/09%20-%20copy-paste.png)

Save the file and run it!
Then check what we can see hosted in our Flask web server with the following URLs:

* http://localhost:5000/
* http://localhost:5000/tableauinfo
* http://localhost:5000/participant/Nadal -> change the name after to anything you like!




