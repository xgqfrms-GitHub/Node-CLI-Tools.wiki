# colors.js

https://github.com/Marak/colors.js



```js
    
const request = require('request');

const colors = require('colors');

console.log('hello colors'.rainbow); 

console.log(`\n`);
console.log(`process.argv = `.white, process.argv);

console.log(`process.argv[0] = \n`.red, process.argv[0]);
console.log(`process.argv[1] = \n`.green, process.argv[1]);
console.log(`process.argv[2] = \n`.blue, process.argv[2]);

let query_key = process.argv[2];

let json_url = `
http://fanyi.youdao.com/openapi.do?keyfrom=node-translator&key=2058911035&type=data&doctype=json&version=1.1&q=${query_key}
`;

request(json_url, (error, response, body) => {
    if(!error && response.statusCode === 200) {
        console.log(`body =`.rainbow, body.white);
    }
});
```

# colors and styles!

## text colors

black
red
green
yellow
blue
magenta
cyan
white
gray
grey

## background colors

bgBlack
bgRed
bgGreen
bgYellow
bgBlue
bgMagenta
bgCyan
bgWhite

## styles

reset
bold
dim
italic
underline
inverse
hidden
strikethrough

## extras

rainbow
zebra
america
trap
random
