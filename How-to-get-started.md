# Getting Started with VRSurveyKit
This guide will walk you through the initial setup for using the **VRSurveyKit** in your Unity project.

## Prerequisites
Before adding VRSurveyKit to your project, make sure you have:

* **SteamVR **and **Leap Motion** packages installed and set up in your Unity scene.
* Unity version 2022.3.24F (or higher) compatible with SteamVR and Leap Motion's Gemini V5.20.
### Step 1: Import VRSurveyKit
* Download the VRSurveyKit package from the repository.
* Drag and drop the package into the Unity Assets folder.
### Step 2: Set Up the Survey
Once the package is imported:

* Option 1: Create a custom survey using the VRSurveyKit assets.
* Option 2: Use the **Example Survey Prefab **included in the package for a quick start.
![Screenshot 2024-11-13 154907](https://github.com/user-attachments/assets/eca40d60-db69-458f-8d36-26fda50619c9)

**Note**: When you add the survey to your scene, a pop-up may prompt you to import TextMeshPro (TMP) essentials. Select “Import TMP Essentials” to proceed.
![Screenshot 2024-11-13 154834](https://github.com/user-attachments/assets/237481b0-092b-4828-be8a-54b064335706)

### Step 3: Configure the Interaction Element
Locate the **[Questionnaire Manager](https://github.com/70NA5/VRSurveyKit/wiki/Questionnaire-Manager)** in the Unity Inspector panel. This manager handles survey interactions.
Drag the Index Finger GameObject of the Leap Motion hand (or any GameObject intended for interaction) into the designated field within the Questionnaire Manager.

![Screenshot 2024-11-13 155026](https://github.com/user-attachments/assets/8091905f-8693-4432-b24e-80770de7378c)

### Step 4: Start and Test the Survey
Launch your scene to start the survey. By default, it will appear at coordinates (0, 0, 0) in the scene.
Complete the survey as prompted; answers will automatically be saved to a CSV file for later analysis.
### Additional Information
The **[Page Navigator](https://github.com/70NA5/VRSurveyKit/wiki/Page-Navigator)** script within the survey template is integral for navigating multi-page surveys. Details on configuring and customizing PageNavigator are provided on a separate page in this wiki.

With these steps, you should be able to set up and test the VRSurveyKit in your VR environment. Happy surveying!