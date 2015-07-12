In this activity, we're going to implement the API to display a given phrase on top of the Kirk image.  This will involve creating a view and url similar to the hello world page, plus a new feature: html templates.

1. Create a directory for your templates in the api app. You should have the following paths: 
   ```
   khanaas-django/api/templates
   khanass-django/api/templates/api
   ```
   ***CHANGE***
    ```shell
    vagrant ssh -c 'mkdir api/templates; mkdir api/templates/api'
    ```

1. Create an html template by creating `api/templates/api/khanaas_template.html` and add the following code:

    ```html
    <html>
      <head>
        <title>Khan As A Service (KHANAAS)</title>
        <meta charset="utf-8">
        <style> span#message { font-family:"Helvetica Neue",Helvetica,Arial,sans-serif; padding-left: .2em; font-weight: bold; color: white; font-size: 10em; display: inline-block; white-space: nowrap; } </style>
      </head>
      <body background="{{ img_url }}" style="background-size: 100%; margin-top:40px;">
        <span id="message">{{ phrase }} </span>
      </body>
    </html>
    ```

    - The template expects two input variables: `img_url` and `phrase`
           
1. Add the following code to `api/views.py` to render the template in the previous step:

    ```python
    def kirk_view(request, input_phrase):
        last_char = input_phrase[-1]
        # The context defines the variables used in the template. Our template
        # expects 'img_url' and 'phrase' variables to be provided.
        context = { 'img_url': 'http://www.khanaas.com/images/kirk.jpg',
                    'phrase': input_phrase + (last_char * 5)
                  }

        # render() creates an HTTP Response using the template (2nd argument)
        # and the variables provided by the context (3rd argument)
        return render(request, 'api/khanaas_template.html', context)
    ```

1. Add the following url path to the urlpatterns in `api/urls.py`:
     
    ```python
    url(r'^kirk/(?P<input_phrase>[\w]+)$', 'kirk_view'),
    ```

    - `kirk_view` is the name of the function to call in views.py
    - `<input_phrase>` is the name of the parameter passed to the kirk_view function
    - `[\w]+` is regex validation for input_phrase, requiring that the value be one or more alphanumeric character

**Congratulations, you've implemented KhanAAS! Try out the api endpoint with your name: [[http://localhost:8000/kirk/yourphrasehere]]**