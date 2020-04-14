> "The best monitoring requires no user intervention."
> 
> --Raj

## Requirements
1. Self monitoring
2. Self healing
3. Audit trails
4. No outbound access
5. Low overhead (< 2% for a micro instance in AWS)
6. Self defending (fix tampered code)

SuPragma does not allow outbound access. As such, alerts (emails and text messages) must be sent through clients who periodically poll the server.

## The software monitors the following
1. CPU
2. Memory
3. Disk
4. Network

The software tracks the running averages of these values and if an anomaly is detected a record is created which is sent out to all members of the crew. Developers of the monitoring tool shall be wary of sending out false positives to prevent alert fatigue. To receive an alert shall be a rare event (no more than once a month). The system must automatically resolve the issue (reset a process, reboot, etc.) and the mitigation shall be logged and easily available for anyone in the crew to see.

![Alert fatigue is real y'all! I'm so tired...](https://i.imgur.com/4hEJ3hG.jpg)