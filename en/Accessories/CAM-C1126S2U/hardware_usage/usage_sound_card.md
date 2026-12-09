## Sound Card [step]

### MIC Usage
* Record audio

```bash
$ arecord -l

# Select the sound card and record audio
$ arecord -f cd -Dhw:0,0 -d 10 -c 8 /tmp/test.wav
```

<Callout title="Note" type="info">

Use `arecord -l` to view all available MIC devices.

</Callout>

PC uses ADB tool to copy the recorded audio to the computer for playback verification

```bash
adb pull /tmp/test.wav ./