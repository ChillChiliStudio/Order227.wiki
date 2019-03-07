# Introduction
Most of the audio assets will we extracted from the Command & Conquer:Red alert 2, more concretely we will obtain the sound effects from some specific entities and effects, and the game full soundtrack and then, we will add some external audio.
# Generalities
* Music Track Format: OGG
* Audio Track Format: WAV
* Path to store Music Tracks: Game/Assets/Audio/music
* Path to store Audio Effects: Game/Assets/Audio/fx
* Game Music Style

# Audio Style
## Audio Assets
Sound effects, music, and dialogue for Order227, these ones have been extracted from the C&C:Red alert 2.

### Sound

### Music

### Dialogue


### References

# Technical Guideline
The soundtrack will be composed by songs and the effects y sounds. 

## Naming
We must differentiate between two elements: a song and a track. A song is formed by many tracks, which are the audio units which are played in the game (through programming). The audio naming must be SONGNAME_TRACKNAME.format. If there are more than one track with the same function (see Audio Structure & Organization section), they can be named as songname_trackname01.format, songname_trackname02.format.
The trackname is specified in the Audio Structure and Organization section too.
In case that the audio is formed by one only track, the name can be only the song name.
## Audio Structure & Organization
All music songs for the game are thought to be repeating from time to time due to the dimensions and timing of the game, so for example, if the player spends 10 minutes in the menu screens without entering the game itself, the menu song will be played 2 or 3 times. Since the song can’t just be repeated (it would look very bad), we must order each song to make this repetition nice.

Now, each song will be divided in 3 tracks, and if the song has a bridge will be divided in 4 tracks. Those tracks are: Intro, Principal, Bridge (if any) and Outro. When the song has to start playing, the Intro track will be played, and once finished, the Principal track will be played.
Once the Principal track is finished, there are two options:
1. If the song has a bridge this must played when expected (after Principal track has been played 1, 2 or even 3 in a row times depending on the song) and must loop the times needed (depending on the song, too). Once Bridge is finished, the Principal part will be played again, forming the song’s loop or repetition.
2. If the song has not a Bridge, the Principal track will be played again as many times as needed depending on the song.

Once the Principal track has been looped as many times as needed and the song must finish, the Outro track must be played and, when finished, the song will be considered as finished and then the next one can be played following the same guideline. The next diagram resumes the explained guide:

![]()
