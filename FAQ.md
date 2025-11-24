## Why do some songs show the wrong or repeated album artwork?

By default, Booming Music pulls album covers from the Android MediaStore, matching them to the album each song belongs to. That means all tracks from the same album will share the same image, which helps save resources and keeps the app running smoothly.  
Because of this, the app doesn’t use the artwork that might be embedded inside the audio files themselves.  

If you’d rather see the embedded artwork, open Settings > Library, scroll to the bottom, and switch on “Ignore MediaStore covers”. After that, just restart the app and your changes will take effect.

## Why is the year not showing on some albums/songs, but it is showing in the tag editor?

Android's MediaStore isn't capable of reading some ID3v2.4 tags. Only ID3v2.4 tags are fully supported. See [here](https://github.com/mardous/BoomingMusic/wiki/Miscellaneous#converting-id3v24-to-id3v23) for instructions.

## Aren't lyrics supposed to be downloaded automatically?

Yes, they are, but not in the F-Droid release, only the Github release.

To enable automatic download of lyrics, go to the 'Library' page in the settings, and scroll down to the 'Metadata' section. From there, enable 'Auto download metadata', and you're done.