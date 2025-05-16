The following is the paths that the Maui Camera View Handler takes to instantiate and setup the camera, and start recording.

This is executed from directly calling `CameraView.StartRecordingAsync` without `starting the camera first`.   This is the default "Navigate to the page with a camera preview and immediately start recording" flow.    This user flow will be initiated by the Foreground service as well, as the user will not be able to interact with the App to `start` the recording.


## Maui Camera View - StartRecordingAsync
Appropriate when i want to start the camera and immeidately start recording.
* Maui Camera View Constructor
  * InitDevice
* StartRecordingAsync 
  * OpenCamera -> Initiates Delayed callback using `MyCameraStateCallback`

Sometime later, via Callback

* MyCameraStateCallBcak
  * StartPreview
    * CreateCapturesSession -> Iniiates DelayedCallback using `PreviewCaptureStateCallback`

Sometime later, via callback

* PreviewCaptureCallback
  * UpdatePreview -->We actually start recording data here.



## StopRecordingAsync is initiated
Appropriate when i want to stop the recording, but then reset up the cameras in a `preview` state.
* StopRecordingAsync
  * StartCameraAysnc
    * StopCamera
    * OpenCamera -> Initiates delayed callback using `MyCameraStateCallback`

Sometime later, via callback
* MyCameraStateCallBcak
  * StartPreview
    * CreateCapturesSession -> Iniiates DelayedCallback using `PreviewCaptureStateCallback`

Sometime later, via callback

* PreviewCaptureCallback
  * UpdatePreview -->We flag `IsRecording` is false, so we dont start recording.


## StopCamera is initiated
Appropriate when i want to stop recording and not re-initialize the camers (aka leaving the recording preview page).
* tears down camera