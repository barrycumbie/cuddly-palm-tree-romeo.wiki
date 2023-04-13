Here is me, bc, 13 April 2023, spinning up this ROMEO stuff and taking notes. 

## Prerequisites: Initialized repo.

I previously initialed this REPO via GitHub.com (ghyt), named it like this `their-random-name-` + `something-semantic-so-I-can-search-and-find-it-later-in-my-life-aka-locatability`. That's what got us to `cuddly-palm-tree-romeo`. Bet. (do ppl still say that? I do.) Bet fam.

I also added in 🦞that there licenses 🦞 and a `.gitignore` selecting the `Node` template. 

(🦞...🦞= cajun quotes...say in cajun accent) 

## Clone it to my friendly `local dev box` (=wherever you are coding from...could be 🦞 da cloud 🦞 )

vsCode ... CLI ... `cd` to working directory (fun fact! mine is `Desktop/repos/`) ... `git clone [big green code button stuff]` ...

`cd` to newly created dir ... `cd cuddly-palm-tree-romeo` ... then let's get rolling!

## ⚠️about our git process here  

since this is our initial dump of code, I'm working in the `main` branch. 

Gosh, this really should be iss1 on all my repos: iss1 = spin up node

after this, for the rest of my life Ima be in issue branches: `iss1` `iss2` ...`issN` 

## initialize your Node.js project

we got Node.js? `node -v` (if not, go to Nodejs.org & install it, yo! ... restart your vsCode then try again)

`npm init y` to initialize our node project. that creates our `package.json` for us. 

install the usual suspects (Casablanca reference)

`npm i express` `npm i nodemon` `npm i body-parser` `npm i mongo` (or is it `mongodb`? I did both, prob. should learn that) `npm i ejs`


## get express going.

I tend to grab the default from `npm.js` => https://www.npmjs.com/package/express

`touch app.js` => 

```js
const express = require('express')
const app = express()

app.get('/', function (req, res) {
  res.send('Hello World')
})

app.listen(3000)
```

## Now I test!

`node app.js` then ==> http://localhost:3000

we see the "Hello World"? 

bet

back to bash, I kill my process `ctrl`+`c`

## now I git 🖖🏼 and then 💥 

moving on to issue 1️⃣ 






