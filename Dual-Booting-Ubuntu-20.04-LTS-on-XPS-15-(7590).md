**First, a bit of a disclaimer:** I DON'T KNOW WHAT I'M DOING 😄 Dual booting your XPS 7590 will void your warranty and may lead to Dell refusing to support if something goes wrong latter down the line. Use your head and make your own decision about whether it is worth it! I don't take any responsibility for any issues that stem from following the below!

This guide runs through how I dual booted my Dell XPS 15 (7590) Windows 10/Ubuntu 20.04 LTS. I found this [guide](https://gist.github.com/estherjk/86381ab10c0bb3a1a9046f7f64b6d1df) very helpful during the process.

## Ensure Windows is up-to-date:
This is done through the **Windows Update** section of the settings App.

![Windows Updater](https://github.com/Spudwick/XPS-15-7590/blob/main/wiki/windows-updater.png)

## Disable Drive Encryption:

Windows drive encryption needs to be turned off to install Ubuntu. This will reduce the security of your data in the case that your laptop is stolen, but unfortunately it is a requirement.
It is turned off from within the `Device Encryption` tab in the Settings app. Click on **Turn Off** and confirm. The decryption process can take quite a while. The page should then look like below.

![Windows Device Encryption](https://github.com/Spudwick/XPS-15-7590/blob/main/wiki/drive-encryption.png)

## Resize the Windows partition:
We next need to resize the Windows partition to make space for Ubuntu to be installed. This is done through the **Create and format hard disk partitions** tool within Control Panel.
Right click on the C: partition, probably the largest partition on the list, and select `Shrink Volume` as below.

![Shrinking C: Partition](https://github.com/Spudwick/XPS-15-7590/blob/main/wiki/windows-disk-shrink.png)

Enter the size you want as the Ubuntu partition here and click `Shrink`. Mine is the 1TB version so I chose to split the drive equally between Windows and Ubuntu.

![Shrink Partition Dialog](https://github.com/Spudwick/XPS-15-7590/blob/main/wiki/disk-shrink.png)

Now we can close the partitions tool, leaving the newly freed-up space as `Unallocated Space`. The Ubuntu installer handles creating the partition and formatting it for us latter.

## Switch Drive to use AHCI:

To allow Ubuntu to see our drive we need to change it to operate using AHCI rather than the default RAID. This is done through the BIOS, however it is important Windows is set to boot in `Safe Mode` prior to changing to ensure there are no issues with drivers.
Windows is configured to boot into `Safe Mode` by typing the below into a terminal with Administrator permissions.
```
 C:\Windows\system32> bcdedit /set {current} safeboot minimal
```
Now reboot your laptop and press **F2** when the Dell splash screen appears. This will drop you in the BIOS.
Navigate to `SATA Operation Mode` and change this to **AHCI**.

![Setting BIOS to AHCI](https://github.com/Spudwick/XPS-15-7590/blob/main/wiki/bios_ahci.png)

You will get a warning when changing this option telling you that it could lead to issues booting the OS. Confirm the change.

Apply the BIOS changes and reboot into Windows (Safe Mode). Open up a Command Prompt with Administrator privilege's again and enter the below to disable `Safe Mode` again.
```
 C:\Windows\system32> bcdedit /deletevalue {current} safeboot
```

Reboot your laptop one more time and you should find Windows operating as before.

## Create your Ubuntu Install Media:

Ubuntu's official guide to creating an install USB from within windows can be found [here](https://ubuntu.com/tutorials/create-a-usb-stick-on-windows#1-overview).

1. Download and install [Rufus](https://rufus.ie/).
2. Insert USB of at least 4GB and run Rufus.
3. Select correct Drive and ISO image. Then ensure `Partion Scheme` is set to **MBR** and `Target System` is set to **BIOS or UEFI**.

![Rufus Setup](https://github.com/Spudwick/XPS-15-7590/blob/main/wiki/rufus-setup.PNG)

4. Hit **Start** and wait for the process to finish.

## Installing Ubuntu:

Shutdown the laptop, insert the Install USB created above and power on.
When the Dell splash screen logo appears press **F12** to enter the Boot Menu. Select your install media from the list and wait for Ubuntu to load.
Select **Install Ubuntu** to begin the install process.

I followed [estherjk's](https://gist.github.com/estherjk/86381ab10c0bb3a1a9046f7f64b6d1df) recommendations here.
1. Select **I don't want to connect to a wi-fi network right now**.
2. Select **Normal Installation**, **Install third-party software for graphics and Wi-Fi hardware and additional media formats** and **Configure Secure Boot** (also entering a password).

![Ubuntu Install, Updates and Other Software](https://github.com/Spudwick/XPS-15-7590/blob/main/wiki/updates-and-software.png)

3. Select **Install Ubuntu alongside Windows Boot Manager**.

![Ubuntu Install, Installation Type](https://github.com/Spudwick/XPS-15-7590/blob/main/wiki/installation-type.png)

When you click **Install Now** you will get a warning pop-up explaining what changes will be made to the disk for the installation process. Confirm this and wait for the install to complete.

![Ubuntu Install, Disk Changes](https://github.com/Spudwick/XPS-15-7590/blob/main/wiki/disk-changes.png)

## Configuring Secure Boot.

Restart the laptop one last time and you should be greeted with a blue screen and a few options. Select **Enroll MOK** and confirm through the next few pages. Enter the `Secure Boot` password you configured in the previous section when prompted (note that when characters are typed nothing changes on the screen) and then select **Reboot**.

Your laptop should restart and boot into Ubuntu. Congratulations 😃

## Choosing between Ubuntu and Windows:

By default, the last OS to be used will be booted. You can select manually by pressing **F12** when the Dell splash screen displays during the boot sequence.

![OS Selection](https://github.com/Spudwick/XPS-15-7590/blob/main/wiki/OS-selection.png)

## Encountered Issues:

1. OLED not dimmable in Ubuntu.
