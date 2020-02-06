# Commands
The following commands can be send to the PLC over TCP/IP. An command is always send as one TCP message, concaternating commands is not possible. The command is terminated by a semicolon `CMD;`. The Arguments are also terminated by semicolons `CMD;Arg1;Arg2;`.

All commands must be 8 byte long (1 char = 1 byte).

<table width="100%">
    <tr>
        <td><b>Command</td>
        <td><b>Describtion</td>
        <td width="19%"><b>Arguments</td>
    </tr>
    <tr>
        <td>CPOWERON</td>
        <td>Powers on the motors and puts the machine in the idle state.</td>
        <td><li>No Args</li></td>
    </tr>
    <tr>
        <td>CPOWEROF</td>
        <td>Powers off the motors and puts the machine in the safe state.</td>
        <td><li>No Args</li></td>
    </tr>
    <tr>
        <td>CMOVEABS</td>
        <td>Moves the XY and &phi; axes to the position specified by the arguments, relative to the homing point</td>
        <td><li>X: 8 bytes</li><li>Y: 8 bytes</li><li>&phi;: 8 bytes</li></td>
    </tr>
    <tr>
        <td>CMOVERLT</td>
        <td>Moves the XY and &phi; axes by the amount specified in the arguments relative from its current position</td>
        <td><li>X: 8 bytes</li><li>Y: 8 bytes</li><li>&phi;: 8 bytes</li></td>
    </tr>
    <tr>
        <td>CPICKCMP</td>
        <td>Makes the Z axis perform a pick movement and enables the vacuum</td>
        <td><li>No Args</li></td>
    </tr>
    <tr>
        <td>CPLCECMP</td>
        <td>Makes the Z axis perform a place movement, pushes the component off the nozzle with a small air thrust and disables the vacuum</td>
        <td><li>No Args</li></td>
    </tr>

</table>


## 8 Byte Arguments
The 8 byte long arguments are meant to represent a hundreth of a micrometer. Therefore 0.01 &mu;m would be represented by "00000001". Therefore the maximum position represents tens of centimeters. For example "90000000" equals 90cm. The unit for the &phi; axis is still undetermined. 

## Example Commands
An example of the absolute position command:
```
CMOVEABS;50000000;20000000;50000000;
```
Moves the XY axes to the position 50cm / 20cm respectively from the homing point.

Example for powering on the motors and home the axes:
```
CPOWERON;
```

## How its done in code
firstly the data inputted by the user is retreveid 

```C++

 //Get values from the line edits
        int x = (int)( ui->txt_xPosition->text().toFloat() * 10000);
        int y = (int)( ui->txt_yPosition->text().toFloat() * 10000);
        int z = 0;
        int p = (int)( ui->txt_phiPosition->text().toFloat() * 10000);

```

Then the leading zero's are added 

```C++
        //Add leading zeros
        int n_zero = 8;
        std::string stringX = std::string(n_zero - std::to_string(x).length(), '0') + std::to_string(x);
        std::string stringY = std::string(n_zero - std::to_string(y).length(), '0') + std::to_string(y);
        std::string stringZ = std::string(n_zero - std::to_string(z).length(), '0') + std::to_string(z);
        std::string stringP = std::string(n_zero - std::to_string(p).length(), '0') + std::to_string(p);
```

Finally the command is parsed 

```C++
        //Parse command
        command = "CMOVE;" + QString::fromStdString(stringX) + ";" + QString::fromStdString(stringY) +
                ";" + QString::fromStdString(stringZ) +";"+ QString::fromStdString(stringP) +";" ;

```

In order to prevent overflow on th UI side the input boxes are protected with an input validator which only allows numbers using the following format xxx.xxxx
```C++
 //set the validator for the x,y,phi line edits
    QRegExp rx("^[0-9]{1,3}([.][0-9]{1,4})?$");
    QValidator *validator = new QRegExpValidator(rx, this);
```

Then the validator is linked to the line edits in the UI

```C++
    ui->txt_xPosition->setValidator(validator);
    ui->txt_yPosition->setValidator(validator);
    ui->txt_phiPosition->setValidator(validator);
```

