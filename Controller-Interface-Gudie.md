**As this is under active development there may be times where this page isn't up to date with the latest release**\
**If the latest release is a pre-release, this page will not be updated to reflect this**

# Idle Interface
When the controller isn't doing anything the display will look like this:\
`Poly Play -------->■` will open up the settings to change poly play behaviour. This disables the controller while you are in this menu\
`AR2M Menu -------->■` allows you to control the behaviour of the controller such as MIDI channel, MIDI CCs, pad behaviour etc...\
`Key/Oct is C/+0 -->■` Change the key you play in and add octave offsets

# Poly Play
`Exit ------------->■` will return the controller to its idle state\
`Poly Count (1) --->■` allow you to set the number of extra notes sent\
`Poly Type -------->■` allow you to set the type of chord sent

### Poly Count
`Exit ------------->■` will return to Poly settings\
`Current      Inc ->■` increase the number of notes sent (minimum: 1)\
`Mode:        Dec ->■` decrease the number of notes sent (Maximum: 4)

### Poly Type
`Exit ------------->■` will return to Poly settings\
`Major Chords ----->■` Select from a list of major chords\
`Minor Chords ----->■` Select from a list of minor chords


# AR2M Menu
## Page 1/3
`Exit AR2M Menu --->■` Returns the controller to its idle state\
`Ribbon Scale ----->■` Choose scale between diatonic or chromatic\
`Next Menu (1/3) -->■` Advances to the next page

### Ribbon Scale
`Ribbon mode select ■`\
`Diatonic <- ------>■` Diatonic is essentially always in key (Default)\
`Chromatic -------->■` Chromatic is including the white and black keys of a keyboard, so more flexibility but harder to play\


## Page 2/3
`MIDI Channel (1) ->■` Choose what MIDI channel to send notes from\
`MIDI CCs (1|2) --->■` Chooses what control channels to send out the left and right pads to\
`Next Menu (2/3) -->■` Advances to the next page

### MIDI Channel
`MIDI Ch | Exit --->■` Return to previous menu (Default:1)\
`        | Inc ---->■` Increase MIDI channel by 1 (Max:16)\
`   1    | Dec ---->■` Decrease MIDI channel by 1 (Min:1)

### MIDI CCs
`Exit ------------->■` Return to previous menu\
`Left Pad CC (1) -->■` Change the control channel of the left pressure pad\
`Right Pad CC (2) ->■` Change the control channel of the left pressure pad\
\
**Left Pad CC**\
`Left CC | Exit --->■` Return to previous menu (Default:1)\
`        | Inc ---->■` Increase MIDI CC by 1 (Max:127)\
`   1    | Dec ---->■` Decrease MIDI CC by 1 (Min:1)\
\
**Right Pad CC**\
`Right CC| Exit --->■` Return to previous menu (Default:2)\
`        | Inc ---->■` Increase MIDI CC by 1 (Max:127)\
`   2    | Dec ---->■` Decrease MIDI CC by 1 (Min:1)

## Page 3/3
`Pads send MIDI CC >■` Change how the left and right pressure pads behave, either acting as MIDI control channels or as a pitch wheel (Default:MIDI CC)\
`------------------>■` Reserved for future use\
`Next Menu (3/3) -->■` Returns to the first page\


# Key/Octave
`Exit ------------->■` Returns controller to idle state\
`Key: C  | Change ->■` Change the key you play in (Default:C)\
`Oct: +0 | Change ->■` Increase or decrease the octave offset (Default:+0)\
\
**Key**\
`  Key:  | Exit --->■` Return to previous menu\
`        | Inc ---->■` Increase key by a semitone\
`   C    | Dec ---->■` Decrease key by a semitone\
\
**Oct**\
`  Oct:  | Exit --->■` Return to previous menu\
`        | Inc ---->■` Increase key by a semitone\
`   +0   | Dec ---->■` Decrease key by a semitone