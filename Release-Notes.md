## Critical Changes ##
These are modifications since the previous release that require changes in your calls to the binding.

### 0.10.0 ###
* Optional ContentType argument in endpoint calls currently does nothing.  The contentType parameter was removed, but the argument is being kept in the event of a change.  RosetteFile does accept ContentType for defining the file contents, but the other methods use "application/json" as the Content-Type.


## Internal Changes ##
These changes should not require modifications to your bindings calls, but represent major internal changes, often correlating to Rosette API functional changes indicated [here](https://developer.rosette.com/features-and-functions#introduction).


### 0.10.0 ###
* Changed file handling from base64 encoding to multipart
* Code was refactored into 1:1 class to file
* Unit tests revamped to use MockHttp and provide better coverage

