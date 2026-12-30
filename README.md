# blood-wave

[![BloodPkg](https://bloodpkg.org/badge/bchan930/blood-wave.svg)](https://bloodpkg.org/pkg/bchan930/blood-wave/)

Live audio for [Blood](https://github.com/anomalyco/blood): read a microphone or line-in, and play sound, in blocks of 16-bit samples.

Blood's own `audio` package synthesizes sound and `flac` stores it, but neither talks to a sound card. This package does, on Windows for now, through the `winmm` wave API. It was written for Blood 0.0.25.

## Install

```sh
blood pkg add https://github.com/bchan930/blood-wave --tag v0.1.0 --name wave --allow-ffi
```

- `--name wave` is needed: Blood does not allow the `-` of the repository's name in a fetched package's name.
- `--allow-ffi` is your approval for the package to call C functions (`winmm` and four from `kernel32`; [`package.blood`](package.blood) lists every one). Without it `blood pkg add` refuses.

This adds to your `package.blood`:

```blood
deps: [Dep { name: "wave", source: .Git { url: "https://github.com/bchan930/blood-wave", tag: "v0.1.0" }, allow_ffi: true }]
```

If another of your dependencies uses `wave`, approve it with `Grant { via: ["that_package", "wave"], allow_ffi: true }` in `grants`.

## Capture

```blood
pub fn main() fails { std.sys.IoError, wave.Error } {
    provide { std.sys.Host, wave.WinMM, wave.Driver.Windows } {
        let input: wave.Capture = wave.Capture.open(.None, .{ sample_rate: 48000, channels: 1, block_frames: 480 })?
        defer input.close()
        let blocks: u64 = 0
        while blocks < 200 {
            if input.read()? is .Some(samples) {
                blocks += 1
                if blocks % 50 == 0 { std.sys.Stdio.write_out("${wave.level(samples).rms} dBFS\n")? }
            } else { wave.pause(2) }
        }
    }
}
```

## Playback

```blood
pub fn main() fails { wave.Error } {
    provide { wave.WinMM, wave.Driver.Windows } {
        let output: wave.Playback = wave.Playback.open(.None, .{ sample_rate: 48000, channels: 1, block_frames: 480 })?
        defer output.close()
        let tone: Vec<i16> = []
        for i in 0..3840 { tone.push(if i / 55 % 2 == 0 { 1000 } else { -1000 }) }
        let _ = output.write(tone)?
        output.drain()?
    }
}
```

## API

| Function | What it does |
|---|---|
| `input_devices()`, `output_devices()` | `Vec<Device { index, name }>` |
| `Capture.open(device, format)` | Opens an input and starts to record; `.None` is the system's default |
| `capture.read()` | The next complete block as `Option<Vec<i16>>`; never waits |
| `capture.close()` | Stops and frees everything |
| `Playback.open(device, format)` | Opens an output |
| `playback.writable()` | How many blocks fit right now, 8 at most |
| `playback.write(samples)` | Queues what fits and returns how many samples that was; never waits |
| `playback.drain()` | Waits until everything has been played |
| `playback.close()` | Stops at once; `drain` first to hear the end |
| `level(samples)` | `Level { rms, peak }` in dBFS, from -120 (silence) to 0 |
| `Format { sample_rate, channels, block_frames }` | With `block_samples()`, `block_bytes()`, `block_ms()`, `is_valid()` |
| `Error { reason, code }` | `reason` is an enum, `code` the `MMRESULT`, `message()` says it in words |
| `pause(ms)` | Sleeps between polls |

`open`, `read`, `write` and `drain` can fail with `wave.Error`. After a failed `read` or `write` (someone pulled the plug), `close` the stream and open another.

`Capture` and `Playback` are `linear`: a program that forgets to `close` one does not compile. `defer input.close()` is the easy way.

`write` starts a new block each time, so give it whole blocks; a stream of small writes runs out of its 8 blocks early.

## Latency

Tens of milliseconds, not single digits. A recorded sample waits for its block to fill (10 ms with 480 frames at 48 kHz), and Windows' mixer adds its own share on the way in and out. Playback adds whatever you have queued, up to 8 blocks. Smaller blocks help until sound breaks up. That is fine for meters, tuners, recorders and games, and too slow to hear yourself play through it. These are expectations, not measurements.

Eight blocks are also how long you may be busy between polls before recorded sound is lost: 80 ms with 480 frames.

## Limits

- 64-bit Windows only.
- Polling only: nothing calls you when a block is ready.
- 16-bit PCM, one or two channels, 8 to 192 kHz.
- Windows cuts device names to 31 characters.

## Examples

```sh
blood run examples.devices.main           # lists inputs and outputs
blood run examples.meter.main -- 5        # input level for 5 seconds
blood run examples.beep.main              # a quiet 440 Hz tone
blood run examples.loopback.main -- 5     # input to output; use headphones, or it howls
```

They keep no audio and write none to disk.

## Other platforms

Everything above `Driver` is platform-neutral, and tests run it on a fake driver. A new platform is a `layer` for `wave.Driver` plus its `extern service`, as in [`src/winmm.blood`](src/winmm.blood).

Roadmap: WASAPI (lower latency on Windows), ALSA, CoreAudio.

## License

[MIT](LICENSE)
