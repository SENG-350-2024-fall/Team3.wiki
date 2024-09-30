
![Screenshot 2024-09-30 at 3 40 27 PM](https://github.com/user-attachments/assets/b9bae2f3-7039-4394-88ae-540ab9b47b4c)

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
| **Steps**         | 1. The admin navigates to the triage criteria settings page.<br>2. The system displays the current triage criteria (e.g., symptom severity levels, patient categorization).<br>3. The admin reviews the existing criteria and identifies necessary changes.<br>4. The admin modifies the criteria by adding, removing, or updating attributes of the triage.<br>5. The system validates the new criteria for consistency and logic.<br>6. The updated criteria are applied to all future virtual triages.<br> |
| **Variations**    | If the updated criteria contain errors or conflicts, the system will notify the admin to review and fix the issues before saving. The admin can roll back to previous triage criteria if needed. |
| **Non-Functional**| The system must validate the criteria to prevent inconsistencies or conflicting rules. The updated criteria should be applied immediately and without causing interruptions to ongoing triages. |
| **Issues**        | Inaccurate or conflicting criteria may lead to improper triage decisions. |

| Element           | Details |
|-------------------|---------|
| **Use Case**      | Consult with Nurse/Clinician |
| **Description**   | Enables patients to consult with a nurse or clinician through the system (via phone or online) to receive medical advice, clarify triage results, or get recommendations for appropriate care. This consultation helps patients decide on the next steps based on their symptoms. |
| **Actors**        | Primary: Nurse/Clinician<br>Secondary: Patient |
| **Assumptions**   | The system provides communication tools (e.g., phone, chat, or video call) for consulting with a nurse or clinician. The nurse or clinician is available and has access to the patient’s triage information. The patient is able to accurately describe their symptoms during the consultation. |
| **Steps**         | 1. The patient requests a consultation through the system (phone or online).<br>2. The system connects the patient with an available nurse or clinician.<br>3. The nurse/clinician reviews the patient’s triage results and medical history if available.<br>4. The patient describes their current symptoms or concerns to the nurse/clinician.<br>5. The nurse/clinician provides advice, which may include recommending an ED visit, a primary care visit, over-the-counter medication, or home care.<br> 6. The nurse/clinician updates the system with the consultation results and recommendations.|
| **Variations**    | The consultation may be via phone, chat, or video depending on system capabilities and patient preferences. If the nurse/clinician is unavailable, the system might schedule a future consultation or offer advice from the system’s knowledge base. |
| **Non-Functional**| The consultation system must ensure secure communication to protect patient privacy. The system should support multiple communication channels and provide real-time access to patient data. |
| **Issues**        | Network or system failures could disrupt the consultation process. The nurse/clinician may not have enough information to make a clear recommendation. |



| **Use Case**              | **Perform Virtual Triage**                |
|---------------------------|-------------------------------------------|
| **Actor(s)**              | Nurse, Patient                            |
| **Preconditions**         | Patient is registered in the system.     |
| **Postconditions**        | Patient's symptoms assessed; a course of action is determined. |
| **Main Flow**             | 1. Patient initiates virtual triage. <br> 2. Nurse conducts the triage. <br> 3. Nurse assesses symptoms and provides recommendations. |
| **Alternate Flow**        | 1. If the nurse determines the patient needs in-person evaluation, they will refer the patient to the ED. |


| **Use Case**              | **Provide Advice via Hotline**            |
|---------------------------|-------------------------------------------|
| **Actor(s)**              | Nurse, Patient                            |
| **Preconditions**         | Patient contacts the nurse via hotline.  |
| **Postconditions**        | Patient receives medical advice and guidance. |
| **Main Flow**             | 1. Patient calls the hotline. <br> 2. Nurse answers the call. <br> 3. Nurse provides advice based on the patient’s concerns. |
| **Alternate Flow**        | 1. If the nurse determines the patient requires further assistance, they will advise a visit to the ED or a primary care clinic. |


| **Use Case**              | **Perform In-Person Triage**              |
|---------------------------|-------------------------------------------|
| **Actor(s)**              | Nurse, Patient, ED                        |
| **Preconditions**         | Patient referred for in-person triage.   |
| **Postconditions**        | Patient assessed; next steps determined (e.g., treatment, waiting). |
| **Main Flow**             | 1. Patient arrives at the ED for in-person triage. <br> 2. Nurse conducts the triage assessment. <br> 3. Nurse determines the urgency and nature of the patient's condition. |
| **Alternate Flow**        | 1. If the patient is stable, the nurse may recommend they wait at home until called back. |

| **Use Case**              | **Update ED Capacity**                    |
|---------------------------|-------------------------------------------|
| **Actor(s)**              | Nurse                                      |
| **Preconditions**         | Nurse has access to the ED capacity management system. |
| **Postconditions**        | ED capacity information is updated in the system. |
| **Main Flow**             | 1. Nurse logs into the system. <br> 2. Nurse navigates to the capacity update section. <br> 3. Nurse inputs current ED capacity data. <br> 4. Nurse saves the updates. |
| **Alternate Flow**        | 1. If there is an error in input, the system prompts the nurse to correct it. |
