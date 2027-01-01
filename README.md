# den

den is a library of DSP modules for the web: oscillators, filters, envelopes,
delays, reverbs, sample players, spectral effects, and a MIDI instrument that is
ready to play. You connect them in TypeScript, and
[unworklet](https://github.com/escentier/unworklet) compiles the result to a
WebAssembly AudioWorklet.

The [playground](https://den-audio.vercel.app) has an example of every module
that you can edit and play in the browser.

den is on npm as `@denaudio/den`, and
[den-kit](https://github.com/escentier/den-kit), an app for making instruments and
effects, is built on it. den is before 1.0, so a new minor version can change the
API; the [changelog](CHANGELOG.md) says what to change in your code. Before you
rely on den, read [what is tested and what is not](#what-is-tested-and-what-is-not).

## Use den in your project

den runs in a Vite project with unworklet 0.6.0. Use Node 24. For TypeScript, also
add the settings from [unworklet's quick start](https://github.com/escentier/unworklet#quick-start).

```sh
npm install @denaudio/den @unworklet/core@0.6.0
npm install -D vite @unworklet/unplugin@0.6.0
```

```ts
// vite.config.ts
import unworklet from '@unworklet/unplugin';

export default { plugins: [unworklet()] };
```

The instrument is a complete processor. Export it with the settings you want:

```ts
// bass.processor.ts
import { bassConfig, createInstrument } from '@denaudio/den/instrument';

export default createInstrument(bassConfig);
```

Most other modules are parts that you put together in a processor of your own, such
as this drive into a reverb:

```ts
// room.processor.ts
import { audioInput, audioOutput, bool, defineProcessor, f32, forSample, instantiate, param } from '@unworklet/core';
import { drive } from '@denaudio/den/drive';
import { algorithmicReverb } from '@denaudio/den/reverb';

export default defineProcessor(({ sampleRate }) => {
  const input = audioInput({ name: 'main', channels: 2 });
  const output = audioOutput({ name: 'main', channels: 2 });
  const gain = param.f32({ default: 2, min: 0, max: 8, automationRate: 'a-rate' }).named('gain');
  const mix = param.f32({ default: 0.3, min: 0, max: 1, automationRate: 'a-rate' }).named('mix');

  const left = instantiate(drive, { sampleRate, curve: 'soft' }, { name: 'left' });
  const right = instantiate(drive, { sampleRate, curve: 'soft' }, { name: 'right' });
  const room = instantiate(algorithmicReverb, { sampleRate, decaySeconds: 1.5 }, { name: 'room' });

  return {
    process() {
      forSample(i => {
        const wet = room.tick(
          left.tick(input.ch(0).at(i), gain.at(i), f32(1), bool(false)),
          right.tick(input.ch(1).at(i), gain.at(i), f32(1), bool(false)),
          { mix: mix.at(i), bypass: bool(false), reset: bool(false) },
        );
        output.ch(0).at(i).write(wet.left);
        output.ch(1).at(i).write(wet.right);
      });
    },
  };
});
```

Import a processor with `?worklet` and create a node from it. You connect the node
like any other audio node:

```ts
// main.ts
import { createNode } from '@unworklet/core';
import { bassParameters } from '@denaudio/den/instrument';
import bass from './bass.processor.ts?worklet';
import room from './room.processor.ts?worklet';

// Browsers start audio only after a click or a key press.
document.querySelector('button')!.onclick = async () => {
  const ctx = new AudioContext();
  const synth = await createNode(ctx, bass, { initial: bassParameters });
  const effect = await createNode(ctx, room);
  synth.outputs.main.connect(effect.inputs.main);
  effect.outputs.main.connect(ctx.destination);

  effect.params.mix.value = 0.4;
  synth.midi.midi.send({ type: 'noteOn', channel: 0, note: 36, velocity: 100 });
};
```

- The modules whose names start with `spectral`, both convolutions, `spatial-chains`
  and `resident-time-stretch` also need `renderQuantumSize`. `defineProcessor` gives it
  to you next to `sampleRate`.
- A snapshot restores only into the same processor, at the same sample rate and
  render quantum.

## Modules

Import a module from `@denaudio/den/<name>`. Each link explains the controls, their
ranges and the limits.

| For | Modules |
| --- | --- |
| Ready to play | [`instrument`](docs/instrument.md) with [bass, percussion and pad settings](docs/instrument-settings.md), [`musical-examples`](docs/musical-examples.md) (four small patches to start from) |
| Oscillators and noise | [`oscillator`](docs/filter-oscillator.md) (sine, saw), [`virtual-analog`](docs/virtual-analog.md) (pulse, triangle, noise), [`source`](docs/sources.md) (FM, PM, additive, unison), [`wavetable`](docs/wavetable.md), [`resonator`](docs/sources.md) (modal, comb) |
| Samples and grains | [`sample`](docs/sample.md) (player, multisample, grains), [`loop-crossfade`](docs/loop-crossfade.md), [`resident-recorder`](docs/resident-recorder.md) (records a take), [`live-buffer`](docs/live-buffer.md) and [`live-granular`](docs/live-granular.md) (play the most recent input again, as it was or in grains), [`resident-time-stretch`](docs/resident-time-stretch.md) (experimental) |
| Envelopes, LFOs and sequences | [`envelope`](docs/contracts.md#module-boundaries-and-provisional-defaults) (ADSR), [`lfo`](docs/contracts.md#module-boundaries-and-provisional-defaults) (sine), [`musical-controls`](docs/musical-controls-contract.md) (curved ADSR, tempo LFO), [`modulation`](docs/control-modulation.md) (clock, step sequence, multi-segment envelope, random, arpeggiator), [`pitch-quantizer`](docs/pitch-quantizer.md) |
| Voices and expression | [`voice-policy`](docs/voice-policy.md) (voice allocation), [`performance`](docs/performance.md) (sustain pedal, glide, tuning), [`mpe-expression`](docs/mpe-expression.md) |
| Filters and EQ | [`filter`](docs/filter-oscillator.md) (low-pass), [`state-variable-filter`](docs/catalog-filters.md), [`biquad-eq`](docs/catalog-filters.md), [`character-filter`](docs/character-filter.md), [`formant-bank`](docs/catalog-filters.md), [`crossover`](docs/catalog-filters.md) |
| Drive | [`drive`](docs/drive.md) (also bit and sample-rate reduction), [`curve-shaper`](docs/curve-shaper.md), [`oversampled-drive`](docs/oversampled-drive.md) |
| Dynamics | [`dynamics`](docs/dynamics.md) (compressor, expander, gate, ducking), [`lookahead-limiter`](docs/lookahead-multiband.md), [`multiband-dynamics`](docs/lookahead-multiband.md) |
| Delay and modulation effects | [`delay-fx`](docs/delay-fx.md), [`delay-settings`](docs/delay-settings.md) (chorus and rhythmic delay for `delay-fx`), [`stereo-delay`](docs/catalog-modulation-fx.md) (ping-pong, multi-tap), [`dual-head-delay`](docs/dual-head-delay.md), [`delay-readhead`](docs/delay-readhead.md), [`modulation-fx`](docs/catalog-modulation-fx.md) (flanger, phaser), [`frequency-shifter`](docs/frequency-shifter.md) |
| Reverb and convolution | [`reverb`](docs/catalog-modulation-fx.md), [`freeze-reverb`](docs/freeze-reverb.md), [`spatial-chains`](docs/spatial-chains-entry.md) (early reflections with a reverb tail, plain or pitched), [`convolution`](docs/convolution.md) (up to 128 samples), [`prepared-convolution`](docs/prepared-convolution.md) (up to 8,192 samples) |
| Pitch and spectrum | [`windowed-pitch-shift`](docs/windowed-pitch-shift.md), [`spectral-gate`](docs/spectral-gate-entry.md), [`spectral-freeze`](docs/spectral-freeze-entry.md), [`spectral-texture`](docs/spectral-texture-entry.md) (blur, cross-synthesis), [`filterbank-vocoder`](docs/filterbank-vocoder-entry.md) |
| Examples and test parts | [`instrument-example`](docs/instrument.md) (how to put your own oscillator and filter into the instrument), [`spectral`](docs/spectral.md) (FFT and back, unchanged), `gate` and the package root (a one-sample delay) |

## What is tested and what is not

- The tests compare each module's output with a reference that is calculated
  independently of den's code. CI also plays an example of every module in Chromium.
  Other browsers are not tested.
- den does not guarantee that a graph runs in real time on your device. Large ones
  were too slow on a test machine: the instrument starts at four voices because 16
  missed the audio deadline. Try your graph on the devices you care about.
- The tests check numbers, not whether a module sounds good.
- The module pages mark audio that nobody has approved as a reference recording with
  **CANDIDATE**, and graphs without a real-time guarantee with **NOT_CLEARED**. You can
  use modules with either mark.

The [catalog status](docs/catalog-status.md) says how each module is tested and what
den does not cover yet.

## Work on den

```sh
npm ci
npm exec -- playwright install --with-deps chromium
npm run check
npm test
npm run build:site
```

`npm test` also packs den, installs it in a clean project and plays it in Chromium. To
use a Chromium that you already have, set `CHROMIUM_PATH`. What the tests render goes
to `artifacts/`. `npm run build:site` builds the playground, which has
[its own page](https://github.com/escentier/den/blob/main/playground/README.md).

[AGENTS.md](https://github.com/escentier/den/blob/main/AGENTS.md) has the rules for
changes, and [RELEASE.md](https://github.com/escentier/den/blob/main/RELEASE.md) explains
releases.

## License

den is available under either the [MIT License](LICENSE-MIT) or the
[Apache License 2.0](LICENSE-APACHE), at your option.
