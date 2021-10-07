# My Problem
When running handbrake (using the x265 encoder), I found that setting the `--encopts threads=2` was not working, and it was smashing all 8 cores of my CPU.  Previously (using the x264 encoder) , the CPU load was limited to 200% (rather than the >700% with x265).  I like to run with less threads as I don't care about how long it takes, but I don't like my CPU running super hot, with the fans making a terrible noise.

Looking online I figured out that the threads option is not supported for x265,  and a close inspection of the output gives:
```
encx265: unknown option 'threads'
```

# Solution
Since I couldn't fix the problem in Handbrake, and I was running the HandbrakeCLI from Python, I ended up with the following solution (cut down so you can see the important bits):

```python
import subprocess
import signal

DUTY_CYCLE = 0.3

cmd = [ "HandbrakeCLI, "--input", str(srcpath), "--output", str(outputpath)] # Add what ever options you need here
p = subprocess.Popen(cmd)
while p.poll() is None:
        p.send_signal(signal.SIGSTOP)  # stop the process
        time.sleep((1 - DUTY_CYCLE))
        p.send_signal(signal.SIGCONT)  # resume the process
        time.sleep(DUTY_CYCLE)
```
**Boom!** No more CPU getting smashed, an adjustable "duty cycle" (that I have actually made such that I can update `DUTY_CYCLE` in a separate thread via MQTT), and no more fans trying to take off. Note that `DUTY_CYCLE` should be a number greater than zero and less than 1.

I don't think this will work on Windows (because Windows), but I can confirm it works on both MacOS and Linux.