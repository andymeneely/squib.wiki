# Install from rubyinstaller.org

  1. Head over to http://rubyinstaller.org and get the latest Ruby.
  2. Install Ruby, making sure to indicate you add Ruby to your PATH
  3. Open up a Command Prompt (Start Menu, type `cmd`)
  4. Run `gem install squib`
  5. `cd` to the directory of your choosing
  6. `squib new hello-world`
  7. `cd hello-world`
  8. `ruby deck.rb`

# Known Issues & Solutions

## Use non-64 bit
I recommend using the *non-64 bit* RubyInstaller at http://rubyinstaller.org. 

Squib seems to work with either 32-bit and 64-bit installation. The Ruby community tends to do better with 32-bit support these days, but this has improved greatly in recent years.

## Nokogiri issues
If you get an error like `LoadError: cannot load such file -- nokogiri/nokogiri`, there's a known issue with Ruby 2.2 and Nokogiri (one of Squib's dependencies). Read the WTF-y issue here: https://github.com/sparklemotion/nokogiri/issues/1256. 

To work around this, the Nokogiri folks have a pre-release build that fixes this issue. Just run:

```
gem install nokogiri --pre
```
This should install `nokogiri-1.6.7.rc3-x64-mingw32`, and should fix the problem.

## DevKit?
You do not need to install DevKit to install Squib. If you want to hack on Squib, however, you will need DevKit to install its development dependencies. 

## Windows Linux Subsystem?

I followed these instructions to get set up: https://gorails.com/setup/windows/10. I went with rbenv after giving up on rvm and its insanity.
