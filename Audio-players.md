Wavesurfer.js looks reasonable: https://wavesurfer-js.org/docs/methods.html 

Would also need to be able to record.... Looks possible. e.g. https://developers.google.com/web/updates/2016/01/mediarecorder . Could either use separate recording and playback mechanisms or try to combine..... 

Would it be possible to create a loop?? Some kind of buffer??

There's a buffer for playback - see e.g. https://developer.mozilla.org/en-US/Apps/Fundamentals/Audio_and_video_delivery/buffering_seeking_time_ranges

Might be possible to stream to player - something like socket.io - emit / buffer /play