# Tegridy MIDI Dataset

## Ultimate Multi-Instrumental MIDI Dataset for MIR and Music AI purposes

<img width="1024" height="1024" alt="Tegridy-MIDI-Dataset-Artwork (6)" src="https://github.com/user-attachments/assets/3b2bbb4e-227d-4315-af35-8c7694973625" />

***

## Please CC BY-NC-SA

***

# Install:

```
!git clone --depth 1 https://github.com/asigalov61/Tegridy-MIDI-Dataset
```

***

# MCP Sever

[![MCP Server](https://img.shields.io/badge/MCP-Tegridy%20MIDI-8A2BE2?style=for-the-badge&logo=modelcontextprotocol&logoColor=white)](https://sepolia.fangorn.network/apps/tegridy-midi-sepolia/mcp)
[![Protocol](https://img.shields.io/badge/Protocol-MCP-007ACC?style=for-the-badge)](https://modelcontextprotocol.io/)
[![User Manual](https://img.shields.io/badge/User-Guide-627EEA?style=for-the-badge&logo=ethereum&logoColor=white)](https://github.com/asigalov61/Tegridy-MIDI-Dataset/blob/master/MCP.md)

***

# Abstract

> The Tegridy MIDI Dataset is a comprehensive, multi-instrumental symbolic music resource specifically designed for Music Information Retrieval (MIR) and the development of Music AI models. This repository provides a curated collection of high-quality MIDI files alongside a meticulously assembled ecosystem of external datasets, software tools, and AI applications. The core dataset offerings include original, normalized MIDI collections such as the *Tegridy MIDI Dataset*, *Tegridy Piano*, *Tegridy Piano-Violin*, and *Tegridy Children Songs*, among others, all released under the CC BY-NC-SA license. Beyond its own data, the project functions as a central hub, cataloging and linking to a vast array of essential external resources. These include massive, processed corpora like **Discover** (over 6.74 million MIDI files) and **Godzilla** (over 5.8 million MIDI files), specialized research datasets such as **MAESTRO**, **GiantMIDI**, and **Groove**, and numerous thematic collections. The repository also integrates must-have software (e.g., FluidSynth, MIDI editors), soundfonts for audio rendering, and a wide range of online and Colab-based AI tools for tasks including audio-to-MIDI transcription, MIDI captioning, generation, mixing, and humanization. By providing this unified platform—combining original data, external references, and practical tooling—the Tegridy MIDI Dataset aims to lower the barrier to entry and accelerate research in symbolic music processing, multi-instrumental music generation, and multimodal music understanding.

***

<div align="center">

  <h3>♫ Project Los Angeles Anthology ♫</h3>

  <i>Where human creativity meets artificial intelligence.</i>
  &nbsp; • &nbsp;
  <a href="https://asigalov61.github.io/Project-Los-Angeles-Anthology/">
    <img src="https://img.shields.io/badge/Discover_the_Music-6A5ACD?style=flat-square&logo=github&logoColor=white" alt="Discover the Music" align="center">
  </a>

  <p>
    <b>Project Los Angeles · Tegridy Code</b>
    &nbsp; | &nbsp;
    <i>Code with Integrity. Build for Humanity.</i>
  </p>

</div>

***

<summary><h1>Must-have MIDI dataset</h1></summary>

This list contains a wide variety of MIDI datasets, from massive, processed corpora designed for machine learning to smaller, thematic collections for specific research or hobbies. The descriptions below are based on the content of each provided link. You'll notice a few different "types" of datasets:

<details>

* **Massive, Curated Datasets (e.g., Discover, Godzilla, Meta):** These are enormous collections (often millions of files) that have been aggregated, de-duplicated, normalized, and enriched with extensive metadata and pre-computed features. They are typically designed for large-scale Music Information Retrieval (MIR) and training symbolic music AI models, and often come with their own tooling for search and analysis.
* **Specialized Research Datasets (e.g., MAESTRO, GiantMIDI, POP909):** These are smaller, high-quality datasets created for specific research tasks. They often feature precise alignments (e.g., note to performed audio), expert annotations (e.g., emotion, structure), or a focus on a particular genre or instrumentation.
* **Thematic Collections & Archives (e.g., Touhou MIDI Collection, wild-west-midi-2, classical-music-midi):** These are generally smaller, community-driven collections focused on a specific genre, game, or artist. They are often shared on GitHub or Hugging Face and are valuable for fans, hobbyists, and specific analytical tasks.

## [Discover](https://huggingface.co/datasets/projectlosangeles/Discover-MIDI-Dataset)
A massive, production-ready dataset containing **over 6.74 million unique, de-duplicated, and normalized MIDI files**. It is specifically built for large-scale Music Information Retrieval (MIR), music discovery, and symbolic music AI. The dataset includes rich, precomputed metadata (features counts, genre labels, artist/title IDs) and a custom **GPU-accelerated search engine** for rapid similarity searches and filtering across the entire collection. It also comes with supplemental code for tasks like loop extraction.

## [Godzilla](https://huggingface.co/datasets/projectlosangeles/Godzilla-MIDI-Dataset)
An enormous, comprehensive MIDI dataset with **over 5.8 million unique, de-duped, and normalized MIDIs**. Each file has been converted to a proper MIDI specification and integrity-checked. It features extensive metadata, including basic features, mono-melody information, pitches-patches counts, and **text captions** describing the music in each file. Like the Discover dataset, it includes highly optimized, GPU-accelerated search and filter code, making it suitable for large-scale MIR and AI model training.

## [Sourdough](https://huggingface.co/datasets/BreadAi/Sourdough-midi-dataset)
A MIDI dataset from BreadAi. The dataset contains 5M+ raw deduplicated MIDIs.

## [Monster](https://github.com/asigalov61/Monster-MIDI-Dataset)
A large-scale MIDI dataset repository hosted on GitHub by asigalov61 (the creator of the Los Angeles and Discover datasets). It is one of the foundational collections used in building the larger, more processed datasets. It contains a vast number of MIDI files gathered from various sources on the web.

## [GigaMIDI](https://github.com/Metacreation-Lab/GigaMIDI-Dataset)
A dataset from the Metacreation Lab at Simon Fraser University. It is a large collection of MIDI files designed to support research in music generation and MIR. The dataset is notable for its scale and its focus on providing a diverse range of multi-track, multi-instrumental music.

## [Meta](https://github.com/jeffreyjohnens/MetaMIDIDataset)
A large-scale dataset of MIDI files specifically curated for training and evaluating machine learning models for music generation. It emphasizes metadata and organization to facilitate research into meta-learning and other advanced AI techniques for music.

## [Los Angeles](https://github.com/asigalov61/Los-Angeles-MIDI-Dataset)
A foundational, comprehensive MIDI dataset by Alex Lev (asigalov61). It is a large, multi-instrumental dataset that serves as a basis for many subsequent projects (like Discover and Godzilla). It emphasizes normalization and is designed for a wide range of MIR and music AI tasks.

## [Lyrics](https://huggingface.co/datasets/asigalov61/Lyrics-MIDI-Dataset)
SOTA MIDI dataset by Alex Lev featuring ~179k original MIDI files with matched lyrics, summaries, embeddings, keywords, and chords

## [LAKH](https://colinraffel.com/projects/lmd/)
The Lakh MIDI Dataset is a well-established and widely-used collection of **over 170,000 unique MIDI files**. It is particularly famous for its alignment with the Million Song Dataset, allowing for cross-referencing of symbolic data with audio features and metadata. It's a cornerstone dataset for many MIR and generative music projects.

## [Aria](https://huggingface.co/datasets/loubb/aria-midi)
A dataset of piano MIDI files intended for symbolic music modeling. As cited in the Discover/Godzilla pages, it was presented at ICLR 2025 by Louis Bradshaw and Simon Colton. It is likely a high-quality, curated collection focused on piano music for tasks like melody generation or accompaniment.

## [PERiScoPe](https://huggingface.co/datasets/SyMuPe/PERiScoPe)
A large-scale dataset of aligned piano scores and performances collected and utilized in the paper SyMuPe: Affective and Controllable Symbolic Music Performance. The dataset combines and processes open-source collections such as (n)ASAP and ATEPP with a set of curated web-collected and transcribed MIDI performances, all aligned and cleaned to produce parallel score and performance note sequences.

## [PianoCoRe](https://huggingface.co/datasets/SyMuPe/PianoCoRe)
PianoCoRe is a large-scale piano MIDI dataset that unifies and refines major open-source piano corpora. It contains 250,046 performances of 5,625 pieces written by 483 composers, totaling 21,763 hours of performed music. PianoCoRe provides the most diverse composer- and composition-annotated piano MIDI data. The metadata includes deduplication flags, MIDI quality labels and precise note-level score-performance alignments.

## [PianoVAM](https://huggingface.co/datasets/PianoVAM/PianoVAM_v1)
A multi-modal collection of piano performances designed for research in Music Information Retrieval (MIR). The dataset features synchronized recordings of various piano pieces, providing rich data across several modalities.

## [PDMX](https://github.com/pnlong/PDMX)
A dataset that provides a large collection of **aligned polyphonic MIDI and lyrics**. This makes it particularly valuable for research in singing voice synthesis, lyrics-to-melody alignment, and other tasks that require a direct relationship between notes and text.

## [X MIDI](https://github.com/xmusic-project/XMIDI_Dataset)
A dataset from the XMusic project. Based on the repository name, it is likely designed for research into explainable or controllable music generation, potentially providing rich annotations or structural information alongside the MIDI data.

## [BEAT ICML 2026 Piano Dataset](https://huggingface.co/datasets/marisa0v0/BEAT-ICML2026-piano-dataset)
A large-scale dataset which contains 169,283 deduplicated piano scores in score-partwise MusicXML format. This is the v3 deduplicated release of the MuseScore-derived XML portion of the BEAT piano corpus. You can easily convert MusicXML scores to MIDIs with music21.

## [Annotated MIDI Songs](https://huggingface.co/datasets/projectlosangeles/Annotated-MIDI-Songs)
This dataset contains 26k+ MIDI songs with SongFormer‑generated structural segment annotations, paired with high‑quality MP3 renderings for each MIDI file. The collection spans all major music genres and styles, providing a unified, richly annotated symbolic+audio resource for Music AI, MIR, sequence modeling, and structure‑aware generative systems.

## [Bad MIDI](https://huggingface.co/datasets/projectlosangeles/badmidi)
This dataset contains 25k+ select bad MIDIs from [Discover MIDI Dataset](https://huggingface.co/datasets/projectlosangeles/Discover-MIDI-Dataset) which are very useful for MIDI classification, filtering and quality assesment.

## [Gangqinpu](https://huggingface.co/datasets/Wayne42/gangqinpu)
Fantastic aligned MIDI scores/performances dataset by [Wei Zeng](https://github.com/wei-zeng98) containing 18,786 piano score–performance pairs, covering 1,007.1 hours of source audio, with automatically transcribed performance MIDI, score MIDI, note-level alignments, and beat/downbeat annotations.

## [ATEPP](https://github.com/BetsyTang/ATEPP)
The Aligned Tracks with Expressive Performance (ATEPP) dataset. It focuses on **expressive piano performance**, providing MIDI data that captures the nuances of human playing, such as timing and velocity variations, which are often lost in quantized MIDI files.

## [GiantMIDI](https://github.com/bytedance/GiantMIDI-Piano)
A large-scale, high-quality piano MIDI dataset from ByteDance. It contains over **10,000 solo piano pieces** transcribed from audio recordings, covering a wide range of classical and other genres. It is a key resource for piano-related AI tasks.

## [midi classical music](https://huggingface.co/datasets/elizawhitfield/midi-classical-music)
A dataset focused on classical music MIDI files. It provides a collection suitable for training models on classical forms, composers, and styles.

## [Rock Piano](https://github.com/asigalov61/Rock-Piano-MIDI-Dataset)
A specialized dataset by asigalov61 focusing on piano performances in the rock genre. It's a valuable resource for studying and generating rock music from a keyboard-centric perspective.

## [MAESTRO](https://magenta.tensorflow.org/datasets/maestro)
The MAESTRO (MIDI and Audio Edited for Synchronous Tracks and Organization) dataset is a premier resource for piano research. It consists of over **200 hours of virtuosic piano performances**, captured via a Yamaha Disklavier, which provides **precisely aligned audio and MIDI data**. It is essential for tasks like automatic music transcription and performance analysis.

## [adl piano](https://github.com/lucasnfe/adl-piano-midi)
A dataset of piano MIDI files, likely sourced from the internet and organized for research. It provides a broad collection of piano music in a symbolic format.

## [MidiMus 25K](https://huggingface.co/datasets/RedCatTeam/MidiMus-25K)
This is a tiny text-to-MIDI dataset. It has 25000 samples of MIDIs, 10 scales (major, minor, natural minor, ...), 7 genres (classical, jazz, pop...), 7 rhythms, etc.

## [POP909](https://github.com/music-x-lab/POP909-Dataset)
A dataset of **909 popular songs** with professional, multi-track annotations. It includes separate tracks for melody, accompaniment, and the main vocal, as well as tempo and key annotations. It is highly valuable for research in popular music structure, arrangement, and performance.

## [POP1k7](https://zenodo.org/records/13167761)
A large-scale dataset of popular music, containing over **1,700 songs** with professionally transcribed MIDI files. It likely provides rich annotations for chords, melody, and structure, serving as a significant resource for popular music analysis.

## [PiJAMA](https://zenodo.org/records/8354955)
A dataset designed for **piano jazz solo transcription and analysis**. It provides high-quality MIDI alignments of jazz piano performances, which is crucial for research into jazz harmony, improvisation, and swing feel.

## [Nottingham](https://github.com/jukedeck/nottingham-dataset)
A classic, smaller dataset of **over 1,000 British and American folk tunes**. It is often used as a benchmark for sequence modeling and melody generation due to its simple, homophonic structure and clear melodic lines.

## [ASAP](https://github.com/fosfrancesco/asap-dataset)
The Aligned Scores and Performances (ASAP) dataset. It bundles **2229 piano performances (MIDI) aligned with 284 musical scores (in symbolic format)**. This alignment is a powerful feature for studying expressive performance, score following, and music synchronization.

## [lead sheet](https://github.com/wayne391/lead-sheet-dataset)
A dataset specifically for **lead sheets**, which contain the melody, harmony (chords), and lyrics of a song. It's an important resource for research in harmonic analysis, melody-chord relationships, and automatic lead sheet generation.

## [Yin-Yang](https://github.com/keshavbhandari/yinyang)
A dataset likely focused on **cross-cultural music analysis**, possibly comparing elements of Western and Eastern (e.g., Chinese) music. The name suggests a duality, which could refer to different musical attributes or cultural origins.

## [MTC](https://www.liederenbank.nl/mtc)
The Meertens Tune Collections (MTC) is a dataset of **Dutch folk songs**. It provides a rich, curated collection of melodies with associated metadata, useful for ethnomusicological studies and folk music generation.

## [Kern Scores](https://kern.humdrum.org)
This is not a single dataset but a massive, online library of musical scores in the **Humdrum **kern format**. It contains thousands of high-quality, scholarly encoded scores, primarily of classical and early music. It is an invaluable resource for music theory and computational musicology.

## [EMOPIA](https://github.com/annahung31/EMOPIA)
A dataset of **pop piano music with emotion annotations**. It provides MIDI files of pop piano performances, each labeled with a quadrant from the arousal-valence emotion model, enabling research into emotion recognition and emotion-conditioned music generation.

## [chords melody](https://github.com/shiehn/chord-melody-dataset)
A dataset focused on the relationship between chords and melody. It provides paired data, which is ideal for training models for tasks like melody harmonization or chord-conditioned melody generation.

## [Groove](https://magenta.tensorflow.org/datasets/groove)
The Groove MIDI Dataset is a large-scale, high-quality dataset of **drum performances**. It contains over 13 hours of recorded drumming with detailed annotations, making it the go-to resource for modeling, generating, and analyzing drum patterns and "groove."

## [Expanded Groove](https://magenta.tensorflow.org/datasets/e-gmd)
An expansion of the original Groove MIDI Dataset, adding even more performances, drummers, and stylistic variety. It further solidifies the Groove dataset as the primary resource for data-driven drum research.

## [Annotated](https://huggingface.co/datasets/asigalov61/Annotated-MIDI-Dataset)
A dataset curated by asigalov61 that provides MIDI files with **added annotations**. This likely includes metadata such as key, tempo, chord progressions, or structural boundaries, making it useful for supervised learning tasks.

## [Music Text Alignment](https://github.com/shtdbb/MusicTextAlignment)
A dataset specifically created for the task of **aligning music (MIDI) with corresponding text**. This is a key resource for research in lyrics transcription, lyrics-to-audio alignment, and multimodal music understanding.

## [MidiCaps](https://github.com/AMAAI-Lab/MidiCaps)
A dataset designed to link MIDI files with **textual descriptions (captions)** . It pairs symbolic music with natural language, which is essential for developing text-to-music retrieval systems and multimodal generative models.

## [mono midi transposition](https://github.com/sebasgverde/mono-midi-transposition-dataset)
A dataset focusing on **monophonic MIDI and the task of transposition**. It can be used to train or evaluate models that can transpose melodies or monophonic lines to different keys while maintaining musicality.

## [ComMU](https://github.com/POZAlabs/ComMU-code)
A dataset for **conditional music generation**. It provides MIDI data along with a rich set of performance instructions (e.g., genre, tempo, instruments, mood), allowing for fine-grained control over the output of generative models.

## [MID FiLD](https://github.com/POZAlabs/MID-FiLD_code)
A dataset likely focused on **fine-grained music editing or inpainting**. "FiLD" could stand for Fill In the middle or a similar concept, providing data and tasks for models that can intelligently insert or replace musical sections within a piece.

## [Melody Track Identification](https://github.com/maxichu/MelodyTrackIdentification)
A dataset designed specifically for the task of **identifying which track in a multi-track MIDI file carries the main melody**. This is a crucial pre-processing step for many MIR and generative music systems.

## [SymphonyNet](https://symphonynet.github.io/)
The dataset associated with the SymphonyNet model for **symphonic music generation**. It contains a large collection of multi-instrumental, orchestral MIDI files, enabling research into large-scale, structured music generation.

## [Casio](https://github.com/nicholasopunii31/casio-music-data)
A small, specific dataset likely containing MIDI data from Casio keyboards or related to Casio's music data format. It might be useful for hardware interoperability or analyzing preset music from these devices.

## [popular hook](https://huggingface.co/datasets/NEXTLab-ZJU/popular-hook)
A dataset focused on identifying and extracting "hooks"—the catchy, memorable parts of popular songs. It provides MIDI data with annotations marking these sections, which is valuable for music information retrieval and analysis of popular music structure.

## [Pub Piano](https://huggingface.co/datasets/asigalov61/Pub-Piano-MIDI-Dataset)
A collection of piano MIDI files, likely sourced from public online repositories ("pub" as in public). It provides a broad, uncurated set of piano music for various tasks.

## [ACPAS](https://github.com/cheriell/ACPAS-dataset)
The Automated Counterpoint and Polyphonic Arrangement Synthesis dataset. It is likely designed for research into **counterpoint and polyphonic writing**, providing examples of well-formed polyphonic music for training generative models.

## [MuseSyn](https://zenodo.org/records/4527460)
A dataset likely related to **synthesizer or electronic music**. The name suggests it contains synthesized music or is designed for use with synthesizers, possibly including parameter settings alongside MIDI data.

## [SMD](https://zenodo.org/records/13753319)
The Salzburg MIDI Dataset (SMD). It is a collection of MIDI files, likely with a focus on classical music, curated by a research institution. The Zenodo link points to a specific version of this dataset.

## [DeepOrchestration](https://github.com/brianmodel/DeepOrchestration)
A dataset for the task of **orchestration**—taking a piano reduction and expanding it into a full orchestral arrangement. It likely contains pairs of piano scores and their corresponding multi-track orchestral MIDI versions.

## [midi classical music](https://huggingface.co/datasets/drengskapur/midi-classical-music)
Another classical music MIDI collection on Hugging Face. It serves as a readily accessible source of classical music in symbolic format for various machine learning and analysis projects.

## [GAPS](https://zenodo.org/records/13962272)
A dataset with the acronym "GAPS". Without further context, it is a specialized collection hosted on Zenodo, likely for a specific MIR task. The name might hint at its content, such as "Guitar and Piano Scores" or "Genre-Annotated Polyphonic Set".

## [BPSD](https://zenodo.org/records/12783403)
The Bach Piano Scores Dataset (BPSD). A specialized collection of J.S. Bach's piano works encoded in MIDI, providing a high-quality, focused resource for studying and modeling Baroque counterpoint and structure.

## [midi data](https://github.com/nightingale-ai/midi-data/)
A repository from Nightingale AI containing MIDI data. It likely serves as a resource for their internal models or as a general collection for the AI music community.

## [Personal MIDI Collection](https://github.com/Perkedel/Personal_MIDI-Collection)
A personal, hobbyist collection of MIDI files shared on GitHub. It likely contains arrangements and transcriptions gathered by the user, possibly with a focus on video game or chiptune music.

## [midi Archive](https://github.com/dirkncl/midiArchive)
A general-purpose archive of MIDI files. As a user-maintained archive, it aims to collect and preserve a wide variety of MIDI files from across the internet.

## [Moon Antonio](https://github.com/fossabot/MoonAntonio.github.io)
A GitHub repository likely containing MIDI files, possibly related to a specific project or game. "Moon Antonio" could be a username or project name.

## [Transform Music Project](https://github.com/lemduc/CSCI599-TransformMusicProject)
A project repository from a university course (CSCI599). It contains the dataset and code used for a project applying Transformers to music generation or analysis.

## [midi demo data](https://github.com/ltgcgo/midi-demo-data)
A small repository of MIDI files intended for demonstration or testing purposes, likely for software development or simple examples.

## [Music Generator](https://github.com/prnvpwr2612/Music-Generator)
A project repository for a music generation model. It likely includes a dataset of MIDI files used to train the model, along with the generation code.

## [music generation](https://github.com/JavierPalomares90/music-generation)
A repository for a music generation project. It contains the dataset and code used by the author for their work on algorithmic music composition.

## [artificial intelligence](https://github.com/luizcartolano2/mc906-artificial-intelligence)
A university course repository (MC906) that likely includes a MIDI dataset component for a project on AI and music, alongside other AI topics.

## [midi archive](https://github.com/reubenson/midi-archive)
Another general-purpose, user-maintained archive of MIDI files collected from various online sources.

## [WoWDiff](https://github.com/WowDevs/WoWDiff)
A repository likely containing MIDI files related to the **World of Warcraft** game. These are probably transcriptions of the game's soundtrack or user-created arrangements for the in-game music system.

## [dataprojects](https://github.com/tianhuil/dataprojects)
A personal repository containing various data projects, which may include a small collection of MIDI files as part of one of those projects.

## [Bread's midis](https://github.com/monsterjd95/Bread-s-midis)
A personal collection of MIDI files shared by a user named "monsterjd95". The name suggests a casual, hobbyist collection.

## [Midi Jamboree](https://github.com/JamiMyst/MidiJamboree)
A user repository that likely contains a collection of MIDI files, possibly for a game modding project or a personal music archive.

## [Midimancy Hubworld](https://github.com/salorarainriver/Midimancy-Hubworld)
A repository for a project called "Midimancy Hubworld." It likely contains the MIDI files associated with that project, which may be a game, interactive experience, or music tool.

## [Trentorial Piano](https://github.com/TrentorialPiano/TrentorialPiano)
A repository dedicated to piano MIDI files, possibly created or arranged by a user named Trentorial.

## [wild west midi 2](https://github.com/ProSkittles/wild-west-midi-2)
A GitHub repository containing a collection of MIDI files, primarily focused on **rock and alternative music** (e.g., Foo Fighters, Linkin Park, Radiohead). It appears to be a user's personal archive of song transcriptions or arrangements.

## [sapiano midi](https://github.com/smagsanzhar-hue/sapiano-midi)
A GitHub repository containing a collection of MIDI files.

## [Polygondwanaland Annotated Database](https://github.com/MathysDaniel/Polygondwanaland_AnnotatedDatabase)
An annotated music database built around Polygondwanaland, the 2017 album by King Gizzard & The Lizard Wizard.

## [MIDI files Scores CPRs](https://github.com/maxbreges/MIDI-files_Scores_CPRs)
Another GitHub repository containing a collection of MIDI files.

## [drywetmidi](https://github.com/melanchall/drywetmidi)
Yet another nice GitHub repository containing a collection of MIDI files.

## [tww midis I use](https://github.com/someguy537/tww-midis-I-use)
Midi files for TWW on roblox.

## [classical music midi](https://huggingface.co/datasets/xenon111/classical-music-midi)
A Hugging Face dataset of classical music MIDI files. The file viewer shows a list of files with classical composer-style names (e.g., "ballade2", "beethoveenrondo"), suggesting a collection of classical piano works.

## [touhou midi collection](https://github.com/AyHa1810/touhou-midi-collection)
A comprehensive, community-driven collection of MIDI files from the **TouHou Project game series and its related music**. It is meticulously organized by game era (shooters, fighting games, music CDs) and includes fan arrangements. The repository provides detailed information on the original sound hardware (Roland Sound Canvas) used by the composer ZUN, which is crucial for achieving authentic playback.

## [The Nuker Series Black MIDIs](https://archive.org/details/the-nuker-series-including-tn3)
This Internet Archive page hosts "The Nuker Series," a collection of **Black MIDI** files. Black MIDIs are characterized by an extremely high number of notes, often pushing the limits of the MIDI format.

</details>

***

<summary><h1>Hugging Face Miscellaneous MIDI Datasets</h1></summary>

<details>

## [experiment_dataset](https://huggingface.co/datasets/rasta3050/experiment_dataset)
## [midi](https://huggingface.co/datasets/foldl/midi)
## [sampleflip-midi](https://huggingface.co/datasets/ronantakizawa/sampleflip-midi)
## [ycuppe-midi](https://huggingface.co/datasets/anusfoil/ycuppe-midi)
## [MAJEPPA-Dataset](https://huggingface.co/datasets/kkwsts/MAJEPPA-Dataset)
## [PIAST](https://huggingface.co/datasets/Hayeonbang/PIAST)
## [Strudel-Synth](https://huggingface.co/datasets/haiyewon/Strudel-Synth)
## [MusiXQA](https://huggingface.co/datasets/puar-playground/MusiXQA)
## [HF2-Hardanger-fiddle-dataset](https://huggingface.co/datasets/Bots4M/HF2-Hardanger-fiddle-dataset)
## [BigSynthPiano](https://huggingface.co/datasets/EliMasonTech/BigSynthPiano)
## [PercePiano](https://huggingface.co/datasets/EliMasonTech/PercePiano)
## [SyntheticChordProgressions](https://huggingface.co/datasets/EliMasonTech/SyntheticChordProgressions)
## [symurbench_datasets](https://huggingface.co/datasets/ai-forever/symurbench_datasets)
## [MuSP-Bench](https://huggingface.co/datasets/bryel-labs/MuSP-Bench)
## [FiloBass](https://huggingface.co/datasets/xavriley/FiloBass)
## [trimodal-grandstaff](https://huggingface.co/datasets/JoaoVitorMeloMachado/trimodal-grandstaff)
## [SynthGT](https://huggingface.co/datasets/Silasimo/SynthGT)
## [MIMuT_Data](https://huggingface.co/datasets/J1mmymm/MIMuT_Data)
## [HumTrans](https://huggingface.co/datasets/dadinghh2/HumTrans)
## [for_elise](https://huggingface.co/datasets/rcwang/for_elise)
## [harmony-whiz-synthetic-midi-corpus](https://huggingface.co/datasets/squamt/harmony-whiz-synthetic-midi-corpus)

</details>

***

<summary><h1>Zenodo Miscellaneous MIDI Datasets</h1></summary>

<details>

## [CP-WTC](https://zenodo.org/records/21693024)
## [PawChorale](https://zenodo.org/records/21777039)
## [Capriccio-MIDI](https://zenodo.org/records/21670078)

</details>

***

<summary><h1>Must-have Audio-MIDI datasets</h1></summary>

The datasets below are a crucial complement to the previous MIDI-only datasets. They provide **paired audio and MIDI data**, which is essential for tasks like automatic music transcription (AMT), source separation, and performance analysis. They range from solo piano to multi-instrument ensembles.

<details>

## [MusicNet](https://doi.org/10.5281/zenodo.5120004)
A collection of **330 freely-licensed classical music recordings** (primarily chamber music) with **over 1 million annotated labels**. It provides precise time-aligned annotations for each note, including the instrument playing it and its position in the metrical structure. Labels were acquired by aligning musical scores to recordings and verified by trained musicians, with an estimated error rate of just 4%. The dataset includes the audio (`.wav`), label files (`.csv`), and the reference MIDI files used to construct the annotations, making it a robust benchmark for supervised music transcription.

## [MAESTRO](https://magenta.tensorflow.org/datasets/maestro#dataset)
The MAESTRO (MIDI and Audio Edited for Synchronous TRacks and Organization) dataset is a premier resource consisting of about **200 hours of virtuosic piano performances** captured on Yamaha Disklaviers. This setup provides **high-precision alignment (~3 ms accuracy) between the audio waveforms and the MIDI data**, which includes key strike velocities and pedal positions. Sourced from ten years of the International Piano-e-Competition, the repertoire is mostly classical. It comes with a proposed train/validation/test split designed to ensure the same composition does not appear in multiple subsets.

## [GuitarSet](https://guitarset.weebly.com/)
A dataset specifically designed for guitar transcription, providing **high-quality recordings alongside rich, time-aligned annotations**. It contains **360 excerpts** (approx. 30 seconds each) played by six different guitarists across five musical styles. A key feature is the use of a hexaphonic pickup, which records each string separately, enabling largely automated and precise annotation. Data for each excerpt includes the hexaphonic audio, a reference microphone recording, and a JAMS file with annotations for pitch contours per string, MIDI notes, chords, beats, and playing style.

## [URMP](https://labsites.rochester.edu/air/projects/URMP.html)
The University of Rochester Multi-Modal Music Performance (URMP) dataset focuses on **multi-instrument classical music**. It comprises **44 simple multi-instrument pieces** assembled from coordinated but separately recorded individual tracks. For each piece, it provides the musical score (MIDI), the high-quality individual audio recordings for each instrument, and a video of the assembled performance. This unique multi-modal approach makes it highly valuable for tasks like music source separation, multi-instrument transcription, and audio-visual performance analysis.

## [Slakh2100](https://doi.org/10.5281/zenodo.4599666)
The Synthesized Lakh (Slakh) Dataset is a large-scale dataset for **music source separation and multi-instrument automatic transcription**. It contains **2100 automatically mixed multi-track audio pieces**, synthesized from the Lakh MIDI Dataset using professional, sample-based virtual instruments. The result is **145 hours of mixture data** with perfectly aligned, ground-truth MIDI files for each individual instrument track (e.g., Piano, Guitar, Drums, Bass). All audio is provided in FLAC format, and the dataset includes detailed metadata for each source track.

## [Slakh2100 Alternatives](https://htmlpreview.github.io/?https://github.com/asigalov61/Tegridy-MIDI-Dataset/blob/master/Misc/MIDI_Audio_Datasets.html)
A comprehensive guide to alternatives to Slakh2100. Compare stems, recording quality, note timing and reuse terms for MIDI-conditioned audio synthesis and transcription.

## [Internet Archive Music Dataset](https://huggingface.co/datasets/Telecom-Paris/iamd_v0)
4.25 million captioned music segments from Creative-Commons audio on the Internet Archive — openly licensed audio paired with natural-language descriptions, at a scale hand-annotation cannot reach. Code is available [on GitHub](https://github.com/bvm810/IAMD)

## [KRAISLER](https://zenodo.org/records/21082251)
KRAISLER (KAIST Realistic Annotated Instrument-Specific Live Ensemble Recordings) dataset is a multi-track dataset of piano and violin duet recordings for music information retrieval (MIR) research. The dataset contains 20 excerpts from Western classical pieces spanning a wide range of historical periods and genres, performed by a professional violinist and pianist. Each excerpt was recorded live in two acoustically isolated rooms, yielding clean, bleed-free piano and violin stems together with their mixture.

## [RWC Music Database](https://zenodo.org/records/18656623)
The RWC-Classic dataset is the classical music subset of the Real World Computing (RWC) Music Database — a large, copyright‑cleared corpus originally built for music information retrieval research and now available under an open license for academic use

## [TRIOS](https://zenodo.org/records/6797837)
The TRIOS dataset is a score-aligned multitrack recordings dataset which can be used for various research problems, such as Score-Informed Source Separation, Automatic Music Transcription, etc. This dataset consists of the separated tracks from five recordings of chamber music trio pieces, with their aligned MIDI scores.

## [Bach Violin](https://github.com/salu133445/bach-violin-dataset)
The Bach Violin Dataset is a collection of high-quality public recordings of Bach's sonatas and partitas for solo violin (BWV 1001–1006). The dataset consists of 6.5 hours of professional recordings from 17 violinists recorded in various recording setups. It also provides the reference scores and estimated alignments between the recordings and scores. The dataset can be downloaded from Zenodo or GitHub.

## [Medley-solos-DB](https://zenodo.org/records/3464194)
Medley-solos-DB is a cross-collection dataset for automatic musical instrument recognition in solo recordings. It consists of a training set of 3-second audio clips, which are extracted from the MedleyDB dataset of Bittner et al. (ISMIR 2014) as well as a test set set of 3-second clips, which are extracted from the solosDB dataset of Essid et al. (IEEE TASLP 2009). Each of these clips contains a single instrument among a taxonomy of eight: clarinet, distorted electric guitar, female singer, flute, piano, tenor saxophone, trumpet, and violin.

## [Good Sounds](https://zenodo.org/records/4588740)
The dataset contains monophonic recordings of different instruments of two kind of exercises: single notes and scales

## [EnsembleSet](https://zenodo.org/records/6519024)
A novel multitrack dataset generated using the Spitfire BBC Symphony Orchestra library and ensemble scores from RWC Classical Music Database and Mutopia. Our data generation method introduces automated articulation mapping for different playing styles based on the input MIDI/MusicXML data.

## [Bach10 Sibelius](https://zenodo.org/records/321361)
The Bach10 Sibelius dataset is derived from the Bach10 dataset, which contains ten pieces of Bach chorales along the scores. We resynthesize the original scores at various tempos with the software Sibelius.

## [PCD-K](https://zenodo.org/records/21528883)
The PCD-K dataset is a dataset for piano transcription in ensemble settings and piano source separation. It was constructed by re-performing and re-recording the piano parts of piano concerto excerpts from the [Piano Concerto Dataset](https://audiolabs-erlangen.de/resources/MIR/PCD) using a Yamaha Disklavier, and includes aligned piano audio and accurate MIDI performance data.

## [IDMT-PIANO-MM](https://zenodo.org/records/7544248)
IDMT-PIANO-MM includes a total of 432 piano recordings (around four hours), which cover nine music pieces recorded in eight different rooms using six different recording devices. The pieces cover classical music (B. Bartók, W. A. Mozart, J. Pachelbel, and L. v. Beethoven) as well as jazz (S. Joplin as well as own compositions) and range from simple to medium difficulty. All music pieces are in the public domain.

## [RESTRICTED] [MOSA](https://zenodo.org/records/11393449)
MOSA dataset is a large-scale music dataset containing 742 professional piano and violin solo music performances with 23 musicians (> 30 hours, and > 570 K notes).

## [RESTRICTED] [ViolinEtudes](https://zenodo.org/records/6564408)
A large-scale, curated dataset of 27.8 hours of violin performances with automatic, constrained f₀ (fundamental frequency) labels, designed for music performance analysis and pitch estimation research.

</details>

***

<summary><h1>Additional Tegridy MIDI datasets on Hugging Face</h1></summary>

<details>

## [Project Los Angeles Hugging Face](https://huggingface.co/projectlosangeles/datasets)
## [Alex Hugging Face](https://huggingface.co/asigalov61/datasets)

</details>

***

<summary><h1>Curated list of GitHub repos with MIDIs</h1></summary>

<details>

## [awesome midi repos](https://github.com/asigalov61/awesome-midi-repos)

</details>

***

<summary><h1>Must-have software</h1></summary>

<details>

## The one and only open-source MIDI editor! Its awesome :)
## [midieditor](https://github.com/markusschwenk/midieditor)
## [MidiEditor](https://github.com/Meowchestra/MidiEditor)
## [MidiEditor AI](https://github.com/happytunesai/MidiEditor_AI)

## OmniMIDI synthesizer and SF2 driver
## [OmniMIDI](https://github.com/KeppySoftware/OmniMIDI)

## Sound Font 2 banks to render MIDIs
## [soundfonts4u](https://huggingface.co/datasets/projectlosangeles/soundfonts4u)
## [Internet Archive 500 Sound Fonts Collection](https://archive.org/details/500-soundfonts-full-gm-sets)

</details>

***

<summary><h1>Awesome Music & MIDI AI Tools</h1></summary>

<details>

A curated list of online demos, colab notebooks, and software for audio processing and MIDI manipulation.

<summary><h2>Audio separation</h2></summary>

<details>

- **[Online] [Vocal Separation 2025](https://huggingface.co/spaces/ahk-d/Spleeter-HT-Demucs-Stem-Separation-2025)** - A Hugging Face Space for isolating vocals from a mixed audio track using deep learning models. This new space includes Piano separation with Spleeter 2025.
- **[Online] [Vocal Separation](https://huggingface.co/spaces/JacobLinCool/vocal-separation)** - A Hugging Face Space for isolating vocals from a mixed audio track using deep learning models.
- **[Model] [Facebook Demucs](https://github.com/facebookresearch/demucs)** - Demucs is a state-of-the-art music source separation model, currently capable of separating drums, bass, and vocals from the rest of the accompaniment.

</details>

<summary><h2>Audio captioning</h2></summary>

<details>

- **[Online] [Music Flamingo](https://huggingface.co/spaces/nvidia/music-flamingo)** - An NVIDIA demo that generates natural language descriptions (captions) for music audio clips.
- **[Online] [Sonic Verse](https://huggingface.co/spaces/amaai-lab/SonicVerse)** - A tool from AMAAI lab for generating textual descriptions or understanding the narrative within audio scenes.
- **[Online] [GAMA IT](https://huggingface.co/spaces/sonalkum/GAMA-IT)** - A demo for generating captions for audio, likely focusing on general audio events and music.

</details>

<summary><h2>Audio to MIDI transcription</h2></summary>

<details>

- **[Online] [SOTA Kyutai and Mirelo MuScriptor Multi_Instrumental Audio-to-MIDI Transcription](https://muscriptor.kyutai.org/)** - SOTA open-source multi-instrumental music transcription model developed by Kyutai and Mirelo, that has been trained on a large scale dataset of 170k songs from classical music to heavy metal.
- **[Online] [SOTA Kyutai and Mirelo MuScriptor Multi_Instrumental Audio-to-MIDI Transcription](https://huggingface.co/spaces/hugging-apps/muscriptor-music-transcription)** - MuScriptor Hugging Face Space Mirror
- **[Model] [KobiMusic dettato Multi_Instrumental Audio-to-MIDI Transcription](https://github.com/kobimusic/dettato)** - Very fast and lightweight multi-instrumental AMT model with MuScriptor-like transcription quality
- **[Model] [Multimodal Art Projection SheetSage2 Audio-to-MIDI Score Transcription](https://huggingface.co/m-a-p/SheetSage2)** - SheetSage2 turns music recordings into lead sheets and timed musical annotations. Transcribe a complete song, edit its ABC or MIDI, render a piano preview, or extract embeddings and token predictions for your own tools.
- **[Online] [Multimodal Art Projection SheetSage2 Audio-to-MIDI Score Transcription](https://huggingface.co/spaces/Reubencf/Audio-to-Score)** - SheetSage2 Hugging Face Space Mirror
- **[GitHub] [Transkun](https://github.com/Yujia-Yan/Transkun)** - Piano Transcription with Neural Semi-CRF. Of particular interest is Transkun_Aug which outperforms ByteDance/Kong model according to benchmarks.
- **[Colab] [ByteDance Solo Piano with Pedals Audio-to-MIDI Transcription](https://colab.research.google.com/github/asigalov61/tegridy-tools/blob/main/tegridy-tools/notebooks/ByteDance_Piano_Transcription.ipynb)** - A Google Colab notebook for transcribing solo piano performances, including pedal information, into MIDI format.
- **[Online] [ByteDance Solo Piano with Pedals Audio-to-MIDI Transcription](https://huggingface.co/spaces/asigalov61/ByteDance-Solo-Piano-Audio-to-MIDI-Transcription)** - An online Hugging Face demo of the ByteDance model for transcribing solo piano audio to MIDI with pedal data.
- **[Online] [YourMT3 Multi-Instrumental Audio-to-MIDI Transcription](https://huggingface.co/spaces/mimbres/YourMT3)** - A demo for transcribing polyphonic, multi-instrumental music from audio to MIDI using a custom implementation of the MT3 architecture.
- **[Online] [Google MT3 Multi-Instrumental Audio-to-MIDI Transcription](https://huggingface.co/spaces/Hmjz100/MT3)** - An online implementation of Google's MT3 (Music Transcription Transformer) model for transcribing multiple instruments from audio.
- **[Colab] [Google Multi-Instrumental and Solo Piano Audio-to-MIDI Transcription](https://colab.research.google.com/github/magenta/mt3/blob/main/mt3/colab/music_transcription_with_transformers.ipynb)** - The official Google Colab notebook for Magenta's MT3 model, enabling multi-instrumental and solo piano transcription.
- **[Model] [ROSVOT Singing Voice to MIDI Transcription](https://github.com/RickyL-2000/ROSVOT)** - A robust automatic singing voice transcription (AST) to MIDI model that serves singing voice synthesis (SVS). 
- **[Colab] [tsumugi](https://github.com/anime-song/tsumugi)** - Transcribe any instrument to MIDI. One instrument-agnostic model powered by a Neural Semi-CRF.

</details>

<summary><h2>Audio annotation</h2></summary>

<details>

- **[Model] [ASLP-lab SongFormer](https://huggingface.co/ASLP-lab/SongFormer)** - Music segmentation/annotation model which can be used to annotate MIDIs as well by rendering them to audio first.
- **[Model] [LinTO AI Whisper Timestamped](https://github.com/linto-ai/whisper-timestamped)** - Multilingual Automatic Speech Recognition with word-level timestamps and confidence which works well with singing voice/songs.

</details>

<summary><h2>MIDI conversion</h2></summary>

<details>

- **[Online] [DuET](https://huggingface.co/spaces/Wayne42/DuET-demo)** - Solo Piano Audio/MIDI performance to MIDI score conversion model.
- **[Github] [DuET](https://github.com/wei-zeng98/DuET)** - Same as above but CLI/programmatic.
- **[Github] [PianistTransformer](https://github.com/yhj137/PianistTransformer)** - Brand new Solo Piano MIDI score to expressive MIDI performance conversion model.
- **[Github] [SyMuPe/PianoFlow](https://github.com/ilya16/SyMuPe)** - Solo Piano MIDI score to MIDI performance conversion model.

</details>

<summary><h2>MIDI captioning</h2></summary>

<details>

- **[Online] [Ultimate MIDI Captioner](https://huggingface.co/spaces/projectlosangeles/Ultimate-MIDI-Captioner)** - Ultimate MIDI captioner and analyzer
- **[Online] [MIDI MOSS Music 8B Thinking](https://huggingface.co/spaces/projectlosangeles/midi-moss-music-8b-thinking)** - SOTA open-source music understanding model (~9.1B params) from the OpenMOSS team adapted for MIDI. The model can determine MIDI mood, genre, instrumentation, chords, tempo, structure, and more using chain-of-thought musical analysis.
- **[Online] [MIDI Music Flamingo](https://huggingface.co/spaces/projectlosangeles/MIDI-music-flamingo)** - AI model that generates textual descriptions for MIDI files, similar to image or audio captioning but for symbolic music.

</details>

<summary><h2>MIDI rendering</h2></summary>

<details>

- **[Online] [Advanced MIDI Renderer](https://huggingface.co/spaces/projectlosangeles/Advanced-MIDI-Renderer)** - A sophisticated online tool for rendering MIDI files to high-quality audio using soundfonts.
- **[Online] [Audio to MIDI and Advanced Renderer](https://huggingface.co/spaces/avans06/Audio-To-MIDI-And-Advanced-Renderer)** - A combined tool that first transcribes audio to MIDI and then renders the resulting MIDI file to audio.
- **[GitHub] [fluidsynth](https://github.com/FluidSynth/fluidsynth)** - A real-time software synthesizer that reads and renders MIDI files to audio using SoundFont samples. A foundational tool in this space.
- **[GitHub] [SpessaSynth](https://github.com/spessasus/SpessaSynth)** - A modern, web-based MIDI synthesizer and player written in JavaScript, capable of running in browsers.
- **[GitHub] [midirenderer](https://github.com/ryzhakar/midirenderer)** - A Python command-line tool for batch rendering MIDI files to WAV audio using FluidSynth.

</details>

<summary><h2>MIDI visualization</h2></summary>

<details>

- **[Online] [OpenPiano](https://github.com/qiao/openpiano)** - Watch and hear any piano MIDI file played on an open-front upright piano in your browser.
- **[Software] [MIDITrail](https://github.com/wdmss/MIDITrail)** - A 3D MIDI visualization software that displays notes falling down a "trail," providing an immersive view of the music's structure.
- **[Software] [midis2jam2](https://github.com/wyskoj/midis2jam2)** - A 3D visualizer that animates instruments and notes from a MIDI file, creating a fun and engaging music video.
- **[Software] [MIDIVisualizer](https://github.com/kosua20/MIDIVisualizer)** - A highly customizable, real-time 3D visualization application for MIDI files, built with OpenGL.
- **[Software] [MIDIFall](https://github.com/Gawehold/MIDIFall)** - A "falling notes" style visualizer (like in Guitar Hero) for MIDI files, built with Unity.
- **[GitHub] [euphony](https://github.com/qiao/euphony)** - A web-based, interactive 3D MIDI visualizer that runs in the browser using Three.js.
- **[GitHub] [midi picasso](https://github.com/Elvenson/midi_picasso)** - A creative tool that generates static visual art pieces based on the data and structure of a MIDI file.
- **[GitHub] [Piano Simulator](https://github.com/fuleinist/piano-simulator)** - Three.js 88-key piano visualizer: MIDI playback, flowing note bars, and animated pianist hands for practice and video recording.
- **[GitHub] [pianoize](https://github.com/zeikar/pianoize)** - Turn any song into a two-hand piano arrangement, played as falling notes.

</details>

<summary><h2>MIDI identification</h2></summary>

<details>

- **[Online] [MIDI Identification](https://huggingface.co/spaces/asigalov61/MIDI-Identification)** - A tool that analyzes a MIDI file to identify its key, time signature, tempo, and other musical attributes.

</details>

<summary><h2>MIDI search</h2></summary>

<details>

- **[Online] [Los Angeles MIDI Dataset Search](https://huggingface.co/spaces/asigalov61/Los-Angeles-MIDI-Dataset-Search)** - A search engine for exploring and finding MIDI files within the large Los Angeles MIDI Dataset.
- **[Online] [LAKH MIDI Dataset Search](https://huggingface.co/spaces/asigalov61/LAKH-MIDI-Dataset-Search)** - A search interface for the extensive Lakh MIDI Dataset, allowing users to find MIDI files by name or other criteria.
- **[Online] [Advanced MIDI Search](https://huggingface.co/spaces/asigalov61/MIDI-Search)** - A general-purpose search tool for finding MIDI files based on musical content like chord progressions or note patterns.
- **[Online] [Karaoke MIDI Search](https://huggingface.co/spaces/asigalov61/Karaoke-MIDI-Search)** - A specialized search engine for finding MIDI files suitable for karaoke, likely focusing on those with melody and lyric tracks.

</details>

<summary><h2>MIDI classification</h2></summary>

<details>

- **[Online] [MIDI Genre Classifier](https://huggingface.co/spaces/asigalov61/MIDI-Genre-Classifier)** - A tool that predicts the musical genre of a given MIDI file.
- **[Online] [Ultimate MIDI Classifier](https://huggingface.co/spaces/asigalov61/Ultimate-MIDI-Classifier)** - An advanced classifier that likely categorizes MIDI files by multiple attributes, such as genre, mood, or instrumentation.
- **[Online] [Advanced MIDI Classifier](https://huggingface.co/spaces/asigalov61/Advanced-MIDI-Classifier)** - Another robust tool for classifying MIDI files, potentially with more granular categories or different underlying models.

</details>

<summary><h2>MIDI comparison</h2></summary>

<details>

- **[Online] [Orpheus MIDI Comparator](https://huggingface.co/spaces/projectlosangeles/Orpheus-MIDI-Comparator)** - A tool from Project Los Angeles for analyzing and quantifying the differences between two MIDI files.
- **[Online] [Intelligent MIDI Comparator](https://huggingface.co/spaces/asigalov61/Intelligent-MIDI-Comparator)** - A smart tool for comparing MIDI files, likely focusing on musical similarities and differences rather than just raw data.

</details>

<summary><h2>MIDI repair</h2></summary>

<details>

- **[Online] [MIDI Doctor](https://huggingface.co/spaces/asigalov61/MIDI-Doctor)** - An online utility that automatically detects and fixes common issues in MIDI files, such as overlapping notes, incorrect tempos, or corrupted data.

</details>

<summary><h2>MIDI alignment</h2></summary>

<details>

- **[Online] [MIDI Aligner](https://huggingface.co/spaces/asigalov61/MIDI-Aligner)** - A tool for synchronizing a MIDI file with an audio performance, correcting timing offsets to align the two.

</details>

<summary><h2>MIDI bridging/infilling</h2></summary>

<details>

- **[Online] [Orpheus Bridge Music Transformer](https://huggingface.co/spaces/projectlosangeles/Orpheus-Bridge-Music-Transformer)** - An AI model that generates a musical bridge to connect two separate MIDI segments.
- **[Online] [Orpheus Pitches Inpainter](https://huggingface.co/spaces/projectlosangeles/Orpheus-Pitches-Inpainter)** - A tool that fills in missing or "masked" notes within a MIDI sequence (inpainting), harmonically completing the musical phrase.

</details>

<summary><h2>MIDI mixing</h2></summary>

<details>

- **[Online] [Orpheus MIDI Loops Mixer](https://huggingface.co/spaces/projectlosangeles/Orpheus-MIDI-Loops-Mixer)** - A tool for intelligently combining and arranging different MIDI loops to create a coherent musical piece.
- **[Online] [Orpheus MIDI Mono Melodies Mixer](https://huggingface.co/spaces/projectlosangeles/Orpheus-Mono-Melodies-Mixer)** - A tool designed to mix two or more monophonic (single-note) MIDI melodies into a harmonized polyphonic output.
- **[Online] [MIDI Remixer](https://huggingface.co/spaces/asigalov61/MIDI-Remixer)** - A general-purpose remixing tool that can alter the style, instrumentation, or structure of an input MIDI file.
- **[Online] [MIDI Loops Mixer](https://huggingface.co/spaces/asigalov61/MIDI-Loops-Mixer)** - A tool for layering and combining multiple MIDI loops, likely with automatic key and tempo matching.
- **[Online] [MIDI Chords Mixer](https://huggingface.co/spaces/asigalov61/MIDI-Chords-Mixer)** - A tool for intelligently combining and reharmonizing chord progressions from different MIDI sources.

</details>

<summary><h2>MIDI morphing</h2></summary>

<details>

- **[Online] [Orpheus Morpheus](https://huggingface.co/spaces/projectlosangeles/Orpheus-Morpheus)** - Morph any MIDI into a similar variation

</details>

<summary><h2>MIDI splitting</h2></summary>

<details>

- **[Online] [MIDI Splitter](https://huggingface.co/spaces/asigalov61/MIDI-Splitter)** - A tool for splitting any MIDI into individual voices parts

</details>

<summary><h2>MIDI segmentation</h2></summary>

<details>

- **[Online] [Orpheus Music Segmentator](https://huggingface.co/spaces/projectlosangeles/Orpheus-Music-Segmentator)** - An AI model that segments any MIDI into coherent separate parts

</details>

<summary><h2>MIDI humanization</h2></summary>

<details>

- **[Online] [Orpheus Humanizing Transformer](https://huggingface.co/spaces/projectlosangeles/Orpheus-Humanizing-Transformer)** - An AI model that adds expressive timing and velocity variations to a "perfect" but robotic-sounding MIDI file to make it sound more human-performed.

</details>

<summary><h2>Miscellaneous MIDI applications</h2></summary>

<details>

- **[Online] [Awesome Drums Transformer](https://huggingface.co/spaces/projectlosangeles/Awesome-Drums-Transformer)** - An AI model for generating realistic and creative drum patterns in MIDI format.
- **[Online] [Godzilla Piano Chords Texturing Transformer](https://huggingface.co/spaces/projectlosangeles/Godzilla-Piano-Chords-Texturing-Transformer)** - A tool that generates accompaniment patterns or "textures" (like arpeggios, broken chords) from a given piano chord progression.
- **[Online] [MIDI Melody](https://huggingface.co/spaces/projectlosangeles/MIDI-Melody)** - A simple tool for extracting or generating the primary melody line from a MIDI file.
- **[Online] [Harmonic Melody MIDI Mixer](https://huggingface.co/spaces/projectlosangeles/Harmonic-Melody-MIDI-Mixer)** - A tool for mixing two melodies, ensuring the resulting output is harmonically coherent.
- **[Online] [Chords Progressions Generator](https://huggingface.co/spaces/asigalov61/Chords-Progressions-Generator)** - An AI tool for generating novel chord progressions in various styles and keys.
- **[Online] [Melody Harmonizer Transformer](https://huggingface.co/spaces/asigalov61/Melody-Harmonizer-Transformer)** - A transformer-based model that takes a monophonic melody and generates a harmonized chord progression to accompany it.
- **[Online] [Mono Melodies Generator](https://huggingface.co/spaces/asigalov61/Mono-Melodies-Generator)** - An AI model for generating new monophonic (single-line) melodies from scratch or from a seed.
- **[Online] [Parsons Code Melody Generator](https://huggingface.co/spaces/asigalov61/Parsons-Code-Melody-Transformer)** - A tool that generates melodies based on the Parsons Code, a symbolic notation for melodic contours (direction of pitch movement).
- **[Online] [MuseCraft Chords Progressions](https://huggingface.co/spaces/projectlosangeles/MuseCraft-Chords-Progressions)** - A chord progression generator from the MuseCraft suite, focused on crafting harmonic foundations.
- **[Online] [MuseCraft AlgoPOP](https://huggingface.co/spaces/projectlosangeles/MuseCraft-AlgoPOP)** - A generative tool from MuseCraft designed to create pop-music-inspired structures and melodies.

</details>

<summary><h2>Lyrics applications</h2></summary>

<details>

- **[Online] [MIDI to Lyrics](https://huggingface.co/spaces/asigalov61/MIDI-to-Lyrics)** - Cross-modal AI lyrics recommendations for any MIDI
- **[Online] [Lyrics Morpher](https://huggingface.co/spaces/projectlosangeles/Lyrics-Morpher)** - A creative tool for transforming or "morphing" input lyrics into new variations, potentially for songwriting inspiration.

</details>

<summary><h2>Miscellaneous MIDI and music applications</h2></summary>

<details>

- **[Online] [Amazing Music Spaces](https://huggingface.co/collections/projectlosangeles/amazing-music-spaces)** - A large collection of very useful HQ MIDI and music Hugging Face spaces.

</details>

</details>

***

<summary><h1>Awesome MIDI music related websites</h1></summary>

NOTE: Most of these require registration for limited access or a subscription for full access.

<details>

- **[Musopen](https://musopen.org)** - Recordings, sheet music, and textbooks to the public for free, without copyright restrictions.
- **[MuseScore](https://musescore.com)** - Sheet music and MIDIs.
- **[Mirelo AI Studio](https://mirelo.ai/studio/transcriptor)** - Pro version of MuScriptor AMT which outperforms open-source versions. Turn any recording into an editable musical transcription.
- **[MVSEP](https://mvsep.com/)** - MVSEP performs separation of audio on voice and music parts.

</details>

***

<summary><h1>Music Papers</h1></summary>

<details>

- **[Qwen Deep Research Music Papers](https://github.com/asigalov61/Qwen-Deep-Research-Music-Papers)** - Stay on top of things! Follow latest Project Los Angeles research here.

</details>

***

# Citation

```bibtex
@misc{Lev2026TegridyMIDIDataset,
  author       = {Alex Lev},
  title        = {Tegridy MIDI Dataset: A Comprehensive Multi-Instrumental MIDI Resource for Music AI and MIR Research},
  year         = {2026},
  howpublished = {\url{https://github.com/asigalov61/Tegridy-MIDI-Dataset}},
  organization = {GitHub},
  note         = {Includes original Tegridy collections, curated links to major external datasets (Discover, Godzilla, MAESTRO, Lakh, etc.), software tools, and AI applications. Licensed under CC BY-NC-SA 4.0.}
}
```

***

### Project Los Angeles
### Tegridy Code 2026
