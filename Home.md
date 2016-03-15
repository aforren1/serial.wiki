Welcome to the serial wiki!

Notes on Mac (away right now):
use R.version$platform to distinguish windows, osx, linux...
dev_info <- system('ls /dev/tty.*', intern = TRUE)
regmatches(dev_info, regexpr("(?:tty).*", text = dev_info))
