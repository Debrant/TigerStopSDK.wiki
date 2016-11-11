## Welcome to the TigerStopSDK wiki!


 

###					Comm Spec 4.0
####	            Serial RS-232 Command interface **TigerStop**Amp version 5.60 6/30/2016

Please refer to
[RS-232 interface overview](https://github.com/Debrant/TigerStopSDK/wiki/Rs232-interface-overview:)
for detailed information about communication over serial via RS-232
 
There are both 1 letter and 2 letter commands.  All commands are listed as ASCII characters ([click here for ASCII tabel](http://www.asciitable.com/) ), and for the purposes of this wiki the carriage return command (0xD) will be listed in bold as **cr**





#### Command Overview:

'A'		Analog interface

'B'		Comd & Error Log

'C'		Counter interface

'D'		System data interface

'E'		Comm 1 Estop

'F'		Special functions

'G'		Comm 1 Go comd

'H'		Comm 1 Home comd

'I'		Comm 1 Input comd

'L'		comm 2 Look comds

'M'		Move interface

'O'		I/O status

'P'		Comm 1 position comd

'R'		Comm 1 Read comd

's'		Comm 1 Status + S record loader to controller

'U'		Setlist interface

'V'		Comm 1 Version

'W'		Comm 2 write comds

'X'		jump to loader

'Z'		RTOS status

'0'		Display 3phase motor drive data

'?'		Help


