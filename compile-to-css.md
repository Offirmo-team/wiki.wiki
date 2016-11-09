See also [[css]], [[sass]], [[less]], [[postcss]]...

## [[postcss]]
* https://github.com/ben-eb/postcss-resemble-image
...

###plugins
* http://cssnext.io/
* https://github.com/pixelass/beneath-the-sun control of z-index


## [[sass]]
http://sass-lang.com/

### Partials
You might name it something like _partial.scss. The underscore lets Sass know that the file is only a partial file and that it should not be generated into a CSS file. Sass partials are used with the @import directive.

```sass
_reset.scss
ul { ... }
```

```sass
base.scss
@import 'reset';
```

### Mixins
```sass
@mixin border-radius($radius) {
 -webkit-border-radius: $radius;
    -moz-border-radius: $radius;
     -ms-border-radius: $radius;
         border-radius: $radius;
}
```

```sass
.box { @include border-radius(10px); }
```

### Inheritance (Extend)
```sass
.message {
 border: 1px solid #ccc;
 padding: 10px;
 color: #333;
}

.success {
 @extend .message;
 border-color: green;
}
```

### Operators
```sass
article[role="main"] {
 float: left;
 width: 600px / 960px * 100%;
}
```

### Divers
```sass
label {
  &.ng-valid {
    color: $cms-alert-color-lighter;
  }
  &.ng-invalid {
    color: $cms-alert-color-darker;
  }
}
```

=>
```css
label.ng-valid {
  color: $cms-alert-color-lighter;
}
label.ng-invalid {
  color: $cms-alert-color-darker;
}
```


## [[less]]
Voir aussi [[sass]], [[css]]...

utilisable dans le browser. Voir aussi [[require.js]]
