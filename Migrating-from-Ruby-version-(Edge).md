We were first released for Ruby compiler under the name [Edge](https://github.com/hrsetyono/edge). Upon seeing how fast and efficient Node compiler is, we moved our project.

If you have old Edge project that you want to compile with Node, here's how you do it:

1. Follow this [installation process](https://github.com/hrsetyono/edje/wiki#installation). But only install `node-sass`, no need for the other.

1. Get these code and put it in your Project's Sass directory: (1) [Compass](https://gist.github.com/hrsetyono/54a0b29d370a101fbef1bde7a1b592c0) and (2) Either [Edge v1](https://gist.github.com/hrsetyono/3930c81101f27c12ff1f7deffde115d1) or [Edge v2](https://gist.github.com/hrsetyono/9e975554548f494041f578abc579eeab).  
**NOTE**: For Compass, change the **image-url** and **font-url** mixin to fit your directory name.

1. Create **package.json** in your Project's root directory containing this:
    
    ```json
    {
      "name": "my-app",
      "private": true,
      "dependencies": {},
      "devDependencies": {},
      "scripts": {
        "sass": "FOR /f \"delims=\" %v IN ('node -p \"require('edje').includePaths()[0]\"') DO node-sass -w assets/sass -o assets/css --output-style compact --include-path \"%v\" ",
        "sass-mac": "node-sass -w assets/sass -o assets/css --include-paths $(node -p \"require('edje').includePaths()\")"
      }
    }

    ```

1. Open your main Sass file (usually named **app.scss**) and adapt the import lines into:

    ```
    @import "setting";
    $user-mode: true;
    @import "edge-v2";
    ...
    ``` 

1. Open your addon Sass file (usually named **framework.scss**) and adapt the import lines into:

    ```
    @import "setting";
    @import "edge-v2";
    ```

1. Open your setting Sass file (usually named **_setting.scss**) and make sure there's Compass import:

    ```
    @import "compass";
    ```

1. That's it, now open command prompt in your project directory and type `npm run sass` (in Windows) or `npm run sass-mac` (in Mac). It will compile your Sass upon changes.