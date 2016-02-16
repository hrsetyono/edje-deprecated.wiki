![Edje Sass](http://cdn.setyono.net/edge/sass-edge.jpg)

First, read [Getting Started](../Getting-Started) to learn about Generating template and Compiling Sass. Done? Continue ahead!

Inside `assets/sass/` you will find three files: app, framework, and setting.

- **app.scss** is where you write the styles specific for that project.

- **framework.scss** is where you place styles that you feel can be reusable in other project.

- **_setting.scss** is where you declare variables, mixins, and functions. The commented variables are the default framework setting, you can un-comment it to override the value.

For example, we want our grid to be divided into 8. Find this line in the setting:

    // $grid-columns : 12;

Become:

    $grid-columns : 8;