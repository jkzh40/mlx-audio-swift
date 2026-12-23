# Fork: jkzh40/mlx-audio-swift

This fork of `Neywa-Labs/mlx-audio-swift` carries the fixes that Cut Room needs from two models: DeepFilterNet v3 for
voice denoise, and Stable Audio 3 Medium for music generation. Each fix goes upstream as its own pull request. The fork
holds no feature that upstream would not take, and it goes when upstream releases every fix.

## Branches

| Branch | Base | Holds |
|---|---|---|
| `main` | `upstream/main` | This file. Sync it with `upstream/main` and keep no other change on it |
| `fix/<name>` | `upstream/main` | One gap's fix and its test, the branch of its upstream pull request |
| `pinned` | The latest release tag, now `v0.2.2` | The release plus each `fix/<name>` that upstream has not released. Consumers pin a commit of this branch |

A consumer returns from `pinned` to an upstream release when that release includes every fix it needs.

## Gaps

Each gap names its evidence, its fix, and the test that fails without the fix. Section "Evidence" holds the runs.

| ID | Gap | Severity | Status |
|---|---|---|---|
| G1 | DeepFilterNet's offline `enhance` returns NaN after about 79 s | Blocker | Open |
| G2 | DeepFilterNet and Stable Audio 3 clip their output to [-1, 1] | Blocker | Open |
| G3 | `DeepFilterNetModel.fromPretrained()` fails on its default repository | Minor: `fromLocal` works | Open |
| G4 | Whisper returns segment times, not word times | Open question: needed only if a consumer picks Whisper | Not started |
| G5 | `MLXAudioSTS` depends on `MLXAudioTTS` and `MLXAudioSTT` | Cost, not a defect | Not planned |

### G1. DeepFilterNet's offline `enhance` returns NaN after about 79 s

`bandMeanNorm` and `bandUnitNorm` in `Sources/MLXAudioSTS/Models/DeepFilterNet/DeepFilterNetDSP.swift` compute the
exponential moving average in closed form: `pow(a, t)`, `1 / pow(a, t)`, and a `cumsum`, in float32. Near frame 7,909,
`pow(a, t)` underflows to 0 and its inverse overflows to infinity. The product `0 × ∞` is NaN, and every later sample of
the output is NaN.

1. The first NaN falls at 79.09 s for each input of 90 s or more. Inputs of 30 s and 60 s return no NaN.
2. The audio does not cause it: 60 s cut from 40 s or from 60 s into the same file return no NaN.
3. The streaming path (`DeepFilterNetStreamer`) updates its state frame by frame and does not use these functions. The
   exact paths `bandMeanNormExact` and `bandUnitNormExact`, which only v1 uses, do not either.
4. The closed form weights the initial state by `a^t`. The recurrence `state = (1 − a) · x + a · state` of the exact
   paths and of libDF weights it by `a^(t+1)`. The difference fades with time, but a test against the exact paths sees
   it in the first frames.

Fix: keep the parallel form, but reset its base every block of frames. For a block of `B` frames starting at state `s`,
`state[t] = a^(t+1) · s + (1 − a) · Σ a^(t−k) · x[k]`, with `t` and `k` counted from the block's start.
A block of 1,024 frames keeps `a^−t` near 3 × 10⁴, far inside float32. Carry the last state of a block into the next.

Test: a 120 s input of noise returns no NaN, and its features match `bandMeanNormExact` and `bandUnitNormExact` within
float32 tolerance over its whole length. The test fails on `upstream/main`.

### G2. DeepFilterNet and Stable Audio 3 clip their output to [-1, 1]

| Site | Line at `v0.2.2` |
|---|---|
| `DeepFilterNetModel.enhance` | `Sources/MLXAudioSTS/Models/DeepFilterNet/DeepFilterNetModel.swift:423` |
| `DeepFilterNetModel.enhanceStreaming`, the full result | `Sources/MLXAudioSTS/Models/DeepFilterNet/DeepFilterNetModel.swift:492` |
| `StableAudio3Model.generate(text:options:)` | `Sources/MLXAudioTTS/Models/StableAudio3/StableAudio3Model.swift:272` |

Cut Room denoises a voice lifted to −20 LUFS in float, and its compressor and limiter come after the denoise. Such takes
peak up to 8.5 dB over full scale, and a clip there destroys peaks that the limiter would have kept. Cut Room scales
each generated music take so its peak sits at −1 dBFS. Stable Audio 3 takes peak above 1.0, and its clip removed 272 to
1,350 samples per take in the Python port. A caller cannot undo a clip:

