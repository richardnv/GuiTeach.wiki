Welcome to the GuiTeach wiki!

Author: Richard Martin of Las Vegas, NV

Guiteach is a work in progress, in which I am recreating a project I originally wrote in Visual Basic. The code of which no longer exists.

The original allowed the user to select and play a midi file. But it was not just a midi player, it was also a realistic visualization tool.
It rendered the placement of each note on the guitar neck in real time as the midi file played. 
I used for a short time as teaching tool. It calculated the BEST place on the guitar neck, to play each note. 
Using 
  - the previous notes played 
  - notes to be played next
  - position of the players fretting hand 
  - number of usable fingers :p.
  - number of strings on the instrument
  - tuning
  and much more.

It's original features were:
1. File I/O:
    - Allow the user to select and open any midi file the adheered to the **Standard MIDI File (SMF)** format as defined by the **MIDI Manufacturers Association (MMA)**. Yes I said MMA...
    - If the selected file contained multiple tracks, the user could select the track to play and visualize.
2. Midi Playback:
    - Speed
    - Patch / Voice
3. Information regarding possible key changes if a large number of notes in the piece fell outside of the range of the guitar based on the current tunning.

In short it was written from the Midi point of view. The calculations were rudimentary and not very well thought out.

In this new attempt I'm focusing on clean code and tight , well designed algorithms. the Midi implementation will be the last part.

## **Layout**
> Layout is a way of allowing the user to choose the most comfortable viewing experience.

**setings:**
- Lefty Instructor (default):
    - The default layout is intended to be like the view of the guitar neck your left handed instructor, sitting directly in front of you.
   (Low strings are on top, Kinda like you are looking in a mirror.)
- Guitar Tab-ish:
    - This layout is intended to be read like guitar tab. OR like looking down at your own guitar neck. al-ah shoe gaze. (Low strings in the bottom)
- Righty Instructor
    - This layout is intended to be like the view of the guitar neck your right handed instructor, sitting directly in front of you.
   (Low strings are on top, Kinda like you are left handed, and looking in a mirror. OR Your a righty and you have to visually translate what your right handed instructor is showing you. Like most of us did, back in the day.)

