# Command Instance

When the `.action` method is fired, the context of the method (`this`) exposes a `commandInstance` object. 

The `commandInstance` in turn exposes additional methods for fine-grained control of the commands being executed.

## API

* [`commandInstance.log`](#commandinstancelogstring-strings)
* [`commandInstance.prompt`](#commandinstancepromptobject-callback)
* [`commandInstance.delimiter`](#commandinstancedelimiterstring)

#### commandInstance.log(string[, strings...])

Any and all logging in a `.action` method should be done through `this.log`, which operates just like `console.log`.

This ensures all `stdout` for your given Vorpal command is properly routed through any piped commands, and correctly renders it in your terminal.

*Logging all `stdout` through `this.log` is important. Omitting this will result in unexpected behavior.*

```js
vorpal
  .command('foo')
  .action(function(args, callback) {
    
    // This will properly log to your terminal.
    this.log('bar');

    // This will create problems.
    console.log('bar'); 

    callback();
  });
```

#### commandInstance.prompt(object[, callback])

Vorpal supports mid-command prompting. You can make full use of [Inquirer.js](https://www.npmjs.com/package/inquirer)'s `prompt` method, which is exposed through `this.prompt`.

```js
vorpal.command('destroy database')
  .action(function(args, cb){
    const self = this;
    return this.prompt({
      type: 'confirm',
      name: 'continue',
      default: false,
      message: 'That sounds like a really bad idea. Continue?',
    }, function(result){
      if (!result.continue) {
        self.log('Good move.');
        cb();
      } else {
        self.log('Time to dust off that resume.');
        app.destroyDatabase(cb);
      }
    });
  });
```

```bash
dbsvr~$ destroy database
? That sounds like a really bad idea. Continue? y/N: N
Good move.
dbsvr~$
```

This includes support for *all* Inqurier prompt types.

#### commandInstance.delimiter(string)

Change the prompt delimiter mid command. At the end of the command, this will reset to the delimiter assigned through `vorpal.delimiter()`.

```js
vorpal
  .command('delimiter <string>')
  .action(function(args, cb){
    this.delimiter(args.string);
    cb();
  });
```

```bash
websvr~$ delimiter unicornsvr~$
unicornsvr~$
```