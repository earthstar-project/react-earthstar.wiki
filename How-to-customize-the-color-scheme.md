## How to get the built-in colorful style in React Earthstar

Taking earthstar-status as an example app, here's how to get the built-in styles:

https://github.com/earthstar-project/earthstar-status/blob/3baab42ab6bc53122e2a7e2199a179ecb31bb23f/src/App.tsx#L22-L23

layout.css is the structure, junior.css is the yellow and green scheme.

## To change the color scheme

Go to the [color scheme maker](https://codesandbox.io/s/color-contrast-calculator-2-k0som?file=/src/App.tsx) and change the first 3 colors by clicking on them until you have a scheme you like.

Go to the bottom of the color scheme maker page and copy the "palette" JSON section.

Make another CSS file just for your project and include it after layout and junior.  Put those colors into that CSS file and reformat them into CSS variables like this: https://github.com/earthstar-project/react-earthstar/blob/master/styles/junior.css#L1-L11

You're copying this...
```
palette:
{
    "gr6": "#f4eed4",
    "gr5": "#c8bfae",
    "gr4": "#a0948b",
    "gr3": "#7e706e",
    "gr2": "#615155",
    "gr1": "#44313b",
    "gr0": "#220d1e",
    "ac4": "#68a699",
    "ac3": "#29857e",
    "ac2": "#276060"
}
```

...and changing it into this (pretend the colors actually matched between these two examples :) )
```css
/* my custom colors
:root {
  --gr6: #faf4da;
  --gr5: #c8bfae;
  --gr4: #a0948b;
  --gr3: #7e706e;
  --gr2: #615155;
  --gr1: #44313b;
  --gr0: #220d1e;
  --ac4: #68a699;
  --ac3: #29857e;
  --ac2: #276060;
}
```

It'll just be a little CSS file with only the `:root {}` section with your own colors.

Since it comes last it will override the colors from junior.css