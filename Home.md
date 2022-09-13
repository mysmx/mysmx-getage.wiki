**npm install mysmx-getage**
let mysmxgetage = require("mysmx-getage"),
    birthdateParts = '10-31-1980'.split('-'),
    birthdate = new Date(Date.UTC(birthdateParts[2], birthdateParts[0] - 1, birthdateParts[1], 0, 0, 0));
    console.log('age:'+mysmxgetage(birthdate));
