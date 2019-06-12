Templates are files that contain static data as well as placeholders for dynamic data. A template is rendered with specific data to produce a final document. Flask uses the Jinja template library to render templates.

In your application, you will use templates to render HTML which will display in the user’s browser. In Flask, Jinja is configured to autoescape any data that is rendered in HTML templates. This means that it’s safe to render user input; any characters they’ve entered that could mess with the HTML, such as **<** and **>** will be escaped with safe values that look the same in the browser but don’t cause unwanted effects.

Jinja looks and behaves mostly like Python. Special delimiters are used to distinguish Jinja syntax from the static data in the template. Anything between **{{** and **}}** is an expression that will be output to the final document. **{%** and **%}** denotes a control flow statement like **if** and **for**. Unlike Python, blocks are denoted by start and end tags rather than indentation since static text within a block could change indentation

Example template HTML file (in our case: [01-Tableau-NamePass.html](https://github.com/Genie52/TCE19/blob/master/01%20-%20Flask%20Basics/templates/01-Tableau-NamePass.html))
````HTML
<html>
  <head>
     <title>Tableau Hands-On - TCE 19!</title>
  </head>
  <body>
    <!-- 'name_html' is a variable that we carried over from python file!-->
    <h1>Hello how are you {{ name_html }}!<h1>
    <p>p.s. We love Berlin!</p>
  </body>
</html>
````

And to add a bit more visual representation:

![](https://github.com/Genie52/TCE19/blob/master/images-git/10%20-%20templates.png)

.. and the result:

![](https://github.com/Genie52/TCE19/blob/master/images-git/11%20-%20templates%20result.png)


