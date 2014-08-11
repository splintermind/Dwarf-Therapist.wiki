[Homebrew](http://brew.sh/) is your best friend for building anything on OS/X.  Note that DT uses QT5, not QT4, so we'll have to force Homebrew to use QT5.  (If you have QT4 installed, I'm sorry.  Try unlinking it, building DT, then relinking it.)  If this is your first time building Homebrew, I'm _pretty_ sure that it'll install all the other prerequisites you need (gcc and so forth).

```
$ brew install qt5
$ brew link qt5 --force
```

Download the latest source of DT.  I prefer SSH.  Your mileage may vary.

```
$ git clone git@github.com:splintermind/Dwarf-Therapist.git
```

Enter the directory and go!

```
$ cd Dwarf-Therapist
$ qmake
$ make
```

This will take a few minutes.  If it completes without errors, congratulations!  If you have problems, I'm very sorry for your loss.  Report an issue, I guess?

Next, build the DMG distribution.

```
$ cd osx
$ bash ./makedist.sh
```

Now, there's a little silliness in the current DMG-building script, but nothing too terrible.  It's just got an extra ../ at the moment.  (As of August 10, 2014)  It's going to place the brand new, final release .DMG in the directory 'dist' _in the same directory as the Dwarf-Therapist source directory_.  So you should find it at...

```
$ cd ../../dist
```

Open that in Finder.  Install as a normal application.  Note that you need to enter credentials whenever launching DT; this is normal, as it needs to go inter-process to read memory values out of the DF process.