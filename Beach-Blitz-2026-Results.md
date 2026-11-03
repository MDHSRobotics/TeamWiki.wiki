# Beach Blitz 2026

## Match Results

| Match     | Result | Notes|
|:-------------:|:--------------:|:-----------|
| Q2 | Won | |
| Q11 | Won | 1. Our robot was disabled for the first 40 seconds or so because Network Tables were not connected. The field officials did not notice our "Thumbs Down" before the match started. Connection was eventially established early in the teleop phase.<br>2. Limelight mount broke later in the match and scratched lens |
| Q20 | Lost | After the previous match, the scratched Limelight was replaced with a new one but it was not configured properly so it did not work at all during this match. Consequently, driving and shooting were impaired.|
| Q26 | Lost | The original scratched Limelight was re-installed but it must not have been fully connected because the Limelight was not detected at all during the match. Also, I think that the Limelight mount broke again during this match. |
| Q32 | Won | Driving was erratic and unresponsive. After the match it was discovered that a screw was missing on one of the swerve modules |
| Q37 | Lost | |
| Q48 | Lost | A poor battery affected performance |
| Q53 | Lost | The battery became disconnected about half way through the match |
| Q58 | Won | Robot worked well; we played defense (but our alliance received 65 penalty points) |
| Q64 | Won | 1. Played a great match<br>2. Minor issue: during the match, the USB camera fell out of its mount because it had just been taped in. The camera was retrieved from the field after the match. |

Final rank: 27th out of 42. Did not get selected for playoffs.

## Videos

[Click here to find videos of all 10 of our matches](https://drive.google.com/drive/folders/1lPU7NYyaMjfETAXJkuRePEwpD9L4jTCE?usp=sharing)

## Log Files

This is the first competition that we've ever recorded detailed log files that contain valuable information about the state of the robot throughout each match. Using the AdvantageScope tool, we can replay, visualize, and inspect the behavior of the robot and its subsystems. Some of the information included in the log file includes:
- Robot position and orientation
- Detected apriltags
- Velocity of motors (shooter, intake, etc.)
- Buttons pressed on the PS4 and Xbox controllers
- Brownouts and other warnings

[Click here to find log files for all 10 of our matches](https://drive.google.com/drive/folders/1NfsmngnS86lYCqiXNC5ywT1T1Qr59XLb?usp=sharing)

Note that the log files are incomplete (missing robot pose) for the first four matches due to a systemcore bug. We implemented a workaround prior to Q32 so log files starting with that match are complete (and very useful!).


## Software Notes

- We struggled getting the USB camera to stream video to the driver's laptop. It turned out that there is a systemcore bug that requires it to be plugged into USB port 1. Video streaming finally worked by the last match.
- Did not try any fancy auto commands.
- We've had to make a lot of software changes over the past couple of months to migrate from the RoboRIO to the SystemCore but it was worth it because we'll be way ahead of most teams going into the 2027 season.
