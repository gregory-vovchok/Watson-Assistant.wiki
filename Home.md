Voice-powered animated avatar in Unity that is driven by Watson AI. 

Flow:  
* User interacts with Watson Assistant by giving voice commands
* The phone microphone picks up the voice command and the running application sends it to Watson Speech-to-Text
* Watson Speech-to-Text converts the audio to text and returns it to the running application on the phone
* The application sends the text to Watson Assistant. Watson Assistant returns the recognized intent. The intent triggers an animation state event change
* The application sends the response from Watson Assistant to Watson Text-to-Speech
* Watson Text-to-Speech converts the text to audio and returns it to the running application on the phone
* The application plays the audio response and waits for the next voice command
