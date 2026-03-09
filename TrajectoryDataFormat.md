# Trajectory Data Format

This document defines the unified data format for trajectory data provided.

## Metadata

| Name | discription | Unit |
| ----- | ----------- | --- |
| datasetName | Dataset name | - |
| siteName | Site name | - |
| recordingDate | Recording date of the file (yyyy:mm:dd) | - |
| weekDay | The day in week day | - |
| localWeather| Weather records for the day the location was taken | - |
| recordingTime | Recording time of the file (hh:mm) | - |
| recordingFrameRate | Frame rate of the drone video used to extract the trajectories | Frames Per Second |
| totalFrames | Total number of frames in the file | - |
| duration | Duration of the file | second |
| map | Bird's-eye view map corresponding to the site | - |
| laneRange | Marked lane areas, if any | pixel |

The coordinate relationship between the provided trajectory position and the base map is shown in the figure.

![boundingbox](img/img_corr.jpg)

## Formate

| Name | discription | Unit |
| ---- | ----------- | ---- |
| frameNum | Frame number of the vehicle waypoint captured at 30 frames per second | - |
| carId | Vehicle unique identifier that remains consistent for all vehicle waypoints across the entire video | - |
| laneId | Lane id that the vehicle center position falling in | - |
| carCenterX | Pixel x-coordinate of vehicle bounding box center point | pixel |
| carCenterY | Pixel y-coordinate of vehicle bounding box center point | pixel |
| boundingBox1X | Pixel x-coordinate of vehicle bounding box vertex 1 | pixel |
| boundingBox1Y | Pixel y-coordinate of vehicle bounding box vertex 1 | pixel |
| boundingBox2X | Pixel x-coordinate of vehicle bounding box vertex 2 | pixel |
| boundingBox2Y | Pixel y-coordinate of vehicle bounding box vertex 2 | pixel |
| boundingBox3X | Pixel x-coordinate of vehicle bounding box vertex 3 | pixel |
| boundingBox3Y | Pixel y-coordinate of vehicle bounding box vertex 3 | pixel |
| boundingBox4X | Pixel x-coordinate of vehicle bounding box vertex 4 | pixel |
| boundingBox4Y | Pixel y-coordinate of vehicle bounding box vertex 4 | pixel |
| carCenterXm | x-coordinate of vehicle bounding box center point | meter |
| carCenterYm | y-coordinate of vehicle bounding box center point | meter |
| boundingBox1Xm | x-coordinate of vehicle bounding box vertex 1 | meter |
| boundingBox1Ym | y-coordinate of vehicle bounding box vertex 1 | meter |
| boundingBox2Xm | x-coordinate of vehicle bounding box vertex 2 | meter |
| boundingBox2Ym | y-coordinate of vehicle bounding box vertex 2 | meter |
| boundingBox3Xm | x-coordinate of vehicle bounding box vertex 3 | meter |
| boundingBox3Ym | y-coordinate of vehicle bounding box vertex 3 | meter |
| boundingBox4Xm | x-coordinate of vehicle bounding box vertex 4 | meter |
| boundingBox4Ym | y-coordinate of vehicle bounding box vertex 4 | meter |
| heading | Vehicle waypoint heading relative to the image coordinate X-axis | Degrees (360 in total) |
| course | Vehicle waypoint heading relative to the global North | Degrees (360 in total) |
| speed | Vehicle waypoint speed | Meters per second |
| objClass | Vehicle type, -1 is undifferentiated, 0 is car, 1 is taxi, 2 is bus, 3 is truck, 4 is motorcycle, 5 is pedestrian | - |
| carCenterLon\* | Global longitude of vehicle bounding box center point | Degrees |
| carCenterLat\* | Global latitude of vehicle bounding box center point | Degrees |


The vehicle’s bounding box and corresponding points are marked as follows.

![boundingbox](img/boundingbox.jpg)


## Intermediate variables

If available, these data will be provided.

|label | discription |
|------| ----------- |
| imgLon\*1, imgLat\*1 | The latitude and longitude coordinates of the corner point 1 of the map |
| imgLon\*2, imgLat\*2 | The latitude and longitude coordinates of the corner point 2 of the map |
| imgLon\*3, imgLat\*3 | The latitude and longitude coordinates of the corner point 3 of the map |
| imgLon\*4, imgLat\*4 | The latitude and longitude coordinates of the corner point 4 of the map |
| pix2meter | The conversion factor k of the pixels of the bird eye view map to meters，k pixel = 1 meter |

# Items included in existing datasets

1 means it can be obtained in the data, 0.5 means it can be obtained after processing, and 0 means it is not included

| Feature           | Citysim | UTE | NGSIM | pNUMA | INTERACTION | ZEN | ROCO | SIND | DLP | I-24 MOTION | 100NDS | highD | inD | roundD |
|-------------------|:-------:|:---:|:-----:|:-----:|:-----------:|:---:|:----:|:----:|:---:|:-----------:|:------:|:-----:|:---:|:------:|
| frameNum            | 1 | 1 | 1 | 1 | 1 | - | 1 | - | - | 1 | - | 1 | 1 | 1 |
| laneId              | 1 | 1 | 0 | 0 | 0 | - | 0 | - | - | 0.5 | - | 1 | 1 | 1 |
| carId               | 1 | 1 | 1 | 1 | 1 | - | 1 | - | - | 1 | - | 1 | 1 | 1 |
| CenterPositionMeter | 1 | 1 | 1 | 0.5 | 1 | - | 1 | - | - | 1 | - | 1 | 1 | 1 |
| CenterPositionPixel | 1 | 1 | 0 | 0 | - | - | 0 | - | - | 0 | - | 1 | 1 | 1 |
| boundingBox         | 1 | 1 | 1 | 0 | 1 | - | 1 | - | - | 1 | - | 1 | 1 | 1 |
| heading             | 1 | 0 | 0 | 0.5 | 1 | - | 1 | - | - | 0 | - | 0 | 1 | 1 |
| course              | 1 | 1 | 0.5 | 0 | 0 | - | 0 | - | - | 0 | - | 0.5 | 1 | 1 |
| speed               | 1 | 1 | 1 | 1 | 1 | - | 1 | - | - | 0 | - | 1 | 1 | 1 |
| objClass            | 0 | 0 | 1 | 1 | 1 | - | 1 | - | - | 1 | - | 1 | 1 | 1 |
| carCenterLat&Lon    | 1 | 0 | 0 | 1 | 0 | - | 1 | - | - | 0 | - | 0 | 1 | 1 |
