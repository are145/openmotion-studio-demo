# OpenMotion Studio

**Beat-synced motion design, without a render stack.** OpenMotion Studio is an early browser-based prototype for creators who want to try rhythm, typography, and shot pacing before committing to a full music-video edit.

## The problem

It is easy to make individual animated effects, but harder to make cuts, typography, and movement land together on the beat. This prototype puts all three on the same timeline, so a creator can experiment with pacing without manually retiming every scene.

## Try the demo

1. Download this repository (Code → Download ZIP) and extract it.
2. Open `index.html` in Chrome or Edge. No install, sign-in, or internet connection is required.
3. Press **Play**, change the BPM, or scrub through the 16-beat loop.
4. Turn on **Synth clicks** to hear the beat while previewing. **Export silent WebM** records one loop in real time in supported browsers; the clicks are not exported.

At 120 BPM, the four scenes last eight seconds total. Every four beats the palette and composition change; each beat drives a short type and shape accent.

## How it works

- **Beat grid:** playback time and BPM map to a scene, beat index, and fractional beat phase.
- **Visuals:** Canvas draws original geometric graphics and uses system typography. No media or fonts are downloaded.
- **Sound:** Web Audio synthesizes an optional metronome. No recorded audio is bundled.
- **Preview export:** MediaRecorder captures the canvas as silent WebM where supported.

`index.html` is self-contained. Run `node test.mjs` to check beat boundaries, rounding, scene drawing paths, and absence of external assets.

## What's next

This is a prototype, not a finished MV editor. Next steps are a user-defined cue sheet, reusable scene presets, and a frame-accurate export option. Automatic song analysis and AI-assisted direction are **not** implemented. Feedback on beat accents, cut timing, or accessibility is welcome through GitHub Issues.

## 한국어

버튜버 MV나 키네틱 타이포를 만들기 전에, 컷 전환과 글자 움직임이 음악 박자에 잘 붙는지 시험하는 브라우저 데모예요. 압축을 풀고 크롬이나 엣지에서 `index.html`을 열면 설치 없이 실행됩니다. 샘플은 코드로 만든 도형과 합성 클릭음만 사용하며, 실제 방송·거래처 영상·음원은 포함하지 않습니다.

## License

[MIT](LICENSE) covers the source in this repository. No client footage, recordings, artwork, or third-party media are bundled.
