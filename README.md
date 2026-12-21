PSP DJ ENGINE PUBLIC BETA RELEASE v0.1
made by "rat" aka @duritherat on instagram

SQUEAK SQUEAK !!


PSP DJ ENGINE is a 2 deck portable dj mixer build from stratch for the PSP and PPSSPP emulation (TESTED ON PSP1000, PSP2000/3000 & PPSSPP, UNTESTED ON THE PSPGO). 
This build includes NO VIBECODING OR AI, including the art made. I build this version in around four days, spending literal HOURS pouring over older code and other homebrews similar to mine in order to create this.
I hope yall enjoy, this has become my baby and im excited to see where it leads :) 


FEATURES: 

* DUAL DECKS - PLAYS BOTH MP3 AND WAV FILES AT 333MHZ, ZERO DRIFT 64-BIT FIXED POINT PITCH RESAMPLING
* AUTO BPM & KEY ANALYSIS - READS ID3V2 TAGS (BPM/KEY) OR AUTO ANALYZES TRACKS TO DISPLAY CORRECT INFO. IT ALSO DISPLAYS BOTH MUSICAL KEYS AND CAMELOT WHEEL CODES.
* REAL TIME SCROLLING BEATGRIDS - VISUAL 4/4 BEAT RULERS AND LIVE BAR COUNTERS FOR VISUAL BEATMATCHING.
* ZERO DROPOUT IN RAM BEAT SYNC - MATCHES TEMPO AND SNAPS THE BEAT PHRASING DIRECTLY INSIDE THE ALREADY DECODED AUDIO BUFFER WITH NO DISK PAUSES!
* 3 BAND EQ/VOLUME PER DECK - INDEPENDENT CHANNEL VOLUME FADERS AND LOW/MID/HIGH EQ WITH SOFT-LIMITING (0%-200%)
* IN APP MUSIC BROWSER & BEATGRID EDITOR: BROWSE UR MUSIC AND ADJUST HALF/DOUBLE TIME BPM OR BEATGRIDS ON THE FLY! 


INSTALLATION:

ON A REAL PSP -
1. COPY THE "PSP-DJ-ENGINE" FOLDER (CONTAINING THE EBOOT FILE AND MUSIC FOLDER) INTO: ms0:/PSP/GAME
FULL PATHWAY SHOULD BE: ms0:/PSP/GAME/PSP-DJ-ENGINE 

2. PLACE MP3 AND WAV TRACKS INTO THE GIVEN FOLDER TITLED "MUSIC"
FULL PATHWAY SHOULD BE: ms0:/PSP/GAME/PSP-DJ-ENGINE/MUSIC
OR 
PLACE FILES INTO ms0:/MUSIC/ (PSP STANDARD MUSIC FILE LOCATION)

3. LAUNCH "PSP DJ ENGINE" FROM THE XMB GAME MENU


ON PPSSPP EMULATORS - (COMPATIABLE WITH BOTH PSP-1000 32MB AND PSP-2000/3000 64MB MODES! 64MB MODE DEF SUGGESTED!)
1. COPY THE "PSP-DJ-ENGINE" FOLDER (CONTAINING THE EBOOT FILE AND MUSIC FOLDER) INTO YOUR DEVICES SET PSP EMULATION FOLDER:
NORMALLY, THE FILE PATH LOOKS LIKE: PPSSPP/PSP/GAME (YOU CAN FIND IT EASILY ON COMPUTER BY GOING TO FILE -> OPEN MEMORYSTICK OR ON PHONES/TABLETS/ETC BY GOING TO THE GAMES TAB AND HITTING BROWSE)
FULL PATH SHOULD LOOK LIKE: PPSSPP/PSP/GAME/PSP-DJ-ENGINE

2. PLACE MP3 AND WAV TRACKS INSIDE THE MUSIC FOLDER LOCATED IN THE SAME FILE AS THE EBOOT FILE
FULL PATH SHOULD LOOK LIKE: PPSSPP/PSP/GAME/PSP-DJ-ENGINE/MUSIC

3. OPEN PPSSPP AND GO TO THE HOMEBREW & DEMOS TAB AND IT SHOULD BE THERE! 

