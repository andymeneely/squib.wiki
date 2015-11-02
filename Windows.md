I recommend using the *non-64 bit* RubyInstaller at http://rubyinstaller.org. Both 32-bit and 64-bit have worked in our tests, but the Ruby community tends to do better with 32-bit support these days.

**NOKOGIRI ISSUES** Ruby 2.2 on Windows conflicts with one of Squib's dependencies called Nokogiri (read the WTF-y issue here: https://github.com/sparklemotion/nokogiri/issues/1256) UPDATE: their pre-releases have fixed this exact issue - just install nokogiri-1.6.7.rc3-x64-mingw32 (or higher). Or, as a last resort, use 2.1 or 2.0 for Windows users.

You do not need to install DevKit to install Squib. If you want to hack on Squib, however, you will need DevKit to install its development dependencies. 