![Edje Sass](http://cdn.setyono.net/edge/sass-edge.jpg)

First, read [Getting Started](../Getting-Started) to learn about Generating template and Compiling Sass. Done? Continue ahead!

Inside `assets/sass/` you will find three files: app, framework, and setting.

- **app.scss** is where you write the styles specific for that project.

- **framework.scss** is where you place styles that you feel can be reusable in other project.

- **_setting.scss** is where you declare variables, mixins, and functions. All the commented variables are framework setting. Simply un-comment and change the value to override it.

For example, we want our grid to be divided into 8. Find this line in the setting:

    // $grid-columns : 12;

Become:

    $grid-columns : 8;

Now, your maximum grid is at `large-8`.