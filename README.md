# SigmaMusic
audio-to-sheet music transcription tool; converting audio to sheet music for tuning, practice
or composition

## Features
- **Audio-to-Notation Transcription:** Automatically detects pitches and note durations from audio files and generates sheet music.
- **Tuning & Practice Support:** Helps musicians verify pitch accuracy and learn melodies note-by-note.
- **Exportable Sheet Music:** Saves generated notation as `[PDF]` for viewing or editing in notation software (like MuseScore).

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

## HOW TO USE

    1. Install dependencies:
    <While inside of SigmaMusic Folder> run the following command
    ```powershell
        ./setup.bat 
    ```

    2. To run the program: 
    ```powershell
        cd SigmaMusic
        ./run_app.bat
    ```

    How to use the app:

        Creating Project (entire songs):
            -Open left sidebar (3 lines button)
            -Click New Project --> then click onto the project created
            -Upload audio file of recorded playing
            -Click Process audio --> once processed you can optionall save as pdf
        
        Tuning Instrument:
            -Open left sidebar (3 lines button)
            -Click Tune Instrument
            -Click "Start Listening" button
            -Playing into you connect microphone, it will display the note you are currently playing




## Contributors
    Jacob Lundberg

    Brayan Hernandez

    Joseph Stepnowski

    Andrew Shaffer

    Luka Kakad




# OLD STUFF BELOW [REMOVE] BEFORE SUBMISSION
#IMPORTANT
-If your are running the ui script make sure to run the setup.bat file first

-run_app.bat for testing (if you don't want to make another exe to test)

-When you want to update the exe file run the build_exe.bat file again

-Please run following in vscode terminal BEFORE your next git add/commit/push
    git rm --cached -r build/ dist/ SigmaMusic.spec