1. DeepFilterNet's result depends on its input's level, so scaling the input down changes the denoise.
2. Stable Audio's unclipped audio stays internal: `sample` and `decoder` are not public.

Fix: a `clip: Bool` parameter, `true` by default, on `enhance`, on `enhanceStreaming`, and in
`StableAudio3GenerationOptions`. With `false`, each returns the model's output as it is. The default keeps upstream's
behavior.

Test: an input scaled to peak at 2.8 returns a peak above 1.0 with `clip: false`, and exactly 1.0 by default. Stable
Audio's test checks that `clip: false` returns the same samples as the default wherever the default is inside
(−1, 1).

### G3. `DeepFilterNetModel.fromPretrained()` fails on its default repository

`mlx-community/DeepFilterNet-mlx` keeps its weights in `v1/`, `v2/`, and `v3/`. After the download,
`ModelUtils.resolveOrDownloadModel` in `Sources/MLXAudioCore/ModelUtils.swift` looks for a `.safetensors` file at the
snapshot's top level only. It finds none, clears the cache it has just downloaded, and throws
`ModelUtilsError.incompleteDownload`. The README's default example fails.

Fix: check the required extension in the requested subfolder, or anywhere in the snapshot's manifest.

Test: in `Tests/ModelUtilsCacheTests.swift`, a snapshot whose only weights sit in a subfolder resolves. The test fails
on `upstream/main`.

### G4. Whisper returns segment times, not word times

`STTOutput.segments` carries each segment's start and end. Word times need the decoder's cross-attention on its
alignment heads, aligned to the audio by dynamic time warping, as OpenAI's Whisper and whisper.cpp do. The Qwen3 forced
aligner in this package aligns words to audio and could follow any transcriber instead.

This gap concerns transcription with word times. Fix it only after a consumer picks Whisper on this package over
`SpeechTranscriber` and the forced aligner.

### G5. `MLXAudioSTS` depends on `MLXAudioTTS` and `MLXAudioSTT`

A consumer of DeepFilterNet alone compiles about 120k lines of text-to-speech and speech-to-text code. A clean
`xcodebuild` of a one-file tool takes 6 minutes on an M5 Max, and its binary is 35 MB. A product per model family would
remove the cost. The split is upstream's design, so the fork does not carry it.

## Evidence

Runs of 2026-12-23 on an Apple M5 Max with 64 GB, macOS 27.2.1, Swift 6.4.2, `v0.2.2`. The reference is DeepFilterNet
0.5.6's Python `enhance` with its `DeepFilterNet3` checkpoint, on torch 2.2.2 on the CPU, as Cut Room runs it today.
MLX's Metal library needs an `xcodebuild` build: `swift build` builds a tool that cannot load it.

Parity on 15.6 s of a take mixed with its room tone, 48 kHz mono:

| Measure | Result |
|---|---|
| Length | Equal to the input in both |
| Lag | 0 samples |
| Difference from the Python output | 40.3 dB below the signal. Correlation 0.99995 |
| Two Swift runs | Identical samples |

Speed and memory on 300 s of takes mixed with room tone. The Swift output turned NaN after 79 s (G1), so its times
include the work on NaN. Rerun after G1's fix.

| Engine | Load | Enhance, warm, three runs | Peak memory |
|---|---|---|---|
| Python, CPU, 18 threads | 0.10 s | 10.37 s, 10.75 s, 10.66 s | 7.9 GB resident |
| Swift, MLX on the GPU | 0.02 s | 1.63 s, 1.49 s, 1.16 s | 6.3 GB of MLX memory, 0.7 GB resident |

The first `enhance` of a process takes about 5 s more while MLX compiles its kernels. On 15.6 s the Swift path took
0.13 s warm.

`loadAudioArray(from:sampleRate:)` read all 14,400,000 samples of the 300 s file. The spike's own `AVAudioFile` read
came up 807 samples short on a 15.6 s file and was not pursued.

Stable Audio 3 was read, not run: its settings match the Python port's for the medium model, with 8 ping-pong steps,
cfg 1, and the medium checkpoint's decoder. Its seeds come from MLX Swift's generator, so a seed does not reproduce a
take of the Python port.
