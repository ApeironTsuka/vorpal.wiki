### Understanding Logging

Logging can be hard to understand in Vorpal. This is due to the fact that Vorpal does some complicated things in order to pipe logging between commands. This page attempts to explain it clearly.

#### Logging within a command

When logging within the context of a Vorpal command's `action`, it is important to always use `this.log`. The keyword `this` refers to a Vorpal [CommandInstance](https://github.com/dthree/vorpal/wiki/API-|-CommandInstance), which carries a special `log` method.

```js
vorpal
  .command('echo [command]')
  .action(function(args, callback) {
    // This will properly log to your terminal.
    this.log(args.command);
    // This will create problems.
    console.log(args.command); 
    callback();
  });
```

Using this method is important. Vorpal commands can [pipe](https://en.wikipedia.org/wiki/Pipeline_%28Unix%29) logging (called `stdout`) between processes. 

Take the following example:

```bash
vorpal-app$ echo foo | reverse | capitalize
```

