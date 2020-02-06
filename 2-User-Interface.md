# The user interface
The interface software was created to provide a user-friendly interface to the Pick and Place Machine. It establishes a connection over TCP/IP to the PLC.

## general layout
The program consists of three tabs namely:
* Debug
* Settings
* Batch Processing

<figure><img src="images/2/UI2.png"><figcaption>General layout off the debug tab</figcaption></figure>

## The debug window

<figure><img src="images/2/UIwithMarkings.png"><figcaption>General layout off the debug tab</figcaption></figure>

1. The IP address and port of the PLC are inputted here (the connect and disconnect buttons are obsolete)
2. Used to enable and home the motors. The disable command only works when the machine is not moving and thus not suitable for an emergency button
3. Clears the console and sends a non-standard ping to the PLC
4. Moves the various stages with the move command
5. when the checkbox is checked the command string is previewed before its send to the plc, otherwise, all other action buttons send immediately  
> helpful when debugging the communication between the PC and PLC
6. Separate homing is not (yet) implemented, the homing functionality is placed in the enable motors button
7. Not implemented yet, when writing this wiki (6th of February 2020) the Z, &phi; stages are not working due to mechanical / electrical problems
8. Not implemented yet, when writing this wiki (6th of February 2020) the Z, &phi; stages are not working due to mechanical / electrical problems
9. Not implemented yet, when writing this wiki (6th of February 2020) the Z, &phi; stages are not working due to mechanical / electrical problems
10. This is the command console, here the commands to the PLC and its response are printed

## Settings tab

In this tab, it is possible to offset all the positions from the CSV file by the same amount.

<figure><img src="images/2/UIsettings2.png"><figcaption>the settings tab</figcaption></figure>

## Batch processing 
In this tab, the CSV file is read in and based on the contents the commands are parsed. The offset set in the previous tab is taken into account during this process. 

All the commands can be sent in sequence by pressing the "Send Batch" button. For the in-depth working of this function please advise chapter 5.

> This feature is nice for demos and open-days ;)


<figure><img src="images/2/UIbatch.png"><figcaption>the batch processing tab</figcaption></figure>

