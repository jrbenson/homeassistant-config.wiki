The Amcrest POE cameras provide a good integration of their camera feeds into Home Assistant and provide decent motion sensor reporting times.

## Installation
The RTSP rendering of the camera feed requires ffmpeg to be installed:
```bash
sudo apt install ffmpeg -y
```

And ffmpeg's location must be included in configuration.yaml
```yaml
ffmpeg:
  ffmpeg_bin: /usr/bin/ffmpeg
```