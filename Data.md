# How was the data collected?

A Playlist of Conference videos is downloaded from YouTube and directly converted to .mp3 format. Then, each conference is further inspected in Audacity, a program for working with sound files. Questions and answers in the conference are splitted into distinct .wav sound files and are saved in the form: `ID_X_a/q`, where ID is a number corresponding to the CharacterID, which is saved with further character information in a .csv file; X is a letter, depending on the number of sound files for that given speaker. So e.g. if speaker with ID = 7 has two different questions or answers, the first question is saved as `7_a_q.wav` and the second file is saved as `7_b_q.wav`. The `q` stands for question, so if an answer is saved, the file is saved as `7_a_a.wav`.

# Are there any issues with the data?

Not every conference video was used, since there are some issues with the sound in some videos. 

Common issues are e.g. the volume, so it can be that the speaker is recorded much louder as she/he is nearer to the microphone as e.g. a person asking a question. Furthermore, the volume may differ over a question (see example image): The question is started off quite loud, but it seems that the person varies their distance to the microphone, leading to a variance in volume which may lead to false emotion values, as volume is the most important feature used for classification.

Furthermore as some sound files are relatively quiet, noise is recorded, e.g. applause in a neighboring room, or drilling sounds as something is build up in the next room. Additionally, the next speaker often builds up her/his laptop during Q&A sessions, so the microphones may also record clicking noises as the next speaker prepares.