Before we can start writing a project in Django, we need a suitable development environment.  We'll be using Vagrant to ensure everyone has the same development environment, which will ensure we can all follow the same steps in the guide.

### Vagrant Background

Vagrant is a tool for controlling virtual machines.  For instance, we'll be using Vagrant to control Virtualbox.  If you haven't already, install [Vagrant](http://www.vagrantup.com/downloads) and [Virtualbox](https://www.virtualbox.org/wiki/Downloads) on your machine.

### Initialize the virtual machine

1. Clone this repository:

```
git clone https://github.com/m3brown/khanaas-django.git
```

1. OPTIONAL: For the TechTalkDC Meetup, we'll have flash drives with a Vagrant image.  If you didn't set up your development environment before the Meetup, copying this file will be a lot faster than downloading 700MB from wifi.
 - After downloading the box, activate it with:

    ```
    vagrant box add --name khanaas-django /path/to/file/khanaas-django.box
    ```
 - Modify the Vagrantfile in this repo so that `config.vm.box = "khanaas-django"`
1. Run `vagrant up` to create the virtual machine
 - This will load a lightweight Ubuntu Linux virtual machine with no GUI.  We will interact with it via command line actions.
 - If you don't use khanaas-django.box from the previous step, this step will also download Django, PostgreSQL, and other requirements.

When `vagrant up` is complete, you're ready to start working on your [[first Django project|Step-2:-Creating-a-New-Project]].