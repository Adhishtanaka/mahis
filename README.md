# Mahis: a small Sinhala voice for Piper

A 20 MB Sinhala text-to-speech model with two voices, `me` and `her`. Each has a normal, happy, sad and angry version. It runs offline on a CPU, and on my M2 Mac it makes a minute of speech in about two seconds.

It is fine-tuned from [Piper's Sinhala voice](https://huggingface.co/datasets/rhasspy/piper-checkpoints/tree/main/si/si_LK/google/medium) using [train_piper.ipynb](train_piper.ipynb).

## Whose voices these are

The voices belong to Thiramithu Kulasooriya and Niveesha Nandasena. The real voice recordings used in training belong to Adhishtanaka Kulasooriya and Niveesha Vihangana. They are all real people, so please don't use this model to harm them or anyone else. That means no impersonating them, no scams or fake recordings, no harassment, and no sexual or hateful content in their voices. If you share audio made with it, say that it is AI-generated.

## Samples

Every clip came straight out of the 20 MB model. Each line is written to fit its mood, and both voices say the same four lines so you can compare them.

| Speaker | `-s` | Listen | Text | Meaning |
|---|---|---|---|---|
| `me` | 0 | [play](samples/me.mp3) | හෙට උදේ අටට කෝච්චිය තියෙනවා. අපි හතහමාරට ස්ටේෂන් එකට යමු. | The train is at eight tomorrow morning. Let's get to the station at half past seven. |
| `me_happy` | 1 | [play](samples/me_happy.mp3) | ෂා! මේ තෑග්ග මටද? හරිම ලස්සනයි! ගොඩක් ස්තූතියි! | Wow! Is this present for me? It's beautiful! Thank you so much! |
| `me_sad` | 2 | [play](samples/me_sad.mp3) | මම විභාගෙ ෆේල් වුණා. මෙච්චර මහන්සි වෙලත් වැඩක් වුණේ නෑ. | I failed the exam. All that hard work was for nothing. |
| `me_angry` | 3 | [play](samples/me_angry.mp3) | මට කතා කරන්න එන්න එපා! ඔයා නිසා ඔක්කොම විනාස වුණා! යනවා මෙතනින්! | Don't you come talking to me! Everything is ruined because of you! Get out of here! |
| `her` | 4 | [play](samples/her.mp3) | හෙට උදේ අටට කෝච්චිය තියෙනවා. අපි හතහමාරට ස්ටේෂන් එකට යමු. | The train is at eight tomorrow morning. Let's get to the station at half past seven. |
| `her_happy` | 5 | [play](samples/her_happy.mp3) | ෂා! මේ තෑග්ග මටද? හරිම ලස්සනයි! ගොඩක් ස්තූතියි! | Wow! Is this present for me? It's beautiful! Thank you so much! |
| `her_sad` | 6 | [play](samples/her_sad.mp3) | මම විභාගෙ ෆේල් වුණා. මෙච්චර මහන්සි වෙලත් වැඩක් වුණේ නෑ. | I failed the exam. All that hard work was for nothing. |
| `her_angry` | 7 | [play](samples/her_angry.mp3) | මට කතා කරන්න එන්න එපා! ඔයා නිසා ඔක්කොම විනාස වුණා! යනවා මෙතනින්! | Don't you come talking to me! Everything is ruined because of you! Get out of here! |

## Use it

```sh
pip install piper-tts
python3 -m piper_tts -m voice/mahis.onnx -s 5 -f out.wav -- "ආයුබෝවන්!"
```

`-s` is the speaker number from the table. Keep `mahis.onnx.json` next to the model, because Piper needs both files.

## Size

| | |
|---|---|
| Model file | 20.4 MB |
| Config file | 5 KB |
| Parameters | about 19 million |
| Weights | nearly all 8-bit |
| Peak memory while speaking | about 210 MB, including Python |
| Output | 22,050 Hz mono |

The notebook also exports a full-precision version of about 77 MB. The 8-bit weights save disk space and download time, but they are expanded again when the model loads, so don't expect them to save memory.

## Benchmarks

Measured on an Apple M2 with 16 GB of memory, CPU only, with Piper 1.9.2, ONNX Runtime 1.32.0 and Python 3.11.

| Text | Audio | Time to generate | First sound | Speed |
|---|---|---|---|---|
| 9 characters | 0.8 s | 0.02 s | 0.02 s | about 33x real time |
| 71 characters | 4.2 s | 0.13 s | 0.03 s | about 32x real time |
| 359 characters | 21.2 s | 0.64 s | 0.03 s | about 33x real time |

These use the `me` speaker. I ran each text 20 times, took the median, then did the whole thing again and averaged the two. The other speakers run at 28x to 35x. Loading the model takes about 0.2 seconds, once.

This only measures speed. I haven't scored how natural or accurate the speech is, or tested slower machines such as a Raspberry Pi. For quality, trust your ears and the samples.

## Training

Training took 15 hours on an L4 GPU in Google Colab. The data was 4,064 clips, a little over 4 hours of speech:

| Speaker | Clips | Minutes |
|---|---|---|
| `me` | 1,301 | 78 |
| `me_happy` | 252 | 15 |
| `me_sad` | 248 | 14 |
| `me_angry` | 232 | 12 |
| `her` | 1,315 | 86 |
| `her_happy` | 247 | 15 |
| `her_sad` | 253 | 17 |
| `her_angry` | 216 | 12 |
| Total | 4,064 | 249 |

## Limitations

The emotions are the weak spot. The happy, sad and angry versions don't always sound as strong as the words, and angry is the least convincing. Each mood had only 12 to 17 minutes of training audio, so that is the likely cause, and more recordings should help.

It also helps to write text that fits the mood. Short, sharp sentences suit angry better than long ones. If you just need clear speech, use the normal `me` and `her` voices, which had over an hour of audio each.

## Train your own

Open [train_piper.ipynb](train_piper.ipynb) in Google Colab with an L4 or T4 GPU and about 3 GB free in Google Drive. It expects the clips from an earlier notebook, which isn't in this folder. Expect a run of about 15 hours on an L4 with this much data, and longer on a T4. It backs up to Drive every 30 minutes and picks up where it stopped.

## License

Non-commercial use only. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
