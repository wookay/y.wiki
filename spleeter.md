* https://github.com/deezer/spleeter

* https://github.com/deezer/spleeter/releases

```
$ ls pretrained_models/5stems
checkpoint
model.ckpt-2092200.data-00000-of-00001
model.ckpt-2092200.index
model.ckpt-2092200.meta

spleeter separate -i intro.mp3 -o audio_output -p spleeter:5stems-16kHz
```