YOU CAN ALSO ACCESS THE DJ ENGINE THRU THE XMB MENU IF YOU HAVE PPSSPP V2.0.1 AND HAVE THE CORRECT BIOS INSTALLED
JUST OPEN PPSSPP, HIT SETTINGS -> SYSTEM -> PSP FIRMWARE (XMB) 
FROM THERE, IF EVERYTHING IS INSTALLED, HIT LAUNCH XMB, SCROLL TO GAME, AND SCROLL TO YOUR MEMORY STICK, CLICK X AND YOU SHOULD SEE PSP DJ ENGINE!

HINT: IF YOU DONT HAVE A BIOS INSTALLATION, BUT HAVE ROMS ALREADY INSTALLED, THERES AN OPTION FOR YOU TO INSTALL THE BIOS FROM GAME DISCS!


CONTROLS:
CAUTION: IF YOUR CONTROLS ARE REMAPPED IN PPSSPP PLEASE MAKE SURE YOU HIT DEFAULT CONTROLLER MAPPINGS (PPSSPP MENU -> SETTINGS -> CONTROLS -> CONTROL MAPPING -> RESTORE DEFAULTS) OR YOU MAY BE CONFUSED

ON SCREEN GUIDE: 
    SQUARE = []
    TRIANGLE = /\ 
    CIRCLE = ()
    CROSS = ><

    L = LEFT TRIGGER 
    R = RIGHT TRIGGER 
    L+R = BOTH TRIGGERS 
       
    ^v = D PAD UP AND DOWN
    <> = D PAD LEFT AND RIGHT 

    (o) = ANALOG STICK 
    (o)Y = ANALOG STICK UP AND DOWN
    (o)X = ANALOG STICK LEFT AND RIGHT


[Always Active - Transport]
  Square ([])        : Play / Pause Deck A
  Triangle (/\)      : Cue / Reset Deck A to start
  Circle (())        : Play / Pause Deck B
  Cross (><)         : Cue / Reset Deck B to start

[Focus Mode Selection - Single Press]
  L Trigger          : Focus Deck A (Press L again to Beat Sync A -> B)
  R Trigger          : Focus Deck B (Press R again to Beat Sync B -> A)
  L + R Triggers     : Focus Crossfader & Pitch Bend Mode

[When Deck A or Deck B is Focused]
  D-Pad Up / Down    : Adjust Channel Volume (0% - 100%)
  D-Pad Left / Right : Adjust Tempo Fader (+/- 16%, tap for 0.05% step)
  Analog Nub L / R   : Select EQ Band ([L] Low, [M] Mid, [H] High)
  Analog Nub U / D   : Boost / Cut selected EQ Band (0% - 200%)

[When Crossfader Mode (L + R) is Focused]
  D-Pad Left / Right : Slide Crossfader between Deck A and Deck B
  D-Pad Up           : Snap Crossfader to 50% Center
  Analog Nub L / R   : Temporary Pitch Bend / Nudge Deck A
  Analog Nub U / D   : Temporary Pitch Bend / Nudge Deck B

[Menus]
(Music Folder)
  Select             : Open and Close the Music Folder Browser 
  D-Pad Up / Down.   : Scroll 
  Square []          : Load Deck A 
  Circle ()          : Load Deck B
  Cross ><           : Exit Music Folder

(Beatgrid & BPM Menu)
   Start             : Open and Close the Beatgrid & BPM Menu

DECK A CONTROLS: 
   Triangle /\       : Half-Time BPM for Deck A (/2)
   Sqaure []         : Double-Time BPM for Deck A (x2)
   L + D-Pad U / D   : Trim BPM for Deck A (+/-0.1)
   L + D-Pad L / R   : Shift Grid for Deck A (+/-5ms) 
   L + Select        : Set Deck A Beat 1 

DECK B CONTROLS: 
   Cross ><         : Half-Time BPM for Deck B (/2)
   Circle ()        : Double-Time BPM for Deck B (x2)
   R + D-Pad U / D  : Trim BPM for Deck B (+/-0.1)
   R + D-Pad L / R  : Shift Grid for Deck B (+/-5ms)
   R + Select.      : Set Deck B Beat 1



TIPS FOR BEST RESULTS !! 
* Analyzing your tracks with BPM/Key (ie via a DJ program or aubio/mutagen via a terminal) will allow for instant and 100% accurate loading into the decks
* If a track hasnt been analyzed yet, and you choose to do do in the engine, sometimes the tracks get detected at half-time or double-time and you will need to press START and use /2 or x2 to correct it before playing the track. 
(I will have a seperate menu that is accessable previous to loading into the decks that will analyze the tracks and allow you to prepare them before a set in a later update <3)

   
