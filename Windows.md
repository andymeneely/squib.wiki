# Install from rubyinstaller.org

  1. Head over to http://rubyinstaller.org and get the latest Ruby. 32 or 64 bit doesn't matter.
  2. Install Ruby, making sure to indicate you add Ruby to your PATH. For Ruby 2.4+ you will be asked if you want MSYS2 - keep that box checked. A command prompt will come up with three options about MSYS2 - choose (3), MSYS2 and MINGW devleopment toolchain. This will start up _another_ installer to install MSYS2. Once this is all done, you have Ruby!
  3. Open up a Command Prompt (Start Menu, type `cmd`)
  4. Run `gem install squib`
  5. `cd` to the directory of your choosing
  6. `squib new hello-world`
  7. `cd hello-world`
  8. `ruby deck.rb`

# Known Issues & Solutions

## MSYS2?
The new version from rubyinstaller.org for the Ruby 2.4 series has a new set of C compilers built in (instead of DevKit). You should install these.

## Nokogiri issues on Ruby 2.4

As of June 21, 2017, the Nokogiri Gem (a gem Squib uses to parse Excel files) has not updated properly to work with Ruby 2.4 on Windows. 

They discuss how to fix this here: https://github.com/oneclick/rubyinstaller2/wiki/FAQ#user-content-update-install

So the install sequence is:

  1. Head over to http://rubyinstaller.org and get the latest Ruby. (64 bit for this example).
  2. Install Ruby, making sure to indicate you add Ruby to your PATH
  3. Open up a Command Prompt (Start Menu, type `cmd`)
  4.Run `ridk exec pacman -S mingw-w64-x86_64-sqlite3 mingw-w64-x86_64-libxslt`
  4. Run `gem install squib`
  5. `cd` to the directory of your choosing
  6. `squib new hello-world`
  7. `cd hello-world`
  8. `ruby deck.rb`

## DevKit?
For Ruby 2.3 and below you might have the option to use DevKit. You do not need to install DevKit to install Squib. If you want to hack on Squib, however, you will need DevKit to install its development dependencies. 

## Windows Linux Subsystem?

I followed these instructions to get set up: https://gorails.com/setup/windows/10. I went with rbenv after giving up on rvm and its insanity.
