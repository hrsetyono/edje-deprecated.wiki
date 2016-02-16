
## EM Converter

    .post p {
      font-size: em(14px);  
    }

    // Result
    .post p {
      font-size: 0.875em;
    }

The default em size is 16px. It is defined in variable `$font-size`.

If the base size is not default, pass it as second parameter:

    <h1 class="title">
      Hello <em>World</em>
    </h1>

    .title {
      font-size: em(40px);

      em {
        font-size: em(45px, 40px);
      }
    }

## Media Query mixin

    below($size)
    above($size)
    between($smaller-size, $larger-size)

The parameter `$size` can accept pixel or keyword. Available keywords are `large`, `medium`, `small`, and `mini`. They correspond to variables defined in setting.

    p {
      color: black;

      @include below(medium) {
        color: blue;
      }

      @include below(960px) {
        color: red;
      }

      @include below(small) {
        color: yellow;
      }
    }

**Note**

- *Below* means less than or equal to (`<=`).

- *Above* means more than (`>`).

- *Between* is inclusive to both (`>= smaller-size` and `<= larger-size`).
