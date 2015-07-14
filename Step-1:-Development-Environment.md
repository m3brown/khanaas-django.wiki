Before we can start writing a project in Django, we need a suitable development environment.  We'll be using Vagrant to ensure everyone has the same development environment, meaning we can all follow the same steps in the guide.

### Install the dependencies

Refer to the [README](https://github.com/m3brown/khanaas-django/blob/master/README.md) for instructions on setting up your environment.

**OPTIONAL**: For the TechTalkDC Meetup, we'll have flash drives with a Vagrant image.  If you didn't set up your development environment before the Meetup, copying this file will be a lot faster than downloading 700MB from wifi. **Do the following after step 2, but before step 3 in the README installation steps**
 - Download the `khanaas-django.box` file from a flash drive
 - After downloading the box, activate it with:

    ```shell
    vagrant box add --name khanaas-django /path/to/file/khanaas-django.box
    ```
 - Modify the `Vagrantfile` in this repo so that `config.vm.box = "khanaas-django"`
 - Continue with step 3 of the [README](https://github.com/m3brown/khanaas-django/blob/master/README.md) instructions (`vagrant up`)

**When `vagrant up` is complete, you're ready to start [[Step 2: Creating a New Project]].**