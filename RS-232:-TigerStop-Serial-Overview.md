## RS-232 interface overview:

Most commands are one or two letters followed by an ENTER key.  To read
the current TS position enter "P<cr>".  The Amp 5.x will return "xx.yyy<cr>".  For 
a two letter command you can enter as "MTcr" or "M  Tcr".  Amp 5.x returns an 
X for neg ACK (nack) or an A for ACK. Some commands like 'D' have 3 ways to use.  

**RS232 interface command format:**

        "Dcr"		       display all system data at one time.

        "D1cr"		       display system data item '1'

        "D1 1.123cr"	   enter 1.123 to system data item 1