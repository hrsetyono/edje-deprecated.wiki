Here's how to setup your existing project to use Edje:

1. First, install all the 4 necessary packages as [stated here](https://github.com/hrsetyono/edje#installation).

1. Grab the basic example by generating a template inside empty directory. Run `yo edje html`.

1. Copy **package.json** to your project. Open it and look for this code: `node-sass -w assets/sass -o assets/css`. That code means it will watch `assets/sass` directory and compile it to `assets/css`. Change it according to your directory name

1. Copy **assets/sass/_settings.scss** to your Sass directory. This holds all variables required by our framework.

1. Now take a look at the @import part in **app.scss** and **framework.scss**. `@import "edje";` will allow use of core mixins without outputting anything. `@import "edje-framework";` will output all the core framework styles, together with the mixins. Note that you need to import the setting on top of those because we need the variables.

