# MyBoard Voice

MyBoard কিবোর্ডের অফলাইন বাংলা ভয়েস টাইপিংয়ের ফাইল। এখান থেকে কিছু হাতে নামাতে হবে না: MyBoard-এর সেটিংসে **ভয়েস টাইপিং → নামান** চাপলে অ্যাপ নিজেই ফোনের উপযোগী ফাইলটি [Releases](../../releases) থেকে নিয়ে নেয়।

Files for offline Bangla voice typing in the MyBoard keyboard. The app downloads the one for the phone from the [releases](../../releases) when the user asks for it, and checks its SHA-256.

| File | Phone |
|---|---|
| `voice-bn-1-arm64-v8a.zip` | 64 bit ARM (most phones) |
| `voice-bn-1-armeabi-v7a.zip` | 32 bit ARM |
| `voice-bn-1-x86_64.zip` | emulator |

## কী আছে / Contents

- `libsherpa-onnx-jni.so`: [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) 1.12.20 (Apache-2.0) with ONNX Runtime (MIT)
- `encoder.onnx`, `decoder.onnx`, `joiner.onnx`, `tokens.txt`: [vosk-model-small-streaming-bn](https://huggingface.co/alphacep/vosk-model-small-streaming-bn) by Alpha Cephei (Apache-2.0). The encoder and joiner were converted to 8 bit to make them smaller.

`make.py` makes exactly these files from the original downloads.
