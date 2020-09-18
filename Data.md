# How was the data collected?

A Playlist of Conference videos is downloaded from YouTube and directly converted to .mp3 format. Then, each conference is further inspected in Audacity, a program for working with sound files. Questions and answers in the conference are splitted into distinct .wav sound files and are saved in the form: `ID_X_a/q`, where ID is a number corresponding to the CharacterID, which is saved with further character information in a .csv file; X is a letter, depending on the number of sound files for that given speaker. So e.g. if speaker with ID = 7 has two different questions or answers, the first question is saved as `7_a_q.wav` and the second file is saved as `7_b_q.wav`. The `q` stands for question, so if an answer is saved, the file is saved as `7_a_a.wav`.

# How were the character features identified?

Using the name of the speaker and the university or company an online search was conducted to get information about academical status, gender and age. Often a LinkedIn Page can be found which may refer to a website from the speaker, where e.g. a C.V. could be found. The academical status was taken for the time when the Q&A session took place, so if a person is currently an assistant professor but was a post-doc during the conference, post-doc is noted in the .csv table. In some videos the speaker did not mention his name and/or it was not clear who spoke, as the names on the presentation were not readable.

The gender is assumed by me, as through the visual and audio data a gender can be successfully assumed.

For "age" it was a bit more complicated, as I could not find everyone's birthdate online (probably better for security reasons). So the feature "age" does not really mean age, but is dependent on when the person finished their studies at a university. So speakers with the 'young' attribute have finished their master (or bachelor if no master) after 2010 (not including 2010), speakers with the 'intermediate' attribute have finished between 1990 and 2010 and 'old' are those, who got their degree before 1990. These intervals may vary, as for the moment, almost more than 90% are considered 'young'.

# Are there any issues with the data?

Not every conference video was used, since there are some issues with the sound in some videos. 

Common issues are e.g. the volume, so it can be that the speaker is recorded much louder as she/he is nearer to the microphone as e.g. a person asking a question. Furthermore, the volume may differ over a question (see example image): The question is started off quite loud, but it seems that the person varies their distance to the microphone, leading to a variance in volume which may lead to false emotion values, as volume is the most important feature used for classification.

Furthermore as some sound files are relatively quiet, noise is recorded, e.g. applause in a neighboring room, or drilling sounds as something is build up in the next room. Additionally, the next speaker often builds up her/his laptop during Q&A sessions, so the microphones may also record clicking noises as the next speaker prepares.