# Embedded Linux / IoT + AWS IoT Roadmap

My 5-month placement roadmap to become ready for Embedded Software, Firmware, IoT, Embedded Linux and Edge/IoT Platform roles.

## Progress

### Day 1 - 28 Dec 2026
- Installed VirtualBox
- Installed Ubuntu Server 26.04.1 LTS in VirtualBox
- Logged into Ubuntu Server
- Practised basic Linux commands: whoami, pwd, ls, ls -l, mkdir, cd, touch, echo, cat
- Created cloud-roadmap folder and day1.txt file
- Created this GitHub repository

### Day 2 - 29 Dec 2026
- Fixed route: Embedded Linux / IoT-Edge Firmware + AWS IoT
- Day 1 Linux/GitHub work counts as foundation for this route
- Practising Linux file commands: cp, mv, rm, grep, find

### Day 3 - 30 Dec 2026
- Learned Linux file permissions: r = read, w = write, x = execute
- Practised ls -l, chmod 600, chmod 644
- Made hello.sh executable with chmod +x and ran it

### Day 4 - 1 Jan 2027
- Learned log files, grep search, and pipe |
- Practised cat, grep WARNING, wc -l on temp.log
- Made first C program sensor.c, compiled with gcc, warned when motor temperature crossed 35 C

### Day 5 - 1 Jan 2027
- Learned Linux processes, PID, background jobs
- Practised ps aux, grep, sleep &, jobs, kill
- Made motor.c using int and float variables for RPM and current

## Goal
Build strong Embedded C, Linux, ESP32/STM32, FreeRTOS, MQTT and AWS IoT skills with two polished projects:
1. ESP32-S3 motor condition-monitoring system sending vibration, temperature, current and RPM data to AWS IoT Core with dashboard and alerts
2. OTA update / data-logger project with cloud sync
