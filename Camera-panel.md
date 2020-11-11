# Camera panel
## Status
* Web - **Implemented**
* ROS - **Partially implemented**
## Documentation
* Topic: `/d400/color/image_raw/compressed`
* Message type: `sensor_msgs/CompressedImage`
* Image parameters:
  * Compression - **JPEG** (also PNG but not tested)
  * Expected aspect ratio - **16/9**

Receiving data from camera and rendering received images are not synchronized. Depends on browser and environment config web app renders image more frequently than 30FPS.