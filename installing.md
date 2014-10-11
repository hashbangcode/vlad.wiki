Installing
==========

Prerequesites
-------------

* Vagrant 1.4+ (currently only tested with the VirtualBox provider)
* If you are using VirtualBox then you will need VirtualBox 4.3+
* Ansible (with the Vagrant Ansible Plugin)

**Ansible**

Ansible doesn't currently run on Windows so Vlad will only work on Linux or OSX system.

To install Ansible use the following commands:

(Optional) First check prerequisite python packages are installed:

    sudo pip install paramiko PyYAML jinja2 httplib2 markupsafe

Then:

    sudo easy_install pip
    sudo pip install ansible

You may have to install some prerequisite python packages first. Ansible should install these packages automatically so you only need to run this line if the Ansible install fails.

    sudo pip install paramiko PyYAML jinja2 httplib2 markupsafe

**Vagrant**

Vagrant 1.4+ comes with the Ansible provisioning tool included so there is no need to install extra plugins. If you have installed the Ansible plugin separately then you may find that Vlad doesn't build.

The Vagrant Triggers plugin is used to run certain actions during the up, halt and destroy actions in Vagrant. This plugin is a requirement of Vlad and must be installed. You can install it with the following command.

    vagrant plugin install vagrant-triggers

You can also install the Vagrant Cachier plugin in order to cache apt-get and gem requests, which speeds reprovisioning up. This isn't a requirement but can vastly reduce the amount of time it takes to destroy and recreate a machine. You can install this plugin with the following command.

    vagrant plugin install vagrant-cachier

If you already have the needed elements then you can get started.

Installing
----------

When you first download Vlad you will be unable to do anything with it as the system requires the use of a vlad/settings.yml file. Rename the example.settings.yml file to settings.yml and tweak the settings.yml file to suit your needs. This renaming process is intended to allow you to update your version of Vlad without overwriting your current project files or settings.

Out of the box you will get the following options:

    webserver_hostname: 'drupal.local'
    webserver_hostname_alias: 'www.{{ webserver_hostname }}'

    # Vagrantfile configuration

    boxipaddress: "192.168.100.100"
    boxname: "vlad"

This will create a box called "vlad_vlad" in your VirtualBox interface. If you changed the boxname to "project" then the box name will be "project_vlad". This allows you to see at a glance what projects you have in VirtualBox that are derived from Vlad.

Notes:
-----

If you find an error about installing nokogiri whilst installing vagrant-cachier then you can get around this by installing nokogiri separately. First, you'll need to install some dependencies:

    sudo apt-get install ruby-dev ruby-libxml libxml2-dev libxslt1-dev
    
Next, to install nokogiri you need to use the system libraries, like this:

    sudo gem install nokogiri --use-system-libraries

However, you only need to run the above steps to install nokogiri if you can't install vagrant-cachier normally.