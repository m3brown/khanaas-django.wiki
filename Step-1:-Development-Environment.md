Before we can start writing a project in Django, we need a suitable development environment.  We'll be using Vagrant to ensure everyone has the same development environment, meaning we can all follow the same steps in the guide.

### Install the dependencies

Refer to the [README](https://github.com/m3brown/khanaas-django/blob/master/README.md) for instructions on setting up your environment.

**NOTE**: For the TechTalkDC Meetup, we have flash drives with Vagrant, Virtualbox, and the Vagrant image to save you time.

- The Vagrant image on the flash drive was built with the Django environment preloaded (it saves you another 70MB of bandwidth).  To use this image, do the following after step 2 of the README, but before step 3 in the README**
  - Download the `khanaas-django.box` file from a flash drive
  - After downloading the box, activate it by typing the following in your terminal:

    ```shell
    vagrant box add --name khanaas-django /path/to/file/khanaas-django.box
    ```
  - Modify the `Vagrantfile` in this repo so that `config.vm.box = "khanaas-django"`
  - Continue with step 3 of the [README](https://github.com/m3brown/khanaas-django/blob/master/README.md) instructions (`vagrant up`)

**When `vagrant up` is complete, you're ready to start [[Step 2: Creating a New Project]].**