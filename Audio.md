Games would seem silent and filled with void without Audio. So, sound is essential to give players feedback. You’re not going to use Console.Beep() which comes with the .NET Core 3.1 that Consyl Engine uses. We have another special variable like the texture variable which would load the audio file and plays it whenever the programmer likes.

How to play an audio file?
First, we need to create an audio class, which contains the sound effect file name/path.

Then, create an if statement that contains the play where you press any letter you like, for example “S”. The game would crash immediately, since it was playing the sound many times each second. So, you need to create a bool variable that will make it play only once. Add the variable to the if statement and set it to false once the audio plays.

Note that the Audio system only supports MP3 and WAV file types only.

The Audio System also supports Stopping, Pausing and unpausing of the audio. All are found in the Audio Class Variable that you created as functions.
