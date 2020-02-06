


# getting started with the machine

Lorem Ipsum is slechts een proeftekst uit het drukkerij- en zetterijwezen. Lorem Ipsum is de standaard proeftekst in deze bedrijfstak sinds de 16e eeuw, toen een onbekende drukker een zethaak met letters nam en ze door elkaar husselde om een font-catalogus te maken. Het heeft niet alleen vijf eeuwen overleefd maar is ook, vrijwel onveranderd, overgenomen in elektronische letterzetting. Het is in de jaren '60 populair geworden met de introductie van Letraset vellen met Lorem Ipsum passages en meer recentelijk door desktop publishing software zoals Aldus PageMaker die versies van Lorem Ipsum bevatten.

# Getting started (with developing)
This chapter contains the following topics

* Installing QT
* Cloning this REPO
* Running CMAKE
> This project is based on CMAKE making it easy to port to other operating systems such as Linux based systems (Raspberry pi or maybe a Jetson TX2 for vision)
* Configuring the GUI 

## Installing QT
QT can be installed using the following <a href="https://www.qt.io/download-qt-installer" target="_blank">link</a>. 

This solution is opensource, so during the installation select the opensource option of QT.

Upon downloading it promts for a user name / login. (feel in to your liking or skip this step).

Nextly a selection menu pops up which promps you to choose which extensions are going to be installed. Mark the boxes as seen in the image bewlow

<figure><img src="images/1/install.png"><figcaption>Installation option that are required to run the solution</figcaption></figure>

## Cloning this REPO
Make sure you install GIT using the following <a href="https://git-scm.com/download/win">link</a>

In the desired folder open the GIT BASH by right clicking and selecting it in a directory.

or

open your native command terminal and navigate to the desired folder.

Clone the Repository into your folder by using the following command:

```
git clone https://github.com/Fontys-PPM/PC-Interface
```

## Runing CMAKE

1. Open QT creator and select "Open Project"
2. Navigate to the repository and select "CMakeList.txt"
3. in the build tab, find the "run cmake" button and press it

## Configuring the GUI

The solution connects to the PLC over a TCP/IP connection at `10.101.10.150` which is generally in a different subnet mask when using a generic internet connection.

To fix this change the subnet mask settings to 255.0.0.0 and pick a static IP adress in that subnet mask. 

<figure><img src="images/1/ipsettings.png"><figcaption>Configuring the network adaptor settings to connect with the PLC</figcaption></figure>