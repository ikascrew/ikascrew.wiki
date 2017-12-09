

# Install

ikascrew uses opencv.
opencv is used by gocv,so please create this environment first.

https://github.com/hybridgroup/gocv


# Installation error such as opencv

<pre>
"exec: "gcc": executable file not found in %PATH%"
</pre>

<pre>
github.com/ikascrew/ikascrew/vendor/github.com/ikascrew/go-opencv/opencv
In file included from ..\vendor\github.com\ikascrew\go-opencv\opencv\cluster.go:7:0:
./opencv.h:10:10: fatal error: opencv/cv.h: No such file or directory
 #include <opencv/cv.h>
          ^~~~~~~~~~~~~
compilation terminated.
</pre>