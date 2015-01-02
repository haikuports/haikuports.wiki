Welcome to HaikuPorts!
===================================

HaikuPorts is a centralized collection of software ported to the [Haiku](http://www.haiku-os.org) platform. Haiku has many API advantages over BeOS and Zeta, including but not limited to better POSIX compatibility. The main goal of this site is to facilitate cooperation towards porting efforts.

HaikuPorter
------------------------------------

The HaikuPorter tool is provided to ease the fetching, patching and building of source code. It can be compared to a slim version of [Gentoo Portage](http://www.gentoo.org/main/en/about.xml). Each port contains the Haiku-specific patches to the original source code. It fetches the original source code, applies the Haiku-specific patches, builds the software, and packages it.

Get Started
------------------------------------
HaikuPorts installation can be done via the following command sequence:
```bash
git clone https://bitbucket.org/haikuports/haikuports.git --depth=10 # Clone the HaikuPorts tree
git clone https://bitbucket.org/haikuports/haikuporter.git # Clone the HaikuPorter tool
cd haikuporter
cp haikuports-sample.conf /boot/home/config/settings/haikuports.conf # Copy the config file
lpe ~/config/settings/haikuports.conf # and edit it
```
The instructions on how to edit the haikuports.conf file can be found [here](https://bitbucket.org/haikuports/haikuports/wiki/HaikuPorter/HaikuPortsConf).

If you ran the above steps in `/boot/home/`, you can then symlink `haikuporter` so that you can run it from anywhere:
```
ln -s /boot/home/haikuporter/haikuporter /boot/home/config/non-packaged/bin/
```

Get Involved
------------------------------------

 * The HaikuPorts [MailingList](MailingList) is the community forum.
 * Follow us and perhaps [join in the porting fun](DevelopmentModel). You'll need a BitBucket account.

Documentation
------------------------------------

Haiku has moved to Package Management and HaikuPorter has changed to support that move: [HaikuPorterForPM](HaikuPorterForPM)

Beginners should read through [https://www.haiku-os.org/articles/gentle_introduction_haikuporter_1](A gentle introduction to Haikuporter) part 1 and [https://www.haiku-os.org/articles/gentle_introduction_haikuporter_2](part 2).