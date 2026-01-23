The amount of files installed to disk is much smaller than on the CD.

This is mainly because that the CD ships with frameworks for Windows such as DirectX 9 and installers for the Windows Installer API (the one needed to run MSI files) that might've been missing on the user's system (usually if they were running Windows 9X), INSTMSIA.exe for ANSI and INSTMSIW for Unicode.

Both KARAOKE.IAR and DATA.IAR are byte-identical between CD and after install, though the .IAI files are missing on the CD.

Apart from the standard autorun.exe and setup.exe, two files stand out from the rest, those being ONSEN.CAB (508KB) and protect.pro (41472KB).

Opening ONSEN.CAB in 7zip, we can see 5 different files, which then turn out to be the files that are installed on disk but with an obfuscated name:
* _30EE37890DF240DDAFA2F4100A9C4442 (1167360 bytes, same as Onsen.exe)
* _74CB7163713F49EFA478016638F2FB5B (1224 bytes, same as karaoke.iai)
* _8320089C468449D481B240953B6A0596 (11125 bytes, same as data.iai)
* _A18891070B5B42CE930849EA955C2C62 (56 bytes, same as Onsen.ini)
* _CB5A63478FFB40C7B206AB9D7BCF2157 (2 bytes, same as onsen.txt)


All the files are now in place, but what's up with protect.pro?

From offset 1333800 until 14B1800, there is hex 55, with the rest of the file being seemingly full of garbage/filler data.
Since there's no copy protection in the actual game, it can only be assumed that autorun potentially checks the file before running itself in case the disc is burned (due to weak sectors), though there isn't really a way to know right now for certain without decompiling the autorun file.