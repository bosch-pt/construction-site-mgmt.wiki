How to Setup Android Studio and Retrieve Measurement Data:
* GLM Easy Connect is provided as standard Android Studio project.
* Install the app by pressing play button in Android Studio on the smartphone (Android 4 or higher). 
* Bluetooth must be enabled on the smartphone. 
* On devices with Android 6 or higher, please enable manually the location permission in Settings >> Apps >> GLM Easy Connect after first installation.  
* Enable Bluetooth on the Bosch GLM 50 C device (press twice the Bluetooth button).
* GLM 50 C will now appear in the list with available devices in the app. Tap on it to connect.
* After connection is set up, all measurements done with GLM 50 C will be notified to onEvent() method of GLMDeviceController.java. See example on next page.
* The measurements are packed in objects of type EDCInputMessage
* In GLMDeviceController You can retrieve the measurement object with the following lines:
`…else if(message instanceof EDCInputMessage) {`
	`EDCInputMessage edcMessage = (EDCInputMessage) message;`
`}`
* Now get the data with:<br>
`edcMessage.getDevMode() -> returns measurement mode as int, see §4.2.4.2 in protocol reference`<br>
`edcMessage.getRefEdge() ->returns device reference edge as int, see §4.2.4.4 in protocol reference`<br>
`edcMessage.getResult() -> returns measurement result as float, see §4.2.4.2 in protocol reference`<br>
`edcMessage.getComp1() -> returns measurement component 1 as float, see §4.2.4.2 in protocol reference`<br>
`edcMessage.getComp2() -> returns measurement component 2 as float, see §4.2.4.2 in protocol reference`<br>
* Feel free to use the data as You need it.