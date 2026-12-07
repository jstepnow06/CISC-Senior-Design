# SigmaMusic
audio-to-sheet music transcription tool; converting audio to sheet music for tuning, practice
or composition

## Features
- **Audio-to-Notation Transcription:** Automatically detects pitches and note durations from audio files and generates sheet music.
- **Tuning & Practice Support:** Helps musicians verify pitch accuracy and learn melodies note-by-note.
- **Exportable Sheet Music:** Saves generated notation as `[PDF / MusicXML / MIDI / PNG]` for viewing or editing in notation software (like MuseScore).

## Supported Audio & Musical Scope
- **Input Formats:** '.wav', '.mp3' 
- **Limitations:** polyphonic music (like a full band with many instruments) 

## Prerequisites
- Most modern computers should be able to run this, with exception to devices like chromebooks

## Installation
1. Clone the repository:
   ```powershell
   git clone https://github.com/jstepnow06/CISC-Senior-Design.git
   cd CISC-Senior-Design/SigmaMusic
   ```
2. Install dependencies:
    <While inside of SigmaMusic Folder> run the following command
    ```powershell
        ./setup.bat 
    ```

## HOW TO USE

    ```powershell
        cd SigmaMusic
        ./run_app.bat
    ```

## Contributors





# OLD STUFF BELOW [REMOVE] BEFORE SUBMISSION
#IMPORTANT
-If your are running the ui script make sure to run the setup.bat file first

-run_app.bat for testing (if you don't want to make another exe to test)

-When you want to update the exe file run the build_exe.bat file again

-Please run following in vscode terminal BEFORE your next git add/commit/push
    git rm --cached -r build/ dist/ SigmaMusic.spec