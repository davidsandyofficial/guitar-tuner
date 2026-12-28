# Guitar Tuner

**[▶ Try it live: https://sandymusiclab.com/tools/guitar-tuner/](https://sandymusiclab.com/tools/guitar-tuner/)**

[![License](https://img.shields.io/github/license/davidsandyofficial/guitar-tuner)](LICENSE) [![Live demo](https://img.shields.io/badge/demo-try%20live-brightgreen)](https://sandymusiclab.com/tools/guitar-tuner/)

Part of [Sandy Music Lab](https://sandymusiclab.com/).

A free, open-source microphone tuner for guitar, bass, ukulele and more. One HTML file, no build step, and no audio ever leaves your device.

**Live version: [https://sandymusiclab.com/tools/guitar-tuner/](https://sandymusiclab.com/tools/guitar-tuner/)**
**Try it on GitHub Pages: [davidsandyofficial.github.io/guitar-tuner](https://davidsandyofficial.github.io/guitar-tuner/)**

![Guitar Tuner screenshot](screenshot.png)

## Features

- Pitch detection with the YIN method, with sub-sample interpolation and an octave-error guard
- Needle gauge, note name, frequency in Hz and cents off, plus a six-second pitch history
- Auto-detect the string, or tap a tuning peg to lock a string and hear its note
- Guitar (6 and 7 string), bass (4 and 5 string), ukulele, violin, viola, cello, mandolin, banjo and chromatic mode
- Standard tuning plus drop, open and half-step-down tunings
- Adjustable reference pitch (A4 from 432 to 446 Hz) and mic sensitivity
- Private: the microphone starts only after you tap Start, and audio is analysed in the browser and never recorded or sent anywhere

## How to use

1. Open `index.html` over `https://` or `localhost` (browsers only allow microphone access on secure pages). GitHub Pages works.
2. Tap **Start tuner** and allow the microphone.
3. Play one open string. Turn the peg until the needle sits in the green zone.
4. Pick another instrument or tuning from the chips under the gauge.

## Run it yourself

It is one static file with no dependencies, no build step and no server code.

```bash
git clone https://github.com/davidsandyofficial/guitar-tuner.git
cd guitar-tuner
python3 -m http.server 8000   # then open http://localhost:8000
```

Or just open `index.html`. Copy the file onto any static host, such as GitHub Pages, Netlify or your own server.

## How it works

Pitch detection is the YIN algorithm (de Cheveigné and Kawahara) with parabolic interpolation, running on audio from `getUserMedia` and the Web Audio API. Nothing is uploaded.

## Embed it on your site

You can embed the live version in an iframe. It is free, with no sign-up:

```html
<iframe src="https://sandymusiclab.com/tools/guitar-tuner/?embed=1" width="100%" height="640" style="border:0" loading="lazy" title="Guitar Tuner"></iframe>
<p><a href="https://sandymusiclab.com/tools/guitar-tuner/">Guitar Tuner</a> by Sandy Music Lab</p>
```

## Contributing

Bug reports and pull requests are welcome. Please open an issue first for bigger changes.

## Attribution & Embedding

If you host, fork, or embed this tool, please keep the visible attribution link to the original live page on my site. When you embed it in an iframe, add this credit below the iframe:

```html
<p><a href="https://sandymusiclab.com/tools/guitar-tuner/">Guitar Tuner</a> by David Sandy, originally published on <a href="https://sandymusiclab.com/">sandymusiclab.com</a>.</p>
```

## License

MIT. See [LICENSE](LICENSE). If you use it on a public page, a credit link is appreciated.

---

Made by [Sandy Music Lab](https://sandymusiclab.com). More free tools for guitarists and musicians: [sandymusiclab.com/tools](https://sandymusiclab.com/tools/).

## More from David Sandy

- [Sandy Music Lab](https://sandymusiclab.com/): guitar lessons, music resources and free tools
- [David Sandy Official](https://davidsandyofficial.com/): free browser games and business tools
