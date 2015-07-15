Wouldn't it be cool if there was a page for users to submit new character images for our KhanAAS app?  Creating a page with a form for submitting data is fairly simple in Django.

### Add a Create New Character page

1. First, add the URL path for our create page to `api/urls.py`:

    ```python
    url(r'^create$', 'create_character_view'),
    ```

1. Next, create a new file, `api/forms.py`, with the following content:

    ```python
    from django.forms import ModelForm
    from api.models import Character

    class CharacterForm(ModelForm):

        class Meta:
            model = Character
            fields = ['name', 'img_url']
    ```

1. Next, let's create a view in `api/views.py` to utilize this form:

    ```python
    # Put the imports at the top of views.py
    from django.http import HttpResponseRedirect
    from api.forms import CharacterForm

    def create_character_view(request):
        if request.method == 'POST':
            # Parse the POST data into a CharacterForm object
            form = CharacterForm(request.POST)

            # If the form is valid, save it.  If not valid, skip to
            # the render() at the bottom to render the form page again.
            # For example, since 'name' must be unique, submitting a
            # name that already exists results in is_valid() == False
            if form.is_valid():
                form.save()

                # After saving the submission, redirect to a page
                # with the new character image, with the phrase 'thanks'
                character_name = form.cleaned_data['name']
                return HttpResponseRedirect(character_name + '/thanks')
        else:
            # Not a POST, so it's a GET. Create a new form to render
            form = CharacterForm()

        # Render the 'create.html' template page with the CharacterForm instance
        return render(request, 'api/create.html', {'form': form})
    ```

1. Lastly, copy the HTML below for the template file `api/templates/api/create.html`:

    ```HTML+Django
    <html>
        <body>
            <h2>Create New Character</h2>
            <form action="/create" method="post">
                {% csrf_token %}
                <table>
                    {{ form.as_table }}
                </table>
                <input type="submit" value="Submit" />
            </form>
        </body>
    </html>
    ```
    - Note: Integrating a nice CSS style (e.g. Bootstrap) is not hard, but we kept things minimal for this demo.

You now have a page for creating new Character.  Go find a URL of your favorite image and submit it at [[http://localhost:8000/create]].

### Create a test to validate the Create Character functionality

Up to this point, we haven't written any tests for this project.  Let's write a test to verify the create page works as we expect.

1. Add the following content to `api/tests.py`:

    ```python
    from api.models import Character

    class ViewTest(TestCase):

        def test_create_character_view(self):
            self.assertEqual(Character.objects.count(), 0)

            # Run the view function via POST
            resp = self.client.post('/create', {'name': 'testname', 'img_url': 'www.test.com/test.jpg'})

            # Verify the page redirected to the new character's page
            self.assertEqual(resp['location'], 'http://testserver/testname/thanks')

            # Verify the character was created as expected
            self.assertEqual(Character.objects.count(), 1)
            test_character = Character.objects.first()
            self.assertEqual(test_character.name, 'testname')
            self.assertEqual(test_character.img_url, 'www.test.com/test.jpg')
            self.assertEqual(test_character.hit_count, 0)
    ```

1. Run the test and verify it passes

    ```shell
    # vagrant ssh
    ./manage.py test
    ```

**We have several templates, but they aren't using Django's awesome template inheritance.  Let's refactor our templates to reduce redundant code: [[Step 5a: Template Inheritance]]**