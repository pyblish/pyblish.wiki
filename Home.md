[![][0]][1]

Welcome to Pyblish.

**Quick links**

- [[Installation]]
- [Tutorial](http://forums.pyblish.com/t/learning-pyblish-by-example)
- [Forums](http://forums.pyblish.com)

[0]: https://cloud.githubusercontent.com/assets/2152766/12704096/b74e8778-c84a-11e5-94f6-adc0c3c50447.png
[1]: https://www.youtube.com/watch?v=j5uUTW702-U

<br>
<br>
<br>

### What is it?

Pyblish answers the two most commonly asked questions by artists and TDs.

```
   _________________________              _______________________________
  /                         \      |     /                               \
 | - Where do I save it?     |     |    | How do I get artists to..       |
 | - How do I format it?     |     |    |   - save in the proper place?   | 
  \___________________________\    |    /_  - format appropriately?       |
                                o  |  o   \______________________________/
                                /| | |\
                               / | | | \
           The Artist              |                The TD
```

Technically, Pyblish is a test-runner and file exporter. The idea being that you export only what has passed the tests.

Clearly stating what Pyblish is and does has been a challenge since it was born.

To those familiar with publishing in major studios, odds are it's very similar. The issue lies in how different publishing is to different people and studios. For example, some test and some do not. Pyblish assumes you do.

For others, feel free to consider it a test-runner, much like `nose`. But where `nose` applies to software, Pyblish applies to content - the kind of content you create in Maya, Nuke, Photoshop, Zbrush and Mari etc. In those cases, `nose` is less of an ideal choice, due to the end user being artists and not software developers. Artists needs something tangible and up-front, something they can interact with.

Some have reported this summary to make sense.

- [[What is publishing]]

But for most users, considering they have *no* prior experience with publishing, skimming the getting started guide is the most direct route to knowing whether it is for you or not.

- [Pyblish by example](http://forums.pyblish.com/t/learning-pyblish-by-example)

<br>
<br>
<br>

### Why Pyblish?

Every successful studio I have ever worked at published. Unfortunately, publishing is a rather mystic art known only to those who stand on the shoulders of giants; where the giants are only found in-house at major studios.

Pyblish is meant to expose publishing to the general public and improve the practice overall.

<br>
<br>
<br>

### Who makes it?

Originally created by [Abstract Factory](http://abstractfactory.io), a research and development company based in London with founder [Marcus Ottosson](https://www.linkedin.com/in/marcusottosson), Pyblish always has been and always will be a free and open source framework for anyone to join.

<br>
<br>
<br>

### Installation

Installation involves (1) installing dependencies and (2) cloning this repository.

**1. Dependencies**

You can either build the [[dependencies]] yourself, or download [Pyblish Shell] for your platform, a bundle of pre-compiled Pyblish dependencies.

- [Pyblish Shell]

[Pyblish Shell]: https://github.com/pyblish/pyblish-shell/releases

**2. Cloning**

The final step of the process is cloning Pyblish itself and appending it to your `PYTHONPATH`.

```bash
$ git clone https://github.com/pyblish/pyblish
$ set PYTHONPATH=%cd%/pyblish/pythonpath       # Windows
$ export PYTHONPATH=$(pwd)/pyblish/pythonpath  # Linux & OSX
$ pyblish_shell -m pyblish_qml --debug
```

You should be seeing a Pyblish QML window with lots of instances and plug-ins. Go on, hit the "play" button and watch it go!

Now you can move on to the [[Usage Guide]].

<br>
<br>
<br>

### Contact

For questions, bug reports or just general chit-chat - you can find us, along with the community, in the [Forums](http://forums.pyblish.com) and on [Gitter][gitter].

[gitter]: https://gitter.im/pyblish/pyblish
[tracker]: ../../issues