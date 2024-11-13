# PageNavigator Script Documentation

The **PageNavigator** script manages navigation between different pages within a survey, enabling smooth progression and interaction within the **VRSurveyKit**. It allows users to move through survey questions and pages in a structured manner, adapting easily to both linear and custom survey flows.

## **Key Functionalities**
* **Page Display and Navigation:**

  * The script stores and manages individual pages within a survey, allowing users to progress sequentially or return to previous pages.
  * Each page can be displayed or hidden as the user moves forward or backward through the survey, ensuring only one page is visible at a time.

* **Starting the Survey:**

  * **ShowPage(int pageIndex):** This function sets the specified page (by its index) to be visible, effectively starting the survey on the first page (usually `pageIndex 0`) or at any desired page.

* **Closing and Saving Progress:**

  * The **PageNavigator** handles the option to save or discard survey responses:
    * **CloseWithoutSaving():** Allows the survey to be closed without retaining user responses, useful for scenarios where the user wants to exit or restart the survey.

* **Customizable Survey Flow:**

  * The script can be adapted for different survey types, including:
    * **Linear Progression**: Ideal for straightforward surveys that follow a specific order of questions.
    * **Branching or Adaptive Surveys**: For surveys that require users to skip or jump to specific pages based on previous responses or custom conditions.

## **Inspector Variables and Usage**
* **ShowPage(int pageIndex):** Call this function to show a specific page within the survey. For example, starting the survey with `ShowPage(0)` will display the first page.
* **CloseWithoutSaving():** Use this function to exit the survey without saving user input, enabling a quick reset or exit option.

## **Integration with QuestionnaireManager**
The **[Questionnaire Manager](https://github.com/70NA5/VRSurveyKit/wiki/Questionnaire-Manager)** uses the PageNavigator to control which pages are shown during a survey session. By referencing the PageNavigator, it can display pages in a specific order and close the survey appropriately. This integration is seamless and ensures that survey responses are managed and recorded as designed.

With the **PageNavigator **script, you can guide users through your survey flow, giving them the ability to interact with each question in a VR environment while ensuring flexibility in survey structure and navigation.