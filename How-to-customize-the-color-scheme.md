Taking earthstar-status as an example, here's how to get the built-in styles:

https://github.com/earthstar-project/earthstar-status/blob/3baab42ab6bc53122e2a7e2199a179ecb31bb23f/src/App.tsx#L22-L23

layout.css is the structure, junior.css is the yellow and green scheme.

To add custom colors...

Go to the [color scheme maker](https://codesandbox.io/s/color-contrast-calculator-2-k0som?file=/src/App.tsx) and change the first 3 colors by clicking on them until you have a scheme you like.

go to the bottom of the color scheme maker page and copy the "palette" JSON section

make another CSS file just for your project and include it after layout and junior.  Put those colors into that CSS file as CSS variables like this: https://github.com/earthstar-project/react-earthstar/blob/master/styles/junior.css#L1-L11

it'll just be a little CSS file with only the :root {} section with your own colors
since it comes last it will override the colors from junior
you'll have to do a little work to change the format from JSON to CSS