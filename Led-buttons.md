Dialog buttons can have a "led" indicator like on many home appliances.

The led can be activated by 
LedSetMode( mode )   
Modes_ LEDMODE_DISABLED  (default)
LEDMODE_REDGREEN
LEDMODE_OFFGREEN
LEDMODE_MANUAL

Once activated, the led is colored using the default mode colour (black for MANUAL, RED for REDGREEN, Dark green or Black for OFFGREEN).

LedSetOnOff(true-false)  will change the led color if using LEDMODE_REDGREEN OR OFFGREEN, accordingly. Nothing else to be done.
If using LEDMODE_MANUAL  you must also choose a color with LedSetColor( ledcolor) .
In all modes, you can change the size of led rectangle with LedSetSize (n)  by default n=5 

All colors are blended, so you can only choose and use:
LEDCOLOR_BLACK
LEDCOLOR_RED
LEDCOLOR_GREEN
LEDCOLOR_BLUE
LEDCOLOR_YELLOW
LEDCOLOR_ORANGE
LEDCOLOR_LGREEN
LEDCOLOR_DGREEN
LEDCOLOR_CYAN

Notice that in Dithering colors are used differently, in automatic modes, otherwise be careful in manual mode.

Examples:
((WndButton *)wf->FindByName(TEXT("button")))->LedSetMode(LEDMODE_OFFGREEN);
((WndButton *)wf->FindByName(TEXT("button")))->LedSetOnOff(false);

activates led usage for this button, and set led off. It will be painted dark green-black.

((WndButton *)wf->FindByName(TEXT("button")))->LedSetOnOff(true);
now the led is green

 ((WndButton *)wf->FindByName(TEXT("cmdC")))->LedSetMode(LEDMODE_MANUAL);
 ((WndButton *)wf->FindByName(TEXT("cmdC")))->LedSetColor(LEDCOLOR_CYAN);
 ((WndButton *)wf->FindByName(TEXT("cmdC")))->LedSetSize(7);

set manual led mode for button "cmdC". Paint in CYAN. Size the led a bit bigger than normal (7 instead of 5)




