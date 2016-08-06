### Integration

This page lists known gotchas and their solutions in integrating Vorpal with other Node applications.

#### Nodemon

When using Vorpal with Nodemon, the command history will not function unless you create a  `nodemon.json` file with the following setting:

```
{
  "restartable": false
}
```

[Reference](https://github.com/remy/nodemon/blob/master/faq.md#nodemon-doesnt-work-with-my-repl)
