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

## License

The code is under the MIT License and the reports under CC BY 4.0. Third-party audio, models and datasets keep their own terms. See [LICENSE](LICENSE); to cite this work, see [CITATION.cff](CITATION.cff).
