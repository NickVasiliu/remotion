---
name: edit-video
description: Edit videos through Remotion — compose scenes, add transitions, overlays, audio, captions, and render the final output.
---

# Editing Videos with Remotion

This skill guides the process of creating and editing video compositions in Remotion. Remotion renders videos as React components — every visual element is a React component driven by `useCurrentFrame()`.

## Prerequisites

Ensure the project has the necessary dependencies. Install any that are missing:

```bash
bunx remotion add @remotion/media        # Video and audio components
bunx remotion add @remotion/transitions   # Scene transitions (fade, slide, wipe)
bunx remotion add @remotion/captions      # Subtitles and captions
bunx remotion add @remotion/google-fonts  # Google Fonts
bunx remotion add @remotion/layout-utils  # Text measurement and fitting
```

Only install what the video actually needs. `@remotion/media` is almost always required.

## Critical Rules

1. **All animations MUST use `useCurrentFrame()`** — CSS transitions, CSS animations, and Tailwind animation classes are forbidden. They do not render correctly.
2. **Always use `<Img>` from `remotion`** for images, never `<img>`.
3. **Always use `<Video>` and `<Audio>` from `@remotion/media`**, never native HTML elements.
4. **Express timing in seconds** by multiplying with `fps` from `useVideoConfig()`.
5. **Always premount `<Sequence>` components** using `premountFor={1 * fps}` for smooth playback.
6. **Use `staticFile()`** for assets in the `public/` folder.

## Step 1: Define the Composition

