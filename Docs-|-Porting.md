# Porting from 1.x

Everything is using ECMAScript modules now, so `const Vorpal = require('vorpal');` is now `import Vorpal from '@ApeironTsuka/vorpal';`.
As a result, the Vorpal constructor cannot be used to create a Vorpal instance directly, as some examples have in the past (`let vorpal = require('vorpal')();`).

The minimum supported NodeJS version is now 14.x, as that was the first version to no longer need a flag to enable ECMAScript module support.

Vorpal.use, when passed a string, now returns a Promise. Previously, it would `require()` the passed string and immediately use it. Now it uses `import()`, which required the switch of it to return a Promise in this case.

Session.getAutocomplete and Session.getKeypressResult both return a Promise now. Previously, you would pass a callback function in.

If you find any other issues coming from 1.x to 2.x, please post an [issue](http://github.com/ApeironTsuka/vorpal/issues).
