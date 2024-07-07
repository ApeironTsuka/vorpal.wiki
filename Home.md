[![Stand With Ukraine](https://raw.githubusercontent.com/vshymanskyy/StandWithUkraine/main/banner2-direct.svg)](https://standwithukraine.pp.ua)

### API

#### [`vorpal`](https://github.com/ApeironTsuka/vorpal/wiki/api-|-vorpal)

Basic methods for a Vorpal instance, including an API for argument parsing, prompt control, logging, extensions and automation.

#### [`vorpal.command`](https://github.com/ApeironTsuka/vorpal/wiki/api-|-vorpal.command)

Create and customize the commands for your interactive CLI.

#### [`vorpal.mode`](https://github.com/ApeironTsuka/vorpal/wiki/api-|-vorpal.mode)

A special type of `command` that puts the user into a mode where-in everything typed is taken as a literal command.

#### [`vorpal.catch`](https://github.com/ApeironTsuka/vorpal/wiki/api-|-vorpal.catch)

A special type of command that's fired when the user runs text that hasn't been registered as a command.

#### [`vorpal.ui`](https://github.com/ApeironTsuka/vorpal/wiki/api-|-vorpal.ui)

Tools for direct and easy manipulation of your screen, including editing the prompt, user input and re-drawing the screen.

#### [`CommandInstance`](https://github.com/ApeironTsuka/vorpal/wiki/api-|-CommandInstance)

When a command is fired in Vorpal a `commandInstance` is created and exposed through the `this` in the context of the command. The instance exposes methods for logging and prompting mid-command.

---

### [Creating Extensions](https://github.com/ApeironTsuka/vorpal/wiki/Docs-%7C-Creating-Extensions)

You can build and publish your own extensions for Vorpal.

### [Events](https://github.com/ApeironTsuka/vorpal/wiki/Docs-%7C-Events)

Vorpal is an event emitter and exposes custom events, useful for a programmatic control of Vorpal.

### [FAQ](https://github.com/ApeironTsuka/vorpal/wiki/FAQ)

### [Porting to 2.x](https://github.com/ApeironTsuka/vorpal/wiki/Docs-%7C-Porting)
