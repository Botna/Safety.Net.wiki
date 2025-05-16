The following is the paths that the Maui Camera View Handler takes to instantiate and setup the camera, and start recording.

This is executed from directly calling `CameraView.StartRecordingAsync` without `starting the camera first`.   This is the default "Navigate to the page with a camera preview and immediately start recording" flow.    This user flow will be initiated by the Foreground service as well, as the user will not be able to interact with the App to `start` the recording.

