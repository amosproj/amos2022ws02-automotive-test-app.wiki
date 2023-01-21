In this user documentation you find information about how to use our app.

## Landing Page 

<img src="https://user-images.githubusercontent.com/115479826/213303045-b2e9a6f8-a917-494e-8ff0-58deab89b7fa.png" width=25% height=25%><br />

On our landing page you can see all different areas our app covers in by swiping to the left. With one click on a tile you can enter the specified area.
To make this more user friendly we choose to give every tile a certain colour and characteristic symbol. In general, the app owns a backward-button that allows you to reach the previous page, wherever you are in the app.

***
## Navigation area
<p>
 <img src="https://user-images.githubusercontent.com/34950558/206464087-cfce664b-e68b-4b2b-8714-2088d26fc586.png" width=25% height=25%>
 <img src="https://user-images.githubusercontent.com/98586494/204528281-d08ffafc-3936-48d7-96d5-532689a81a7d.png" width=25% height=27%>
</p>

In the navigation area you can simulate starting and stopping a navigation. You can start it by clicking the "start navigation" button and end it by clicking the "stop navigation" button. It is also possible to delay both of these actions by choosing a delay of 30 seconds or 1 minute in the right upper corner. So it will start as a background task. When the pin icon turns green on the right side of the upper bar you can notice a running navigation. This is visible on every page in our app. It will change back to red when the navigation is stopped.
By clicking the "speech announcement" button a dummy navigation speech command will be played after the selected delay.

## Steering Wheel area
<p>
 <img src="https://user-images.githubusercontent.com/115479826/213732996-6329ad60-7950-4319-938a-efb1b964c498.png" width=25% height=25%>
 <img src="https://user-images.githubusercontent.com/115479826/213733106-4540e323-2c18-45ab-9d45-c5f22d5e1fc3.png" width=25% height=25%>
 <img src="https://user-images.githubusercontent.com/115479826/213733166-f49bd4da-31ea-489b-b20b-746d432f0ab0.png" width=25% height=25%>
</p>
The steering wheel area has two modes between which you can switch with the toggle button in the upper right corner. The default mode is "functionality" where you can press the different buttons on the steering wheel. To get information, which actions the buttons trigger, you need to switch to the "description" mode. Here you get information about the functions simply by clicking on them. The description fades away after a while or will be replaced by a new text if another button is pressed. You get back to the functionality mode by pressing the toggle button again. In addition, it is possible to add customized sequences of steering wheel buttons. When you click on the toggle button in the upper left corner it changes to the activated state. As long as the button is activated, it records every steering wheel button that is pressed into a sequence. As soon as you click the button again, the button is deactivated and the sequence is saved in the list of available sequences. You can reach this list  by clicking the sequences button in the middle.

## Media Play area
<p>
<img src="https://user-images.githubusercontent.com/115479826/213735484-f4c95bc4-d79e-49e1-b2dd-3f53c65709db.png" width=25% height=25%>
</p>
In the Media Play area you can see a toggle button, which doesn't own a function yet.
In the future, the Media Browser Service should be activated by clicking the toggle button. As soon as the Media Browser Service is activated, all events from the Media Browser Service are logged in the terminal window with an identifier that identify them as Media Browser Service logs. As soon as the Media Browser Service is deactivated, no events are logged anymore. 
The Media Browser Service should be used in order to simulate a media source. Therefore, three sample songs are stored in our app that can be played when the Media Browser Service was chosen as the desired media source from the user.

## Vehicle Properties area
<p>
<img src="https://user-images.githubusercontent.com/115479826/213741267-fb95ddea-2629-49de-8dd7-3e8d1d6a06af.png" width=25% height=25%>
</p>
The Vehicle Properties area has several functions. On the one hand, you are able to see the current battery level of your car. On the other hand, it is possible to select a battery level under which the app should warn you about low battery. If the battery level of your car drops below your self selected level, a message is shown immediately, after 30 seconds or after 1 minute. In addition, it is possible to choose a vehicle identifier number by typing it in the vehicle number tile at the bottom of the area.



## Power Management area
<img src = "https://user-images.githubusercontent.com/115479826/205970813-8da1f6da-24a1-4d3a-bd33-cb7cd704cc6a.png"  width=25% height=25%><br />
The Power Management area shows three buttons. By clicking the "turn display off" button it should be possible to switch the display off. By clicking the "enable standby" button the system should be set in stand by mode. The "mute system" button owns two functions: clicking the button for the first time mutes the system. You can unmute the system by pressing the button again.
With the delay button above, it should be possible to trigger all of these actions immediately, after 30 seconds and after one minute.
The functionality of these buttons is going to be implemented soon.

## Speech Assistant area
<img src = "https://user-images.githubusercontent.com/115479826/207076510-2433037d-5887-4c69-98fd-65acc0a63cc0.png" width = 25% height = 25%><br/>
In the Speech Assistant area you can simulate an speech announcement. You can decide, whether you want to trigger a tap-to-talk (TTT) or push-to-talk (PTT) speech interaction.
By pressing the PTT button, the app simulates speech interaction when a steering wheel knob is pressed, whereas by pressing the TTT button, the app simulates speech interaction when a software button is pressed. In both cases the system listens to what is being said and confirms unterstanding the speech input by a short audio sound.
The area also owns a delay button, with which it should be possible to delay both of these actions by choosing a delay of 30 seconds or 1 minute. This function is going to be implemented soon.

## Timer area
In this area you are able to see which actions have been triggered in the app that is being tested and how long they took, so that you can check if the app that is being tested complies with the requirements of the customer. When you are testing an app, a list with the columns ActionID, Description, Start, End and Duration appears, in which all actions and their durations are logged. The list only shows actions that have a start AND end intent.

## App Settings area
<img src = "https://user-images.githubusercontent.com/115479826/207081461-bd07971f-6015-4c6a-847f-2f3a408fb6bf.png" width = 25% height = 25%> <br/>
In this area you see all possibilities to adjust app settings. At the moment it is possible to switch between day and night mode by clicking the toggle button.

## Test Drive area
<p>
 <img src = "https://user-images.githubusercontent.com/115479826/213140786-db9c42b1-2906-4bda-9d89-fe1ae2050830.png" width = 25% height = 25%>
 <img src = "https://user-images.githubusercontent.com/115479826/213749239-434e4de4-ceb9-4311-a144-f16adbe7a011.png" width = 25% height = 25%> 
 <img src = "https://user-images.githubusercontent.com/115479826/213861223-73123130-59b9-4640-84a8-3e545b975923.png" width = 25% height = 25%> 
</p>
In this area you are able to start and stop recording a test drive by clicking the big toggle button. During a test drive all events that occur concerning the vehicle properties should be logged in a list having the following columns: ID, EventName, VehiclePropertyID, Value, Time. At the moment, the events EV_Battery _Level, Fuel_Level, Fuel_Level_Low and Gear_Selection are logged when you start recording a test drive. After you stopped the recording, nor more events are logged and the just finished test drive appears in a list of recordings just under the toggle button. By clicking on a previously recorded test drive, a list of all events that occurred during this test drive is shown.