Register the video in `src/Root.tsx` (or the project's root file). Each renderable video is a `<Composition>`.

```tsx
import { Composition } from 'remotion';
import { MyVideo } from './MyVideo';

export const RemotionRoot = () => {
  return (
    <Composition
      id="MyVideo"
      component={MyVideo}
      durationInFrames={300}
      fps={30}
      width={1920}
      height={1080}
      defaultProps={{
        title: 'My Video',
      }}
    />
  );
};
```

For dynamic duration based on media files, use `calculateMetadata`:

```tsx
import { CalculateMetadataFunction } from 'remotion';
import { getVideoDuration } from './get-video-duration';

const calculateMetadata: CalculateMetadataFunction<Props> = async ({ props }) => {
  const duration = await getVideoDuration(props.videoSrc);
  return {
    durationInFrames: Math.ceil(duration * 30),
  };
};
```

See `packages/skills/skills/remotion/rules/compositions.md` and `packages/skills/skills/remotion/rules/calculate-metadata.md` for full details.

## Step 2: Build Scenes

Each scene is a React component. Use `AbsoluteFill` as the root layout.

```tsx
import { AbsoluteFill, useCurrentFrame, useVideoConfig, interpolate } from 'remotion';

export const IntroScene: React.FC = () => {
  const frame = useCurrentFrame();
  const { fps } = useVideoConfig();

  const opacity = interpolate(frame, [0, 1 * fps], [0, 1], {
    extrapolateRight: 'clamp',
  });

  return (
    <AbsoluteFill style={{ backgroundColor: '#000', opacity }}>
      <h1 style={{ color: 'white', fontSize: 80 }}>Welcome</h1>
    </AbsoluteFill>
  );
};
```

### Animations

Use `interpolate()` for linear/eased motion and `spring()` for physics-based motion:

```tsx
import { spring, interpolate, useCurrentFrame, useVideoConfig } from 'remotion';

const frame = useCurrentFrame();
const { fps } = useVideoConfig();

// Spring entrance (recommended for most UI animations)
const scale = spring({ frame, fps, config: { damping: 200 } });

// Linear fade
const opacity = interpolate(frame, [0, 1 * fps], [0, 1], {
  extrapolateRight: 'clamp',
});

// Spring with bounce
const bounceScale = spring({ frame, fps, config: { damping: 8 } });
```

See `packages/skills/skills/remotion/rules/animations.md` and `packages/skills/skills/remotion/rules/timing.md`.

## Step 3: Sequence the Scenes

### Simple sequencing with `<Sequence>`

```tsx
import { AbsoluteFill, Sequence, useVideoConfig } from 'remotion';

export const MyVideo: React.FC = () => {
  const { fps } = useVideoConfig();

  return (
    <AbsoluteFill>
      <Sequence from={0} durationInFrames={3 * fps} premountFor={1 * fps}>
        <IntroScene />
      </Sequence>
      <Sequence from={3 * fps} durationInFrames={4 * fps} premountFor={1 * fps}>
        <MainScene />
      </Sequence>
      <Sequence from={7 * fps} durationInFrames={3 * fps} premountFor={1 * fps}>
        <OutroScene />
      </Sequence>
    </AbsoluteFill>
  );
};
```

### Back-to-back scenes with `<Series>`

```tsx
import { Series } from 'remotion';

<Series>
  <Series.Sequence durationInFrames={3 * fps}>
    <IntroScene />
  </Series.Sequence>
  <Series.Sequence durationInFrames={4 * fps}>
    <MainScene />
  </Series.Sequence>
  <Series.Sequence durationInFrames={3 * fps}>
    <OutroScene />
  </Series.Sequence>
</Series>
```

See `packages/skills/skills/remotion/rules/sequencing.md`.

## Step 4: Add Transitions

Use `<TransitionSeries>` for crossfade, slide, wipe, or flip between scenes. Transitions **shorten** the total duration because both scenes play simultaneously during the transition.

```tsx
import { TransitionSeries, linearTiming } from '@remotion/transitions';
import { fade } from '@remotion/transitions/fade';
import { slide } from '@remotion/transitions/slide';

<TransitionSeries>
  <TransitionSeries.Sequence durationInFrames={3 * fps}>
    <IntroScene />
  </TransitionSeries.Sequence>
  <TransitionSeries.Transition
    presentation={fade()}
    timing={linearTiming({ durationInFrames: 15 })}
  />
  <TransitionSeries.Sequence durationInFrames={4 * fps}>
    <MainScene />
  </TransitionSeries.Sequence>
  <TransitionSeries.Transition
    presentation={slide({ direction: 'from-right' })}
    timing={linearTiming({ durationInFrames: 20 })}
  />
  <TransitionSeries.Sequence durationInFrames={3 * fps}>
    <OutroScene />
  </TransitionSeries.Sequence>
</TransitionSeries>
```

Available transitions: `fade`, `slide`, `wipe`, `flip`, `clockWipe`.

Slide directions: `"from-left"`, `"from-right"`, `"from-top"`, `"from-bottom"`.

**Duration calculation**: Total = sum of sequence durations minus sum of transition durations.

See `packages/skills/skills/remotion/rules/transitions.md`.

## Step 5: Add Media

### Embedding video clips

```tsx
import { Video } from '@remotion/media';
import { staticFile, Sequence, useVideoConfig } from 'remotion';

const { fps } = useVideoConfig();

// Basic video
<Video src={staticFile('clip.mp4')} />

// Trimmed video (skip first 2s, end at 10s mark)
<Video src={staticFile('clip.mp4')} trimBefore={2 * fps} trimAfter={10 * fps} />

// Video with adjusted speed and volume
<Video src={staticFile('clip.mp4')} playbackRate={1.5} volume={0.8} />

// Delayed video
<Sequence from={2 * fps}>
  <Video src={staticFile('clip.mp4')} />
</Sequence>
```

### Embedding images

```tsx
import { Img, staticFile } from 'remotion';

<Img src={staticFile('photo.png')} style={{ width: 500, objectFit: 'cover' }} />
```

See `packages/skills/skills/remotion/rules/videos.md` and `packages/skills/skills/remotion/rules/images.md`.

## Step 6: Add Audio

```tsx
import { Audio } from '@remotion/media';
import { staticFile, Sequence, useVideoConfig, interpolate } from 'remotion';

const { fps } = useVideoConfig();

// Background music at 30% volume
<Audio src={staticFile('music.mp3')} volume={0.3} />

// Sound effect delayed by 2 seconds
<Sequence from={2 * fps}>
  <Audio src={staticFile('sfx.mp3')} />
</Sequence>

// Fade-in audio
<Audio
  src={staticFile('music.mp3')}
  volume={(f) => interpolate(f, [0, 1 * fps], [0, 0.5], { extrapolateRight: 'clamp' })}
/>

// Looping background music
<Audio src={staticFile('music.mp3')} loop volume={0.3} />
```

See `packages/skills/skills/remotion/rules/audio.md`.

## Step 7: Add Text Overlays and Fonts

### Loading fonts

```tsx
import { loadFont } from '@remotion/google-fonts/Roboto';

const { fontFamily } = loadFont('normal', {
  weights: ['400', '700'],
  subsets: ['latin'],
});
```

### Text with animation

```tsx
import { AbsoluteFill, useCurrentFrame, useVideoConfig, spring } from 'remotion';

const TitleOverlay: React.FC<{ text: string }> = ({ text }) => {
  const frame = useCurrentFrame();
  const { fps } = useVideoConfig();

  const scale = spring({ frame, fps, config: { damping: 200 } });

  return (
    <AbsoluteFill style={{ justifyContent: 'center', alignItems: 'center' }}>
      <h1
        style={{
          fontFamily,
          fontSize: 80,
          color: 'white',
          transform: `scale(${scale})`,
          textShadow: '0 4px 20px rgba(0,0,0,0.5)',
        }}
      >
        {text}
      </h1>
    </AbsoluteFill>
  );
};
```

See `packages/skills/skills/remotion/rules/fonts.md` and `packages/skills/skills/remotion/rules/text-animations.md`.

## Step 8: Add Captions (Optional)

For TikTok-style captions with word highlighting:

```tsx
import { createTikTokStyleCaptions } from '@remotion/captions';
import type { Caption, TikTokPage } from '@remotion/captions';

// Group captions into pages
const { pages } = createTikTokStyleCaptions({
  captions,
  combineTokensWithinMilliseconds: 1200,
});

// Render each page in a Sequence
{pages.map((page, index) => {
  const nextPage = pages[index + 1] ?? null;
  const startFrame = (page.startMs / 1000) * fps;
  const endFrame = Math.min(
    nextPage ? (nextPage.startMs / 1000) * fps : Infinity,
    startFrame + (1200 / 1000) * fps,
  );
  return (
    <Sequence key={index} from={startFrame} durationInFrames={endFrame - startFrame}>
      <CaptionPage page={page} />
    </Sequence>
  );
})}
```

See `packages/skills/skills/remotion/rules/display-captions.md` and `packages/skills/skills/remotion/rules/transcribe-captions.md`.

## Step 9: Preview and Render

### Preview in Remotion Studio

```bash
bunx remotion studio
```

### Render the final video

```bash
# Standard MP4 render
bunx remotion render MyVideo out.mp4

# With verbose logging
bunx remotion render MyVideo --log=verbose

# Transparent ProRes (for importing into editing software)
bunx remotion render --image-format=png --pixel-format=yuva444p10le --codec=prores --prores-profile=4444 MyVideo out.mov

# Transparent WebM (for web playback)
bunx remotion render --image-format=png --pixel-format=yuva420p --codec=vp9 MyVideo out.webm
```

## Step 10: Trimming with FFmpeg

For destructive trimming or audio extraction, use the bundled FFmpeg:

```bash
# Trim video (re-encodes for frame accuracy)
bunx remotion ffmpeg -ss 00:00:05 -i public/input.mp4 -to 00:00:10 -c:v libx264 -c:a aac public/output.mp4

# Extract audio
bunx remotion ffmpeg -i public/video.mp4 public/audio.mp3
```

Prefer non-destructive `trimBefore`/`trimAfter` on `<Video>` when possible.

See `packages/skills/skills/remotion/rules/ffmpeg.md`.

## Common Patterns

### Getting video/audio duration with Mediabunny

```tsx
import { Input, ALL_FORMATS, UrlSource } from 'mediabunny';

export const getVideoDuration = async (src: string) => {
  const input = new Input({
    formats: ALL_FORMATS,
    source: new UrlSource(src, { getRetryDelay: () => null }),
  });
  return input.computeDuration();
};
```

### Entrance + exit animation

```tsx
const frame = useCurrentFrame();
const { fps, durationInFrames } = useVideoConfig();

const enter = spring({ frame, fps, config: { damping: 200 } });
const exit = spring({
  frame,
  fps,
  delay: durationInFrames - 1 * fps,
  durationInFrames: 1 * fps,
});
const scale = enter - exit;
```

### Nesting a composition inside another

```tsx
<AbsoluteFill>
  <Sequence width={1280} height={720}>
    <InnerComposition />
  </Sequence>
</AbsoluteFill>
```

## File Structure

A typical Remotion video project:

```
my-video/
├── public/              # Static assets (videos, images, audio, fonts)
│   ├── clips/
│   ├── music/
│   └── fonts/
├── src/
│   ├── Root.tsx         # Composition definitions
│   ├── MyVideo.tsx      # Main video component
│   ├── scenes/          # Individual scene components
│   ├── components/      # Reusable elements (titles, lower thirds)
│   └── utils/           # Helper functions (get-video-duration, etc.)
├── package.json
└── remotion.config.ts   # CLI defaults
```

## Reference

For domain-specific details, consult the rules in `packages/skills/skills/remotion/rules/`:

| Topic | Rule File |
|-------|-----------|
| Animations | `animations.md`, `timing.md` |
| Audio | `audio.md`, `audio-visualization.md` |
| Captions | `display-captions.md`, `transcribe-captions.md`, `import-srt-captions.md` |
| Charts | `charts.md` |
| Compositions | `compositions.md`, `calculate-metadata.md` |
| Fonts | `fonts.md` |
| GIFs | `gifs.md` |
| Images | `images.md` |
| Lottie | `lottie.md` |
| Maps | `maps.md` |
| Parameters | `parameters.md` |
| Sequencing | `sequencing.md`, `trimming.md` |
| Text | `text-animations.md`, `measuring-text.md` |
| 3D | `3d.md` |
| Transitions | `transitions.md`, `light-leaks.md` |
| Transparent | `transparent-videos.md` |
| Videos | `videos.md`, `get-video-duration.md`, `get-video-dimensions.md` |
| Voiceover | `voiceover.md` |
| FFmpeg | `ffmpeg.md` |
