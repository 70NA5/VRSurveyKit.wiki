# QuestionnaireManager Script Documentation

The **QuestionnaireManager** script is the core component managing survey interactions within the VRSurveyKit. This script allows for proximity-based survey navigation using Leap Motion hand tracking, enabling users to complete surveys via hand gestures without physical controllers.

# Key Functionalities
* **Finger Proximity Detection:**

  * The script checks the proximity between the index fingers (left and right) and the interactive buttons in the survey.
  * The distance threshold for interaction is set by `checkDistance ` (default is `0.05`).
  * Users must hold their finger near a button for a duration specified by `holdTime `(default is **2** seconds) for the button to be "clicked."

* **Survey Positioning and Orientation:**

  * Surveys can be displayed at a custom distance (`surveyDist`) and tilted at a specific angle (`surveyTilt`) in relation to the user's view.
  * The script can be set to attach the survey directly to the HMD (Head-Mounted Display) if `attachedToHMD `is enabled, placing it within the user's field of vision. (Note: Only intended for testing in development)

* **Survey and Page Management**:
  * The `surveys `list stores multiple **PageNavigator** instances, allowing the script to manage multiple surveys.
  * **SpawnSurvey(Vector3 position, int surveyID)**: This function spawns a specified survey (using `surveyID`) at a given position in the VR space.
  * **SpawnEndPage(Vector3 position)**: Instantiates a custom end page at a specified position, shown once the survey is complete.

* **Survey Closure Options:**
  * **CloseWithoutSave(int surveyID):** Closes a survey without saving responses, useful for situations where the user wants to exit or reset without retaining the data.

* **Proximity Checking and Interaction:**
  * The **CheckProximity** method monitors the index fingers’ positions relative to survey buttons.
  * If a finger remains within the checkDistance for holdTime, it triggers the button’s action (e.g., selecting an answer).

## Inspector Variables
* **leftIndexFinger / rightIndexFinger:** Assign the Transform of each index finger for interaction tracking.
* **endPage**: Assign a custom end page GameObject that appears when the survey concludes.
* **checkDistance**: Sets the distance threshold from buttons required to trigger interactions.
* **holdTime**: Specifies how long the finger should stay on a button for it to be activated.
* **surveyDist / surveyTilt**: Configure the distance and angle of the survey display.
* **attachedToHMD**: If enabled, attaches the survey to the HMD for a head-locked experience. (Only for development)
* **surveys**: A list to hold all survey objects, which can be navigated and controlled individually.



