![Screenshot 2024-09-25 180011](https://github.com/user-attachments/assets/dc737ec7-73c1-4a69-8518-3c20ed05b4ac)

| Element           | Details |
|-------------------|---------|
| **Use Case**      | Managing Patient Notifications |
| **Description**   | The ED admin receives notifications from the patient regarding their current condition and well-being and are assessing the patient's urgency for medical assistance. |
| **Actors**        | Primary: ED Admin, Secondary: Patient |
| **Assumptions**   | The ED admin staff has the means to receive continuous notifications from the patient through the Mr ED system. The patient's contact information is accurate. The notifications and chats are logged. |
| **Steps**         | 1. The ED admin receives a notification from a patient regarding the results and recommendations of their virtual triage.<br>2. The notification is logged into the database for recordkeeping<br>3. If the patient is in critical condition, an ED staff member will continuously monitor the patient by checking for new notifications <br> |
| **Variations**    | The delivery of the notifications can be prioritized by the patient's current condition. |
| **Non-Functional**| The system must be able to withstand a spike in patient notification and have minimal performance degradation. <br>Notifications must be delivered to the ED as soon as the patient sends the notification - minimal delays. |
| **Issues**        | There could be too many high-urgency notifications for the ED staff to monitor. |