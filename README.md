# Cascaded Bengali-to-English Speech Translation Pipeline

This repository holds the code, results and reports of a cascaded pipeline that translates Bengali speech into English speech in the original speaker's voice.

- **What the pipeline does:** it transcribes the clip, aligns the words to the audio and marks the speaker's pauses. It then translates the pause-marked text and speaks the translation with zero-shot voice cloning.
- **Evaluation:** the pipeline is evaluated on 300 expressive Bengali clips against SeamlessM4T v2, a direct speech-to-speech model. Automatic metrics cover translation quality, naturalness, voice, prosody and pauses.

## Contents

```text
notebooks/
├── generators/
│   ├── batch_pipeline.ipynb    the cascaded pipeline: writes cascade_clean/ and cascade_marked/
│   └── seamless.ipynb          the SeamlessM4T v2 baseline: writes seamless_m4t_v2/
└── evaluators/                 one notebook per metric, each writing an eval_<metric>/ folder
    ├── asr_bleu.ipynb          ASR-BLEU and ASR-chrF++ (and the same scores on the systems' text)
    ├── blaser.ipynb            BLASER 2.0 (reference-based and quality-estimation)
    ├── utmosv2.ipynb           UTMOSv2 (predicted naturalness)
    ├── speaker_sim.ipynb       speaker similarity to the source voice
    ├── autopcp.ipynb           AutoPCP (prosodic similarity to the source)
    └── pause.ipynb             pause preservation (stopes pause alignment)
results/
├── evaluation/                 the scores of all three systems, one folder per metric
├── datasets/                   transcripts, translations and per-stage files of the reported run (no audio)
└── sample/                     a complete single-clip run: every stage's output, the audio and per-word excerpts
reports/
├── pipeline/main.pdf           the pipeline report
└── survey/main.pdf             the literature survey
```

## Pipeline

| Stage            | Model or tool                                                                                                               | Output                                                                 |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| Transcription    | [bodhan-ai/indic-transcribe-core](https://huggingface.co/bodhan-ai/indic-transcribe-core)                                   | Bengali transcript                                                     |
| Romanization     | [uroman](https://github.com/isi-nlp/uroman) (rule-based)                                                                    | Latin-script words for the aligner                                     |
| Alignment        | `torchaudio.pipelines.MMS_FA`                                                                                               | start and end time of every word                                       |
| Pause marking    | rule-based, from the word timings                                                                                           | `,` before a pause of 0.20 s or more, `।` before one of 0.50 s or more |
| Translation      | [bodhan-ai/indic-translate](https://huggingface.co/bodhan-ai/indic-translate)                                               | English text                                                           |
| Speech synthesis | [multimodalart/higgs-audio-v3-tts-4b-transformers](https://huggingface.co/multimodalart/higgs-audio-v3-tts-4b-transformers) | English speech in the source voice, 24 kHz                             |

The pipeline produces two systems:

- **`cascade_clean`** translates and speaks the plain transcript.
- **`cascade_marked`** translates and speaks the pause-marked transcript, so that the source's pauses can carry over into the translation and the speech.

**Baseline:** the baseline, **`seamless_m4t_v2`**, is [facebook/seamless-m4t-v2-large](https://huggingface.co/facebook/seamless-m4t-v2-large). It translates speech to speech directly, in one default voice.

**Pinning:** the generators pin every model to a fixed revision. The models are downloaded at run time and are not included here. Each notebook installs its pinned library versions in its first code cell.

## Test Set

| Property    | Value                                                                                                                        |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Source      | Bengali train split of [ai4bharat/IndicVoices-ST](https://huggingface.co/datasets/ai4bharat/IndicVoices-ST) (`Indic-En/ben`) |
| Size        | 300 clips, 39.9 minutes in total                                                                                             |
| Clip length | 3 to 20 seconds, at most one clip per source recording                                                                       |
| Per clip    | Bengali speech (16 kHz), its human Bengali transcript, and an English reference translation                                  |

## Results

Corpus scores over all 300 clips. Higher is better for every metric.

| Metric                          | `cascade_clean` | `cascade_marked` | `seamless_m4t_v2` | Reference point                                 |
| ------------------------------- | --------------- | ---------------- | ----------------- | ----------------------------------------------- |
| ASR-BLEU                        | **34.49**       | 32.10            | 20.21             |                                                 |
| ASR-chrF++                      | **55.09**       | 54.03            | 41.10             |                                                 |
| BLEU of the English text        | **35.87**       | 33.55            | 20.49             |                                                 |
| BLASER 2.0 (with reference)     | **3.698**       | 3.674            | 3.541             |                                                 |
| BLASER 2.0 (quality estimation) | 3.852           | **3.861**        | 3.773             |                                                 |
| UTMOSv2                         | 2.761           | 2.710            | **3.234**         | source speech: 2.021                            |
| Speaker similarity              | 0.5781          | **0.5820**       | 0.0101            | same speaker: 0.6974; different speaker: 0.1890 |
| AutoPCP                         | 2.8608          | **2.8923**       | 2.0051            | unrelated clip: 2.02 (cascade), 1.86 (Seamless) |
| Pause score                     | 0.3483          | **0.3832**       | 0.2115            | random placement: 0.3367, 0.3621, 0.2090        |
| Pause recall                    | 0.2553          | **0.3036**       | 0.0471            |                                                 |
| Pauses per clip                 | 1.29            | **1.32**         | 0.14              | source speech: 2.40                             |

## Data Format

The test set and the three systems' outputs, with audio, are published as a Hugging Face dataset: [BlandBit/bengali-english-s2st-eval](https://huggingface.co/datasets/BlandBit/bengali-english-s2st-eval). Every notebook reads and writes folders in the layout below. Each notebook's first cell gives the full specification of its input and output.

```text
testset/                                  cascade_clean/, cascade_marked/, seamless_m4t_v2/
├── metadata.jsonl                        ├── metadata.jsonl
└── audio/<clip_id>_source.wav            └── audio/<clip_id>_translated[_clean|_marked].wav
```

`metadata.jsonl` holds one JSON object per line, one line per clip:

| Folder            | Fields                                                                                      |
| ----------------- | ------------------------------------------------------------------------------------------- |
| `testset`         | `file_name`, `clip_id`, `duration_s`, `bn_transcript`, `en_reference`                       |
| `cascade_*`       | `file_name`, `clip_id`, `duration_s`, `bn_asr_transcript`, `en_translation`, `en_reference` |
| `seamless_m4t_v2` | `file_name`, `clip_id`, `duration_s`, `en_translation`, `en_reference`                      |

Each evaluator writes one folder:

- `references.jsonl`: one line per clip, with every system's values;
- `manifest.json`: the corpus scores, missing clips, settings and library versions.

## Reports

- [reports/pipeline/main.pdf](reports/pipeline/main.pdf) describes the pipeline stage by stage and the evaluation.
- [reports/survey/main.pdf](reports/survey/main.pdf) surveys Bengali-to-English speech-to-speech translation.

## License and Citation

- **Code:** Apache 2.0 License.
- **Reports and evaluation results:** CC BY 4.0.
- **Third-party material:** audio, models and datasets keep their own terms.

See [LICENSE](LICENSE). To cite this work, use [CITATION.cff](CITATION.cff).
