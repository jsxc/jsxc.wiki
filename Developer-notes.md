## Setup

### Get code
Please execute the following commands to get a copy of the code:

**Core**
```
git clone https://github.com/jsxc/jsxc/
cd jsxc/
git submodule update --init
```

**Apps** (owncloud, ilias, sogo, ...)
```
git clone https://github.com/jsxc/jsxc.APPNAME/
cd jsxc.APPNAME/
git submodule update --init --recursive
```

### Install npm and grunt
We use [npm](https://www.npmjs.com/) and [grunt](http://gruntjs.com/) to concatenate, convert and validate our source files.

To get the latest npm version on Ubuntu you have to run:
```
apt-get install python-software-properties
apt-add-repository ppa:chris-lea/node.js
apt-get update
apt-get install nodejs
```

Now install grunt:
```
npm install -g grunt-cli bower
```

To install all dependencies you have to go to <code>jsxc/</code> or <code>jsxc.APPNAME/</code> and <code>jsxc.APPNAME/js/jsxc/</code> and run:
```
npm install
```

In <code>jsxc/</code> resp. <code>jsxc.APPNAME/js/jsxc/</code> you have also to run:
```
bower install
```

<a name="pre-commit"></a>
To prevent syntax errors and bad code style, install our git pre-commit hook:
```
// Core:
cd jsxc/
cp pre-commit .git/hooks/

//Apps
cd jsxc.APPNAME/
cp js/jsxc/pre-commit .git/modules/js/jsxc/hooks/
```

Now you are ready for development.



## Proceeding
- call <code>grunt</code> in <code>jsxc/</code> (and <code>jsxc.APPNAME/</code>)
- make your modifications in <code>src/</code> and <code>scss/</code>
- check your results on <code>example/dev.html</code> (maybe you want to enable [debugging](#debugging))
- <code>git add ...</code>
- <code>git commit</code> (should run our [pre-commit hook](#pre-commit))
- <code>git push</code>


## Notes

### Grunt commands
All commands with a star are also available in every app.
- <code>grunt</code>* builds a developer build into <code>dev/</code> and watches for changes
- <code>grunt build</code>* builds a developer build into <code>dev/</code>
- <code>grunt build:prerelease</code>* builds a pre-release into <code>build/</code> (no changelog entry required and does not update documentation)
- <code>grunt build:release</code>* builds a release into <code>build/</code>
- <code>grunt pre-commit</code> Validates code (should be run as pre-commit hook)

### Core Structure
- <code>build/</code> Pre- and stable builds go here. **Never change something by hand**
- <code>dev/</code> Developer builds go here.
- <code>doc/</code> Documentation
- <code>example/</code> Example use
- <code>img/</code> Images
- <code>lib/</code> Libraries
- <code>locales/</code> [Translations](#locales)
- <code>scss/</code> [Sass](http://sass-lang.com/) files
- <code>sound/</code> Sound files
- <code>src/</code> Our source code

### Debugging
Open your javascript console (e.g. ctrl+shift+I) and enter <code>jsxc.storage.setItem('debug', true)</code> to obtain debug messages.

### Libaries
[Libaries](https://github.com/jsxc/jsxc/wiki/Libraries)

### Events
[Events](https://github.com/jsxc/jsxc/wiki/events)

### Variables
[Variables](https://github.com/jsxc/jsxc/wiki/Variables)


### Locales
We use [webtranslateit.com](https://webtranslateit.com/en/projects/10365-JSXC) to organize our translations and [wti](https://webtranslateit.com/en/docs/web_translate_it_client/) to synchronise those.