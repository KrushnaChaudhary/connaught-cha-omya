# Synthetic dialogue

Connaught Cha Omya uses original scripts performed by synthetic character voices.
The delivered game contains pre-rendered MP3s. No live inference or user microphone
is used. No reference recording of an identifiable person was supplied.

Speech was generated offline with [Kenpath Svara TTS v1](https://huggingface.co/kenpath/svara-tts-v1)
using the [Q4_K_M GGUF conversion](https://huggingface.co/mradermacher/svara-tts-v1-GGUF).
The model card lists the [Apache 2.0 licence](https://www.apache.org/licenses/LICENSE-2.0).
Audio tokens were decoded with [SNAC 24 kHz](https://huggingface.co/onnx-community/snac_24khz-ONNX).
Casting and post-production use role-specific pitch, formant, tempo and intonation.
Model weights, production tools and datasets are not part of this distribution.
