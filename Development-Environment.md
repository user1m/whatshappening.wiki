The development environment for What's Happening uses Vagrant for simplicity of setup.

To get started, make sure you have the following installed a ready to go:

1. [Virtualbox][virtualbox]
2. [Vagrant][vagrant]

After you do that, clone the What's Happening repo to your desired location and then run:

```
vagrant up
```

This will set up the environment for you (and could potentially take a while).

After set up is complete, run `vagrant ssh` to get access to the environment's shell. Then:

```
cd /vagrant
rails server -b 0.0.0.0
```

You need the extra `-b 0.0.0.0` after `rails server` because Rails 4.2 now binds to 127.0.0.1 by default and not 0.0.0.0. This allows you to open up your browser and load `http://localhost:3000` and see the app.

[virtualbox]:https://www.virtualbox.org/wiki/Downloads
[vagrant]:https://www.vagrantup.com/downloads.html