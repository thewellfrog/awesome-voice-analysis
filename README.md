# Awesome Voice Analysis [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of free voice and pitch analyzers, speech acoustics software, open-source audio libraries, public speech datasets, vocal health references and spoken-delivery practice tools.

Measuring a speaking voice takes different tools depending on what you want to know: a quick browser pitch check in hertz, Praat spectrograms and formants for phonetics research, Python or JavaScript libraries for extracting fundamental frequency (F0) and prosody in code, or live microphone drills to see whether your delivery holds steady under pressure. This list brings together verified browser tools, desktop acoustics software, open-source libraries, speech corpora, reference courses and practice tools.

Acoustic metrics describe physical properties of a recording (pitch in Hz, semitone range, cadence, jitter, shimmer, formants). Nothing on this list diagnoses or treats a voice disorder; if you have persistent hoarseness, vocal pain or sudden voice changes, consult an ENT specialist or speech-language pathologist.

## Contents

- [Browser Voice and Pitch Analyzers](#browser-voice-and-pitch-analyzers)
- [Desktop Speech Acoustics Software](#desktop-speech-acoustics-software)
- [Pitch Detection and Acoustic Feature Libraries](#pitch-detection-and-acoustic-feature-libraries)
- [Speech Toolkits, Alignment and Cleanup](#speech-toolkits-alignment-and-cleanup)
- [Spoken Delivery and Conversation Practice](#spoken-delivery-and-conversation-practice)
- [Open Speech and Voice Datasets](#open-speech-and-voice-datasets)
- [Reference Literature, Courses and Vocal Health](#reference-literature-courses-and-vocal-health)
- [Communities](#communities)

---

## Browser Voice and Pitch Analyzers

Web tools that measure speaking pitch, frequency spectra or vocal baselines directly from your microphone.

- [ShortConvos Voice Pitch Analyzer](https://shortconvos.com/voice-pitch-analyzer) - Real-time browser speaking pitch monitor showing live frequency in Hz, musical note and expressive semitone range, paired with a free 15-second baseline check.
- [ShortConvos Voice Analyzer](https://shortconvos.com/voice-analyzer) - Free 15-second vocal profile returning median F0 (Hz), semitone pitch range, syllable cadence, perceived vocal maturity cue, four delivery sub-scores ([Rate My Voice](https://shortconvos.com/rate-my-voice)) and published adult pitch-norm comparison ([Deep Voice Test](https://shortconvos.com/deep-voice-test)). Baseline and one live conversation round are free; paid pass unlocks all scenarios.
- [Pitch-Detector.com](https://pitch-detector.com/) - Free real-time browser pitch detector that plots speaking and singing frequency in Hz over time.
- [Tonal.fm Vocal Pitch Monitor](https://www.tonal.fm/vocal-pitch-monitor) - Browser pitch monitor displaying the live note, cents deviation and a scrolling pitch trace from your microphone.
- [Notevibes Vocal Pitch Monitor](https://notevibes.com/vocal-pitch-monitor) - Online voice pitch analyzer with live frequency readout and range summary for speaking and singing.
- [Fiume](https://fiume.app/) - Browser vocal pitch monitor, tuner and contour visualizer for tracking intonation stability and vibrato.
- [Singing Carrots Pitch Test](https://singingcarrots.com/pitch-test) - Interactive browser pitch-matching test that checks vocal pitch accuracy against target notes. Free test; paid plans add full vocal courses.
- [Chrome Music Lab: Spectrogram](https://musiclab.chromeexperiments.com/Spectrogram/) - Interactive browser spectrogram that visualizes live microphone harmonics and overtones in real time.
- [Academo Spectrum Analyzer](https://academo.org/demos/spectrum-analyzer/) - Free browser frequency spectrum and spectrogram analyzer using the Web Audio API.

## Desktop Speech Acoustics Software

Installed applications for spectrograms, formant measurement, pitch contours and phonetic annotation.

- [Praat](https://www.fon.hum.uva.nl/praat/) - Standard free, open-source phonetics software by Paul Boersma and David Weenink for pitch (F0), formants, jitter, shimmer, HNR, spectrograms and TextGrid annotation. Source on [GitHub](https://github.com/praat/praat.github.io).
- [Sonic Visualiser](https://www.sonicvisualiser.org/) - Free, open-source desktop application (C++, GPL-2.0) for viewing waveforms, spectrograms and Vamp audio analysis plugins. Source on [GitHub](https://github.com/sonic-visualiser/sonic-visualiser).
- [Audacity](https://www.audacityteam.org/) - Cross-platform open-source audio recorder and editor with built-in spectrogram view and frequency spectrum plotting. Source on [GitHub](https://github.com/audacity/audacity).
- [VoceVista](https://www.vocevista.com/en/) - Real-time acoustic spectrogram and electroglottograph software built for singers, voice teachers and speech researchers. Commercial software with a free trial.

## Pitch Detection and Acoustic Feature Libraries

Open-source code libraries for extracting fundamental frequency (F0), formants, prosody and spectral features.

- [Parselmouth](https://github.com/YannickJadoul/Parselmouth) - Python library (GPL-3.0) exposing Praat's internal C/C++ algorithms directly from Python without shelling out to Praat scripts.
- [openSMILE](https://github.com/audeering/opensmile) - C++ and Python toolkit for extracting standard acoustic and prosodic feature sets such as eGeMAPS and ComParE.
- [librosa](https://github.com/librosa/librosa) - Python audio analysis library (ISC) with YIN and pYIN fundamental frequency tracking, MFCCs, spectral features and onset detection.
- [CREPE](https://github.com/marl/crepe) - Pre-trained deep convolutional pitch tracker in Python (MIT), with a PyTorch port in [torchcrepe](https://github.com/maxrmorrison/torchcrepe) (MIT).
- [PyWorld](https://github.com/JeremyCCHsu/Python-Wrapper-for-World-Vocoder) - Python/Cython wrapper (MIT) around the WORLD vocoder for high-accuracy F0, spectral envelope and aperiodicity estimation.
- [aubio](https://github.com/aubio/aubio) - C and Python library (GPL-3.0) for real-time pitch tracking, onset detection and tempo estimation.
- [Essentia](https://github.com/MTG/essentia) - C++ and Python library (AGPL-3.0) for audio and speech spectral, pitch and tonal feature extraction.
- [DisVoice](https://github.com/jcvasquezc/DisVoice) - Python framework (MIT) for extracting phonation, articulation, prosody and phonological features from speech recordings.
- [pysptk](https://github.com/r9y9/pysptk) - Python wrapper for the Speech Signal Processing Toolkit (SPTK), including SWIPE and RAPT pitch extraction and cepstral analysis.
- [spafe](https://github.com/SuperKogito/spafe) - Python library (BSD-3-Clause) implementing MFCC, LFCC, LPC, PLP and related speech feature extractors.
- [praatIO](https://github.com/timmahrt/praatIO) - Python library (MIT) for reading, modifying and writing Praat TextGrid, PitchTier and DurationTier files.
- [Pitchy](https://github.com/ianprime0509/pitchy) - Lightweight JavaScript/TypeScript pitch detector (0BSD) using the McLeod Pitch Method, running in browsers and Node.js.
- [PitchDetect](https://github.com/cwilso/PitchDetect) - Reference JavaScript implementation (MIT) of Web Audio API autocorrelation pitch detection.

## Speech Toolkits, Alignment and Cleanup

Open-source tools for voice activity detection, diarization, forced alignment, word timestamps and denoising before acoustic measurement.

- [SpeechBrain](https://github.com/speechbrain/speechbrain) - PyTorch speech toolkit (Python, Apache-2.0) covering speaker verification, emotion recognition, enhancement and ASR.
- [pyannote.audio](https://github.com/pyannote/pyannote-audio) - Python toolkit (MIT) for speaker diarization, voice activity detection and overlapped speech detection.
- [Silero VAD](https://github.com/snakers4/silero-vad) - Fast, pre-trained voice activity detector (Python, MIT) useful for isolating voiced speech segments before measuring F0 or cadence.
- [Montreal Forced Aligner](https://github.com/MontrealCorpusTools/Montreal-Forced-Aligner) - Command-line tool (Python, MIT) that aligns audio recordings to transcripts at the word and phoneme level in Praat TextGrid format.
- [WhisperX](https://github.com/m-bain/whisperX) - Python library (BSD-2-Clause) adding word-level timestamps and speaker diarization on top of Whisper transcription.
- [faster-whisper](https://github.com/SYSTRAN/faster-whisper) - CTranslate2 reimplementation of Whisper (Python, MIT) for fast local speech transcription.
- [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) - Cross-platform speech runtime (C++/Python/JavaScript, Apache-2.0) supporting offline VAD, ASR, speaker identification and enhancement.
- [DeepFilterNet](https://github.com/Rikorose/DeepFilterNet) - Low-latency speech noise suppression framework (Rust/Python) for cleaning microphone audio.
- [Demucs](https://github.com/facebookresearch/demucs) - PyTorch source-separation model (Python, MIT) for isolating speech or vocals from background audio.
- [SoundFile](https://github.com/bastibe/python-soundfile) - Python wrapper (BSD-3-Clause) around libsndfile for reading and writing lossless WAV and FLAC speech recordings.

## Spoken Delivery and Conversation Practice

Tools, drills and structured practice for applying vocal control, pacing and composure in real conversations and presentations.

- [ShortConvos](https://shortconvos.com/) - Practice unscripted 60-second live microphone conversations across everyday pushback, awkward "no"s ([Rejection Therapy](https://shortconvos.com/rejection-therapy)), salary asks and negotiation scenarios, plotting calm-vs-pressure pitch drift in semitones. Free 15-second voice baseline and one 60-second round; paid pass unlocks all 16 scenarios.
- [Toastmasters Public Speaking Tips](https://www.toastmasters.org/resources/public-speaking-tips) - Free practical guides on vocal variety, pacing, pausing and overcoming stage fright from Toastmasters International.
- [100 Days of Rejection](https://www.rejectiontherapy.com/100-days-of-rejection-therapy) - Jia Jiang's archive of everyday rejection-therapy asks for building conversational nerve after hearing a blunt no.
- [Yoodli](https://yoodli.ai/) - AI speech and roleplay practice platform tracking filler words, pacing and conciseness. Free tier available; paid plans for teams and unlimited practice.
- [Orai](https://orai.com/) - Mobile speech coaching app measuring pacing, filler words and vocal energy across short drills. Commercial app with a free trial.
- [Speeko](https://www.speeko.co/) - Speaking practice app analyzing pace, pitch inflection, pauses and filler words. Commercial app with a free trial.
- [awesome-speaking](https://github.com/matteofigus/awesome-speaking) - Curated GitHub list of public speaking talks, guides and conference-speaking resources.

## Open Speech and Voice Datasets

Public corpora used to benchmark pitch trackers, voice baselines, speaker models and emotional prosody.

- [Mozilla Common Voice](https://commonvoice.mozilla.org/) - Open, crowdsourced multilingual speech corpus under CC0 with demographic metadata where contributed.
- [LibriSpeech](https://www.openslr.org/12) - Roughly 1,000 hours of read English audiobooks (16 kHz) with clean and noisy splits, widely used as a speech benchmark.
- [CSTR VCTK Corpus](https://datashare.ed.ac.uk/items/30e7453c-9ea8-48b4-8e18-f96d0dc62928) - Studio-quality multi-speaker English corpus from 110 speakers with varied accents, published by the University of Edinburgh.
- [VoxCeleb](https://www.robots.ox.ac.uk/~vgg/data/voxceleb/) - Large-scale audio-visual speaker recognition datasets from Oxford's Visual Geometry Group.
- [CREMA-D](https://github.com/CheyneyComputerScience/CREMA-D) - Crowd-sourced emotional multimodal dataset of 7,442 spoken clips from 91 actors across six emotions and four intensity levels.
- [CMU Pronouncing Dictionary](https://github.com/cmusphinx/cmudict) - Open-source North American English pronunciation dictionary mapping over 134,000 words to phonemes and lexical stress.
- [Conversational Pitch Norms](https://github.com/TaroSchenker/conversational-pitch-norms) - CC BY 4.0 JSON and CSV tables of adult conversational F0 bands, vocal-register intervals, speaking-rate benchmarks (WPM and syllables per second) and Web Audio pitch-tracking constants, each sourced to a DOI or ISBN, from [ShortConvos](https://shortconvos.com/methodology).

## Reference Literature, Courses and Vocal Health

Open textbooks, acoustic speech norms and authoritative clinical references.

- [Praat Introductory Manual](https://www.fon.hum.uva.nl/praat/manual/Intro.html) - Official walkthrough of spectrograms, pitch analysis, formants, intensity and voice reports in Praat.
- [Speech and Language Processing (3rd ed.)](https://web.stanford.edu/~jurafsky/slp3/) - Free online textbook by Dan Jurafsky and James H. Martin covering phonetics, speech acoustics and modern speech processing.
- [MIT OCW 24.915: Linguistic Phonetics](https://ocw.mit.edu/courses/24-915-linguistic-phonetics-fall-2015/) - Open MIT course materials on acoustic phonetics, source-filter theory, formants and pitch.
- [Simpson (2009): Phonetic differences between male and female speech](https://doi.org/10.1111/j.1749-818x.2009.00125.x) - Peer-reviewed survey in *Language and Linguistics Compass* on acoustic differences in fundamental frequency and vocal-tract resonance across speakers.
- [International Phonetic Alphabet (IPA) Chart](https://www.internationalphoneticassociation.org/content/ipa-chart) - Official phonetic symbol charts from the International Phonetic Association.
- [Wikipedia: Formant](https://en.wikipedia.org/wiki/Formant) - Accessible primer on vocal-tract resonances (F1, F2, F3) and how they shape vowel quality and vocal timbre.
- [NIDCD: Taking Care of Your Voice](https://www.nidcd.nih.gov/health/taking-care-your-voice) - US National Institute on Deafness and Other Communication Disorders guide to vocal fold health and hydration.
- [ASHA Practice Portal: Voice Disorders](https://www.asha.org/practice-portal/clinical-topics/voice-disorders/) - American Speech-Language-Hearing Association clinical reference on acoustic and perceptual voice assessment.

## Communities

Places to ask acoustics questions, troubleshoot Praat scripts or practice speaking live.

- [Praat Users Group](https://groups.io/g/Praat-Users-List) - Active mailing list and archive for Praat scripting, pitch-floor settings and speech acoustics troubleshooting.
- [Toastmasters Club Finder](https://www.toastmasters.org/find-a-club) - Directory of local and online public speaking clubs; most clubs welcome guests to visit for free before joining.

## Contributing

Contributions welcome. Read [contributing.md](contributing.md) before opening a pull request.

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related or neighboring rights to this work.
