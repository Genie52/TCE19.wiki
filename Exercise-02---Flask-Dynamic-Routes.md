In this exercise we are focusing on routing and variable rules.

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


