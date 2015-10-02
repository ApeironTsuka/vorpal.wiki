# Vorpal UI

Provides tools for direct and easy manipulation of your screen, including editing the prompt, user input and re-drawing the screen.

## API

- [`ui.delimiter`](#uidelimitertext)
- [`ui.input`](#uiinputtext)
- [`ui.imprint`](#uiimprint)
- [`ui.submit`](#uisubmittext)
- [`ui.cancel`](#uicancel)
- [`ui.imprint`](#uiimprint)
- [`ui.redraw`](#uiredrawtext-text)
- [`ui.redraw.clear`](#uiredrawclear)
- [`ui.redraw.done`](#uiredrawdone)

#### ui.delimiter([text])

Gets or sets the the user's delimiter (message) on the current `vorpal` prompt. If no parameter is passed, the current delimiter will be gotten. Otherwise, the delimiter will be overridden. 

```js
vorpal.ui.delimiter('NaN: ');
setInterval(function() {
  vorpal.ui.delimiter(vorpal.ui.delimiter() + 'NaN: ');
}, 1000);
```
*After running for 4 seconds:*

```bash
NaN: NaN: NaN: NaN: NaN: 
```
*This delimiter is temporary and will reset to `vorpal`'s last set delimiter on the next prompt, as set by `vorpal.delimiter`.

#### ui.input([text])

Gets or sets the the user's input text on the current `vorpal` prompt. If no parameter is passed, the current input will be gotten. Otherwise, the input will be overridden. 

```js
setInterval(function() {
  vorpal.ui.input(vorpal.ui.input() + 'NaN');
  vorpal.log(vorpal.ui.input());
}, 1000);
```
```bash
NaN
NaNNaN
NaNNaNNaN
NaNNaNNaNNaN
app$ NaNNaNNaNNaN
```
#### ui.imprint()

Logs current prompt `delimiter` and `input` values, and returns to the same prompt. This is good for uses such as tabbed auto-completion.

```js
setTimeout(function() {
  vorpal.ui.imprint();
  vorpal.log('cheese  pepperoni  olives  anchovies');
}, 2000);
```
```bash
app~$ i want
cheese  pepperoni  olives  anchovies
app~$ i want
```
#### ui.submit(text)

##### *Unstable*

Submits the active `vorpal` prompt as if the user entered a command and pressed enter. The `text` is the value passed as the result of the command.

```js
setTimeout(function() {
  vorpal.ui.submit('help');
}, 2000);
```
```bash
app~$ help
...
...
app~$
```

#### ui.cancel()

##### *Unstable*

Cancels the active `vorpal` prompt. This will break the regular `vorpal` prompt loop, and will, if nothing else is executed afterward, therefore exit the application.  This can also be used to cancel custom `Inquirer` prompts called within a command's execution. When cancelled, the command's callback is not called.

```js
setTimeout(function() {
  vorpal.ui.cancel();
}, 2000);
```
```bash
app~$ 
$ (app exits)
```

#### ui.redraw(text[, text...])

Re-draws the screen. This method exposes the [`logUpdate`](https://github.com/sindresorhus/log-update) library by Sindre Sorhus.

```js
setInterval(function () {
  vorpal.ui.redraw('\n\n' + Math.random() + '\n\n');
}, 1000);
```
*Note: If `vorpal` is currently mid a prompt, it the prompt will not be drawn after `ui.redraw` is called. To re-show the prompt, use `ui.redraw.done()` afterwards.*

#### ui.redraw.clear()

Clears the logged output after `ui.redraw()`. This method exposes the [`logUpdate.clear()`](https://github.com/sindresorhus/log-update#logupdateclear) method of `logUpdate`, written by Sindre Sorhus.

```js
let ctr = 0;
function draw() {
  vorpal.ui.redraw('\n\n' + Math.random() + '\n\n');
  if (ctr < 10) {
    ctr++;
    setTimeout(function (){
      draw();
    }, 200)
  } else {
    vorpal.ui.redraw.clear();
  }
}
draw();
```

#### ui.redraw.done()

Persists the logged output after `ui.redraw()`. This method exposes the [`logUpdate.done()`](https://github.com/sindresorhus/log-update#logupdatedone) method of `logUpdate`, written by Sindre Sorhus. If the user was mid a `vorpal` prompt when `ui.redraw` was called, `ui.redraw.done()` will show the input again.

```js
let ctr = 0;
function draw() {
  vorpal.ui.redraw('\n\n' + Math.random() + '\n\n');
  if (ctr < 10) {
    ctr++;
    setTimeout(function (){
      draw();
    }, 200)
  } else {
    vorpal.ui.redraw.done();
  }
}
draw();
```
