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

| Element           | Details |
|-------------------|---------|
| **Use Case**      | Managing ED load |
| **Description**   | Enables the ED admin to view, track, and manage the real-time load of the emergency department. It includes updating the system with accurate data on the number of patients, wait times, staff availability, and other critical factors that affect the performance and capacity of the ED. |
| **Actors**        | Primary: ED Admin |
| **Assumptions**   | The system is connected to real-time sources that track the ED's patient flow and resource availability. The ED admin staff are able to access this real-time data |
| **Steps**         | 1. The admin navigates to the page where it displays the current data of the ED and the pending patients that are participating in the virtual triage or have already completed the virtual triage. <br>2. The admin reviews the data <br>3. If required, the admin updates the system by either adding or deleting information (such as updating the headcount of available ED staff members) <br> |
| **Variations**    | If the ED load is beyond maximum capacity, the system will notify the admin to make adjustments to the ED load. |
| **Non-Functional**| The load data system must accurately reflect the real load in the ED. |
| **Issues**        | Admin may not be able to update the system data in a timely manner. |

| Element           | Details |
|-------------------|---------|
| **Use Case**      | Updating Triage Criteria |
| **Description**   | Allows the ED admin to update the virtual triage criteria used to assess and prioritize patients. This ensures that the triage system reflects up-to-date medical guidelines and optimizes patient care. |
| **Actors**        | Primary: ED Admin |
| **Assumptions**   | The system provides an interface for updating triage rules. The admin has appropriate permissions to make changes. The updated criteria are based on current medical guidelines or best practices. |
| **Steps**         | 1. The admin logs into the system and navigates to the triage criteria settings page.<br>2. The system displays the current triage criteria (e.g., symptom severity levels, patient categorization).<br>3. The admin reviews the existing criteria and identifies necessary changes.<br>4. The admin modifies the criteria by adding, removing, or adjusting categories, thresholds, or guidelines.<br>5. The system validates the new criteria for consistency and logic.<br>6. The admin confirms the changes and the system saves the updated criteria.<br>7. The updated criteria are applied to all future virtual triages.<br> |
| **Variations**    | If the updated criteria contain errors or conflicts, the system will notify the admin to review and fix the issues before saving. The admin can roll back to previous triage criteria if needed. |
| **Non-Functional**| The system must validate the criteria to prevent inconsistencies or conflicting rules. The updated criteria should be applied immediately and without causing interruptions to ongoing triages. |
| **Issues**        | Inaccurate or conflicting criteria may lead to improper triage decisions. |