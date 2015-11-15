Voir aussi [[css]], [[less]]...

## Introduction
http://sass-lang.com/


## Utilisation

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