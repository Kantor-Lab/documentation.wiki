<details open>
<summary> Sources</summary>
<br>

* [Getting Started -- https://docs.luxonis.com/projects/hardware/en/latest/pages/guides/getting-started-with-poe/](https://docs.luxonis.com/projects/hardware/en/latest/pages/guides/getting-started-with-poe/)
* [Code Samples -- https://docs.luxonis.com/projects/api/en/latest/tutorials/code_samples/](https://docs.luxonis.com/projects/api/en/latest/tutorials/code_samples/)
* [Experiments](https://github.com/luxonis/depthai-experiments)
* [Calibration Documentation](https://docs.luxonis.com/en/latest/pages/calibration/)
* [calibration Video](https://www.youtube.com/watch?v=nD0hy9164p8) -- _useful, some terminal commands are illegible or old_
</details>

## TODO
* Deploy Custom Models: (1) [RAFT-Stereo](https://github.com/princeton-vl/RAFT-Stereo) or (2) [CREStereo](https://github.com/megvii-research/CREStereo)
  - [Depth-AI Guide](https://docs.luxonis.com/en/latest/pages/model_conversion/#converting-model-to-myriadx-blob)
  - **very useful guide** for model conversion: [https://github.com/pcb9382/StereoAlgorithms](https://github.com/pcb9382/StereoAlgorithms)
* running in ROS
* launching multiple cameras in ROS

## Driver Installation
```bash
git clone https://github.com/luxonis/depthai
cd depthai
# to pull the calibration submodule and other stuff
git submodule update --init --recursive
```

## Example
```bash
# inside the depthai folder
python3 depthai_demo.py --help
python3 depthai_demo.py -s [OTHER_OUTPUT_TYPES]
      -s {nnInput,color,left,right,depth,depthRaw,disparity,disparityColor,rectifiedLeft,rectifiedRight}
```

## Calibration
* [Charuco Calibration Board](https://github.com/luxonis/depthai/blob/2402db26408da6a122d9ae9ae646b0d96ea7e1d9/charuco_11x8.pdf) (on laptop screen or printed)

```bash
python3 calibrate.py --help
# python3 calibrate.py -s [SQUARE_SIZE_IN_CM] -brd [BOARD] -db
# default board from repo, (assuming 2.35cm)
python3 calibrate.py -s 2.35 -brd bw1098obc -db -ih
```
```
> Arguments description from `python3 calibrate.py --help`
* -s:   Square size of calibration pattern used in centimeters. Default: 2.0cm.
* -brd: BW1097, BW1098OBC 
        Board type from resources/depthai_boards/boards (not case-sensitive). Or path to a custom .json
        board config. Mutually exclusive with [-fv -b -w]
* -db:  Calculates the -ms parameter automatically based on aspect ratio of charuco board in the repository
* -ih:  Invert horizontal axis of the camera for the display, i.e. moving board to the left also moves left on display
```
<video src='' width=180/>

[![Watch the video](http://i3.ytimg.com/vi/nD0hy9164p8/hqdefault.jpg)](https://www.youtube.com/watch?v=nD0hy9164p8)

## Custom Model Deployment
 