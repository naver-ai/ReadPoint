# ReadPoint

**Small Vision-Language Models Are Fast Self-Checking Pointing Decision Models**<br>
NAVER Cloud AI

[[Project page]](https://naver-ai.github.io/ReadPoint/) [[Paper]](https://arxiv.org/abs/2611.38866) [[Models: 0.8B](https://huggingface.co/naver-ai/ReadPoint-0.8B) · [2B](https://huggingface.co/naver-ai/ReadPoint-2B)] [[Colab]](https://colab.research.google.com/drive/1K4effJ6kBJuBQZpUgbJhOj67ApsVhVfZ) [[Demo]](https://huggingface.co/spaces/hugging-apps/readpoint) [Full code: coming soon]

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1K4effJ6kBJuBQZpUgbJhOj67ApsVhVfZ)

A VLM that points writes a coordinate digit by digit. Every prefix of those digits is known in advance, so one forward
pass can read the probability of each next digit, and with it the probability of every point. Read this way, a VLM is a
pointing decision model: as accurate as the point it writes, 2.4&ndash;2.8&times; faster, and with a confidence. Training
on boxes as sets that hold the answer adds 1.9&ndash;4.4 pp of accuracy for twelve VLMs, and a self-check tells an agent
when to act. At a Raspberry Pi 5's speed, our 0.8B model reaches 11.0 of 80 drone targets, against at most 4.7.

<p align="center"><img src="docs/assets/anim/readout.gif" width="100%" alt="Animation: a VLM writes its point token by token; read as a decision model, all 222 digit prefixes give the probability of every point in one forward pass, with a self-check"></p>
<p align="center"><sub>The real read of our Qwen3.5-2B decision model on one DroneCATS frame: ten passes to write the point, one to read every point's probability and the self-check.</sub></p>

<p align="center"><img src="docs/assets/videos/drone_speed.gif" width="100%" alt="Drone simulator, one moving car: the 0.8B JSON writer at its L40S time and at its Raspberry Pi 5 time, and our 0.8B decision model at its Pi 5 time"></p>
<p align="center"><sub>At a Raspberry Pi 5's decision speed, the 0.8B JSON writer loses the car (middle); our 0.8B decision model reaches it (right). Left: the same writer at GPU speed.</sub></p>

## Code and models

The trained adapters are on Hugging Face: [ReadPoint-0.8B](https://huggingface.co/naver-ai/ReadPoint-0.8B) and
[ReadPoint-2B](https://huggingface.co/naver-ai/ReadPoint-2B), each with a minimal one-file reader (`fast_read.py`). The
[Colab notebook](https://colab.research.google.com/drive/1K4effJ6kBJuBQZpUgbJhOj67ApsVhVfZ) runs it end to end on a free T4. The code (the read engine, the training recipe, the evaluation and the
Raspberry Pi 5 tools) will be released in this repository.

## License

The adapter weights and `fast_read.py` are released under CC BY-NC 4.0 (see the model cards). The license of the full code will be
announced with the code release.

## Citation

```bibtex
@misc{kim2026readpoint,
  title  = {Small Vision-Language Models Are Fast Self-Checking Pointing Decision Models},
  author = {Kim, Geewook},
  year   = {2026},
  url    = {https://naver-ai.github.io/ReadPoint/}
}
```
