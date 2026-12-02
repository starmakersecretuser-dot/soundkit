# OpenTrack

A dependency-free browser recording and mixing studio for personal/noncommercial development. Audio stays on the device. No paid services, AI models, or accounts required.

## Usage
Open https://starmakersecretuser-dot.github.io/soundkit/ once deployed, preferably in desktop Chrome or Edge. Import audio or allow microphone access to record. Use headphones for raw mic monitoring to avoid feedback. Select a clip to edit effects, trim, split or move it. Export WAV or save a JSON project containing audio data.

## Current scope
Multitrack playback and microphone recording, raw input monitoring, draggable clip timeline, waveforms, trimming, splitting, volume, pan, mute/solo, metronome, three-band EQ, high-pass filtering, compressor, convolution reverb, feedback delay, saturation, vocal preset, offline WAV mix rendering, project file save/load.

## Limitations
Initial implementation; browser and audio quality testing pending. One clip per lane; split creates another lane. No automatic latency compensation, AutoPitch, full denoising, MIDI, mastering, undo, or MP3 export yet. Mic monitoring is raw rather than FX-processed. Recording timing may require manual adjustment. Large projects may consume significant memory. Export can clip when tracks sum above full scale.

## Source
index.html is self-contained. The GitHub Pages workflow is retained from the prior project. Prior Soundkit versions remain in Git history.
