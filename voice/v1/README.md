# Voice guidance, v1

The iPhone app downloads these two files the first time someone turns on voice guidance, then speaks directions on the phone with them. It checks each file's size and SHA-256 (below, and pinned in the app) before using it. Until they arrive, the app speaks with the iPhone's own voice.

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| `model.int8.onnx` | 24370878 | `0ba1e21eda9c8bcc4a70ada7e0d27fefc9ba775aaa037547248ec71f9a3d9b7d` |
| `voices.bin` | 3276800 | `d520519c4a3519d44fcfcd943ed0b1e3c5da5cee0eea501d922fac1a93cd24dc` |

**Never change or delete these files.** Phones that already shipped look for exactly these bytes at exactly this path. A new voice goes in a new folder (`voice/v2/`) with an app update that points to it.

KittenTTS Nano 0.8 (int8) by KittenML, packaged for sherpa-onnx by the k2-fsa contributors, under the Apache License 2.0 ([LICENSE-Apache-2.0.txt](LICENSE-Apache-2.0.txt)).

- https://huggingface.co/KittenML/kitten-tts-nano-0.8-int8
- https://github.com/k2-fsa/sherpa-onnx/releases/tag/tts-models
