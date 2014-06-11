There's really no need to setup a local environment if you don't want to. You can just commit your changes to the [data](The-Data-File) and [chart configuration](Chart-Configuration) files and the site should work fine.

---

## Installing Locally
To get running you'll need to install [Jekyll](http://jekyllrb.com/), [Bower](http://bower.io/), and [Compass](http://compass-style.org/). This assumes you are running OS X and already have XCode and the [command line tools](http://stackoverflow.com/questions/9329243/xcode-4-4-and-later-install-command-line-tools) installed.

### Setting up Jekyll

First, make sure you have the Jekyll gem.

    gem install jekyll

Then install the Compass gem.

    gem install compass

Then install Bower. It depends on [Node](http://nodejs.org/) and [npm](http://npmjs.org/). It's installed globally using npm:

    npm install -g bower

*Also make sure that [git](http://git-scm.com/) is installed as some bower packages require it to be fetched and installed.*

### Now that things are installed

Move to the directory where you checked out the repository and run this command

    jekyll serve -w --baseurl ''

Now open your browser to [http://localhost:4000](http://localhost:4000)
