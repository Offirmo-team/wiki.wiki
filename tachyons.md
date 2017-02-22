Voir aussi [[css]], [[html]], [[appli web]]...

http://tachyons.io/

## Introduction

* http://tachyons.io/docs/
* http://tachyons.io/components/
* couleurs http://tachyons.io/docs/themes/skins/

## Utilisation

### responsive
1. (default) small x < 30 em
2. (ns) not small  30em <= x
  1. (m) not small + medium 30 <= x < 60
  1. (m) not small + large 60 <= x


```

cf = display table + zoom 1 + clears
   = for collapsible 2 columns

d = display http://tachyons.io/docs/layout/display/
dn db dib dt dit dtc dtr dtcol
none block inline-block table inline-table table-cell table-row table-column

f = float
fl fr

f = font
-- font-weight http://tachyons.io/docs/typography/font-weight/
.normal .b (bold) .fw1 ... .fw9
-- font-style http://tachyons.io/docs/typography/font-style/
.i (italic) .fs-normal
-- font-family http://tachyons.io/docs/typography/font-family/
.sans-serif .serif .system-sans-serif .system-serif .code
-- font scale http://tachyons.io/docs/typography/scale/
f1...6  ~= tailles pour h1...6
-- letter spacing http://tachyons.io/docs/typography/tracking/
tracked tracked-tight tracked-mega

fl ??

m* = margin
p* = padding
http://tachyons.io/docs/layout/spacing/
padding all pa1...7
padding v, h pv1...7 ph1...7
padding left, right, top, bottom
idem for margin

pa = ??

t = text
-- text-align http://tachyons.io/docs/typography/text-align/
tl tc tr
-- text-decoration http://tachyons.io/docs/typography/text-decoration/
strike underline no-underline
-- text-transform http://tachyons.io/docs/typography/text-transform/
Uppercase / lowercase / capitalize multiple words / none / Uppercase with tracking (= letter spacing)
ttu ttl ttc ttn ttu.tracked

v = vertical-align
http://tachyons.io/docs/typography/vertical-align/
v-base v-mid v-top v-btm

w = width + mw = max-width
http://tachyons.io/docs/layout/widths/
w1...5 = steps
w-10...100 = percentage
w-auto

colors
near-black bg-near-black
-black: #000;
-near-black: #111;
-dark-gray:#333;
-mid-gray:#555;
-gray: #777;
-silver: #999;
-light-silver: #aaa;
-moon-gray: #ccc;
-light-gray: #eee;
-near-white: #f4f4f4;
-white: #fff;
--dark-red: #f00008;
-red: #ff3223;
-orange: #f3a801;
-gold: #f2c800;
-yellow: #ffde37;
-purple: #7d5da9;
-light-purple: #8d4f92;
-hot-pink: #d62288;
-dark-pink: #c64774;
-pink: #f49cc8;
-dark-green: #006C71;
-green: #41D69F;
-navy: #001b44;
-dark-blue: #00449e;
-blue: #357edd;
-light-blue: #96ccff;
-lightest-blue: #cdecff;
-washed-blue: #f6fffe;
-washed-green: #e8fdf5;
-washed-yellow: #fff8d5;
-light-pink: #efa4b8;
-light-yellow: #f3dd70;
-light-red: #ffd3c0;
```