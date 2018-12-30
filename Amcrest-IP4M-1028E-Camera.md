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

## Feed
The RTSP streaming URL for the cameras will follow the pattern:
rtsp://admin:password@xxx.xxx.x.xxx:554/cam/realmonitor?channel=1&subtype=0

## Setup
A Chrome plugin/app is available to drive the web interface for the cameras. Just enter the ip of the camera into this app to access the control panel for the camera. The logo overlay can be turned off and the frame rate dropped and other image settings adjusted as needed.

## References
https://drive.google.com/file/d/1PRNUUiC_nHhV17DgrnpFXwwMV3-El_ra/view