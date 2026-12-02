# Cascaded Bengali-to-English Speech Translation Pipeline

Code, results and report for a cascaded pipeline that translates Bengali speech into English speech in the original speaker's voice. The pipeline transcribes the clip, romanizes the words, aligns them to the audio and marks the speaker's pauses, translates the pause-marked text, and synthesizes the translation with zero-shot voice cloning.

## Models

| Stage            | Model                                                                                                                       |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Transcription    | [bodhan-ai/indic-transcribe-core](https://huggingface.co/bodhan-ai/indic-transcribe-core)                                   |
| Romanization     | [uroman](https://github.com/isi-nlp/uroman) (rule-based)                                                                    |
| Alignment        | `torchaudio.pipelines.MMS_FA`                                                                                               |
| Translation      | [bodhan-ai/indic-translate](https://huggingface.co/bodhan-ai/indic-translate)                                               |
| Speech synthesis | [multimodalart/higgs-audio-v3-tts-4b-transformers](https://huggingface.co/multimodalart/higgs-audio-v3-tts-4b-transformers) |

The models are downloaded from Hugging Face at run time and are not included here. Each notebook installs its own pinned library versions in its first cell; those cells are the record of the versions used.

## Data

The test set (300 Bengali clips from IndicVoices-ST), the cascade's two outputs and the SeamlessM4T v2 baseline's outputs are published as a gated Hugging Face dataset: [BlandBit/bengali-english-s2st-eval](https://huggingface.co/datasets/BlandBit/bengali-english-s2st-eval). It is for non-commercial research only.

The generator notebooks write, and the evaluation notebooks read, this dataset's layout directly: one folder per config with `metadata.jsonl` and `audio/`. The evaluation notebooks download the configs they need at run time.

The text side of the data is also in [results/datasets/](results/datasets/), without audio, in the format the notebooks used before: the test set's transcripts and references (`testset/`), the SeamlessM4T v2 outputs (`seamless/`), and the cascade's outputs (`batch_ivst02/cascade/`) with its per-stage files (`batch_ivst02/`: transcription, word alignment, pause and prosody marking, translation, synthesis).

The evaluation results are in [results/evaluation/](results/evaluation/): one folder per metric (ASR-BLEU and chrF++, BLASER 2.0, UTMOSv2, speaker similarity, AutoPCP, pause preservation), each with per-clip scores (`references.jsonl`) and corpus scores and settings (`manifest.json`).

## License

The code is under the MIT License and the reports and evaluation results under CC BY 4.0. Third-party audio, models and datasets keep their own terms. See [LICENSE](LICENSE); to cite this work, see [CITATION.cff](CITATION.cff).
