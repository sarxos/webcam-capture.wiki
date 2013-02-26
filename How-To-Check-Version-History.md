Sometimes it very important to check what changes has been a incorporated in particular version. For Webcam Capture project there are two ways do do that.

### The Easy Way

Use milestones view:

* [What has been done in existing releases](https://github.com/sarxos/webcam-capture/issues/milestones?state=closed)
* [What is planned for next releases](https://github.com/sarxos/webcam-capture/issues/milestones?state=open&with_issues=yes)

_(don't forget to clear milestones filter to go back to normal issues view)_

### The Hard Way

Use ```gitk``` tool in cloned repository:

```
$ git clone git://github.com/sarxos/webcam-capture.git
$ cd webcam-capture
$ gitk --all
```

### ZIP Assembly

There is also ```CHANGELOG.htm``` file in ZIP assembly available for each release. The ZIP files can be downloaded from [my private repository](http://repo.sarxos.pl/maven2/index.php?dir=com%2Fgithub%2Fsarxos%2Fwebcam-capture%2F).

### That Sucks, I Need Some Listing!

Sure, please see all changes listed for specific release:

* [v0.3.9](https://github.com/sarxos/webcam-capture/wiki/Changelog-For-v0.3.9)
* [v0.3.8](https://github.com/sarxos/webcam-capture/wiki/Changelog-For-v0.3.8)
* [v0.3.7](https://github.com/sarxos/webcam-capture/wiki/Changelog-For-v0.3.7)
* [v0.3.6](https://github.com/sarxos/webcam-capture/wiki/Changelog-For-v0.3.6)
* [v0.3.5](https://github.com/sarxos/webcam-capture/wiki/Changelog-For-v0.3.5)
* [v0.3.4](https://github.com/sarxos/webcam-capture/wiki/Changelog-For-v0.3.4)
* [v0.3.3](https://github.com/sarxos/webcam-capture/wiki/Changelog-For-v0.3.3)
* [v0.3.2](https://github.com/sarxos/webcam-capture/wiki/Changelog-For-v0.3.2)
* _(everything earlier is like a dinosaurs, pretty damn old)_

Just for my memory - to generate log for each release (replace _version-tag_ with specific versions):

```plain
$ git log \
  [version-tag]..[version-tag] --first-parent \
  --pretty=format:"* [%h](https://github.com/sarxos/webcam-capture/commit/%h) by %an at %ad - %s"
```