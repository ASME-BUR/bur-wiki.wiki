All of our software runs on Robotics Operating System (ROS), specifically ROS2 Humble. Running ROS2 Humble, however, requires having a way to run Linux, namely Ubuntu 22.04, on your computer.

Fortunately, there are various ways to run Linux on non-Linux OSes using virtual machines. In our case, based on what kind of computer you have, we recommend the following:

1. **Windows**: Windows Subsystem for Linux (WSL)

    * You can either install this via the Microsoft Store (look for Ubuntu 22.04.[some #] LTS), or [via CLI](https://learn.microsoft.com/en-us/windows/wsl/install)

2. **MacOS**: VMware Fusion

    * Follow this tutorial: https://www.youtube.com/watch?v=kDosGTdwqO0 

    * Note: Which Ubuntu disk image gets used in the installation depends on what kind of Mac you have! ARM Macs (M1 or later) should use the [“64-bit ARM (ARMv8/AArch64) server install image”](https://cdimage.ubuntu.com/releases/22.04/release/), which does involve some extra steps for actually getting a desktop GUI set up; Intel Macs should use the [“64-bit PC (AMD64) desktop image”](https://releases.ubuntu.com/jammy/), which comes with the desktop GUI pre-installed.

More details here: [Google Slides - ROS/Ubuntu Installation](https://docs.google.com/presentation/d/1adnwoK_9VrbXzqb-5n2TwOU9jPvkOE-BH8inN7s8Q1w)