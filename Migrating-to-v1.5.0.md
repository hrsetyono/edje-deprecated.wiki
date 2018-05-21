As of v1.5.0, we support latest node-sass (4.9.0) and most-stable NodeJS (8.11.2).

There some breaking changes in how `@import` is done. You need to include the Edje version in the Import path. Here's what to edit in your Sass file:

1. The top of your **app.scss** should look like this:

    ```
    @import "setting";
    @import "edje-v10";
    ```

1. The top of your **framework.scss** should look like this:

    ```
    @import "setting";
    $output-framework: true;
    @import "edje-v10";
    ```

If you want to use version 0, simply change the path to `@import "edje-v0";`.