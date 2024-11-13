# Known Issues and Troubleshooting

This page covers common issues you might encounter with the **VRSurveyKit** and provides quick solutions to get everything working smoothly.

## **1. Buttons Not Progressing the Survey**
* **Issue**: Clicking buttons does not advance the survey to the next page.
* **Solution**: Ensure that each button’s `onClick()` event is correctly connected to the **PageNavigator** object, specifically to the `ShowNextPage()` function. This connection is essential for progressing through the survey pages.

![Screenshot 2024-11-13 155638](https://github.com/user-attachments/assets/f60e06ae-e349-4150-9c7e-ef03ac046dc3)

## **2. Exiting the Survey When Issues Occur**
* **Issue**: If you encounter an error or need to exit the survey unexpectedly.
* **Solution**: Use the `CloseWithoutSave()` function from the **QuestionnaireManager** to exit the survey without saving any responses. This function allows a quick reset if something goes wrong.
## **3. CSV File Not Found**
* **Issue**: Unable to locate the answers CSV file after completing the survey.
* **Solution**:
  * Default Path: By default, the CSV file is saved to:
_"C:\Users\YourName\AppData\LocalLow\DefaultCompany\SurveyKitSample\LikertAnswers.csv"_
  * **Custom Path**: You can also set a custom save path if desired. Check the project settings or code to specify a different path for saving survey responses.

![Screenshot 2024-11-13 160146](https://github.com/user-attachments/assets/1911547b-88f6-4bcf-8a18-05c7024a6d6a)

## **4. Customizing Likert Scales**
* **Issue**: Need to adjust the number of options on the Likert scale in the survey.
* **Solution**: You can increase or decrease the number of **Likert scale** options by adding or removing Likert buttons in the template pages. This flexibility allows you to customize the scale to fit specific survey needs.

![Screenshot 2024-11-13 160014](https://github.com/user-attachments/assets/43d2e9d9-a32d-45d1-8eed-e507c75569ee)
