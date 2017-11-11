Welcome to the CarND-Extended-Kalman-Filter-Project wiki!

# Code Scoping
The main data structure created is `uWS::Hub h;`
* Hub of the `uWebSocketIO`

The main loop contains a lot of function definitions for various "states" of `h`

The dominant chunk of the code is for the state `h.onMessage` 
* The received message contains a `json` data structure. When parsed, the data structure yields `events` and `measurement packages`. The measurement package is sent to `EKF processing` that we write.
* The results of EKF processing, along with RMSE analysis from tools is packaged back into a json data structure and sent back on the uWS.

Finally it check if port 4567 is open and then calls `h.run()` ... which may be an inifinite loop.