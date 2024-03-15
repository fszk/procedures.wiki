# LADCP procedure

## Set up:
* connect MASTER to MASTER, SLAVE to SLAVE
* COM11 MASTER
* COM8 SLAVE
* Launch BBTalk COM8 SLAVE
* Instrument responds [Break Wakep A]
* Set TSAAMMGGHHMMSS and push enter
* COM8 on SLAVE
* launch the script **_slave_new.scr_**, enter and the setting will show up
* COM11 on MASTER
* launch the script **_master_new_**.scr, enter and the setting will show up
* Disconnect cables
* Put the tap on
* ADCPs ready for profiling

## Get data:
* connect MASTER to MASTER, SLAVE to SLAVE
* commut to MASTER to close the acquisition
* Launch WINSC, select Recover data from ADCP's recorder, OK
* Select Dir: C\cartella\..., OK
* program asks for Baud increase to 115200: YES
* one time data is downloaded, ADCP Setting, set back the Baud to 9600

* commut to SLAVE
* Recover data from ADCP's recorder, OK
* Select Dir: C\cartella\..., OK
* program asks for Baud increase to 115200: YES
* one time data is downloaded, ADCP Setting, set back the Baud to 9600

* Data check

* commut to MASTER 
* Erase Recorder Data
* commut to SLAVE 
* Erase Recorder Data


***

# Compact

## Once you get the instrument back

### Stop recording
BBTALK<br>
COM11<br>
Send Break<br>
Close<br>

### Recover data MASTER
WINDSC<br>
Cancel<br>
ADCP: COM11<br>
File: Recorder status<br>
File: Recover data<br>
Increase 115200: YES<br>
Download<br>
ADCP: COM11<br>
Baud back to 9600<br>

### Check data
WINSC<br>
Open...<br>

### Stop recording
BBTALK<br>
COM8<br>
Send Break<br>
Close<br>

### Recover data SLAVE
WINDSC<br>
Cancel<br>
ADCP: COM8<br>
File: Recorder status<br>
File: Recover data<br>
Increase 115200: YES<br>
Download<br>
ADCP: COM8<br>
Baud back to 9600<br>
CHECK DATA<br>

### Cancel data SLAVE
BBTALK<br>
COM8<br>
<br>
WINDSC<br>
Cancel<br>
ADCP: COM8<br>
File: Erase Recorder Data<br>

### Start acquisition SLAVE
Send script **_slave_new.scr_**<br>
...<br>
>cs<br>
OK!<br>

### Cancel data MASTER
BBTALK<br>
COM11<br>
<br>
WINDSC<br>
Cancel<br>
ADCP: COM11<br>
File: Erase Recorder Data<br>

### Start acquisition MASTER**<br>
Send script **_master_new.scr_**<br>
...<br>
>cs<br>
OK!<br>








