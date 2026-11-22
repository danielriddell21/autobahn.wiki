# Sound

Every sound is synthesised at startup from crucible's `synth`, the same way the
geometry is generated in code. There are no audio files.

| | |
|---|---|
| engine | a drone of four detuned voices, pitched by road speed and swelled by throttle |
| siren | the British two-tone, alternating on about a half second |
| tyres | filtered noise, while the rear axle is actually sliding |
| impact | a thud scaled and pitched by how hard the collision was |
| horn | another driver leaning on theirs, from the distance and bearing they are at |
| rain | a loop whose volume follows how much is falling |
| thunder | after each lightning flash, by the delay the flash gives it |
| crowd | the murmur of a [night event](Night-events), louder the nearer you are |
| fireworks | a bang for each launch at a fair |

The siren is panned by the bearing to the nearest unit on a call — a police unit
in pursuit, or an ambulance with its blue lights on — so it arrives from the side
the car is really on and swings across as it overtakes. The weather and the
night events are second and third kits beside the first, opened after it because
the audio device belongs to that one.
`-mute` silences everything, and a machine with no audio device gets a kit that
simply stays quiet rather than an error.

### What went back into crucible

`synth` documented itself as rendering PCM "ready for an Ebiten/oto audio
player", and it was — but a front-end that is not Ebiten cannot take raw PCM.
raylib, SDL and most others will only load an encoded file from memory, so this
game carried a forty-four byte RIFF header writer to bridge the gap.

That belonged in `synth` rather than in each app, so it is there now, as of
`v0.15.2`:

```go
// WAV wraps rendered PCM in a RIFF header, for players that take a file
// rather than raw samples.
func WAV(pcm []byte) []byte
```

It is purely additive, needs nothing from the app side, and makes `synth`
usable from any front-end rather than only from an Ebiten one. The game's own
writer is gone, and `internal/audio` calls `synth.WAV`.
