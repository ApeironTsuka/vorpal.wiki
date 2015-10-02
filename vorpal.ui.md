# Vorpal UI

Provides tools for direct and easy manipulation of your screen, including editing the prompt, user input and re-drawing the screen.

## API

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
