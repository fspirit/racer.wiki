The idea is the following:

Create "dataset recorder" node. It should subscribe for commands from joystick controller node (`/data_recording_status`) and to `/actuators`.
It should read from camera directly with

```
from jetcam.csi_camera import CSICamera

camera = CSICamera(width=224, height=224, capture_width=1080, capture_height=720, capture_fps=30)

image = camera.read()
```

And put all the data into some format which can be easily used to corresponding DL lib (torch/TF).