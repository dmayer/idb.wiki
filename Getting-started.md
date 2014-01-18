# Prerequisites

* Ruby (tested with 1.9 and 2.0)
  * With bundler (`gem install bundler`)

* qt libraries and `cmake` for compiling the qt ruby bindings.
  * OS X: `brew install qt cmake`
  * Ubuntu: `apt-get install cmake libqt4-dev`

* Some helpers used internally by `gidb`: git, rsync, libimobiledevice, plist-util
  * OS X: `brew install libimobiledevice` (rsync, git, plist-util should already be there.
  * Ubuntu: `apt-get install git-core libimobiledevice-utils libplist-utils`

* Clone the repo 
  * Using `--recursive` to include the `dumpdecrypted` repo (https://github.com/stefanesser/dumpdecrypted).
  * `git clone --recursive git@github.com:dmayer/idb.git`

* Bundle install ruby dependencies: `bundle install`
  * This will take a while since qt bindings may need to be compiled.
  * If the Qt compilation fails with some linker errors, your ruby does no support shared libraries. If you use `rvm` (http://rvm.io/) you can simply pass `--enable-shared` when installing a ruby.

* Run `ruby gidb.rb` and enjoy :-)