![Screenshot 2024-09-30 at 1 47 35 PM](https://github.com/user-attachments/assets/b390c470-d28c-45e1-8c69-f3c469cfc382)

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-5361a406-7fff-c73d-817b-1e16aa76fe60"><div dir="ltr" style="margin-left:0pt;" align="left">
Use Case | Tracking ED Capacity Across Multiple Locations
-- | --
Description | Mister Ed offers patients a tool to compare the real-time capacity of nearby EDs, helping them choose the best location for quicker service. By displaying current load and average wait times at each facility, the system optimizes patient distribution across hospitals, reducing wait times and overloading.
Actors | Nurse, Patient, Mister Ed system, ED staff
Assumptions | The virtual triage system is capable of assessing high-risk conditions accurately.Mister Ed has access to real-time updates provided by Nurses and availability to adjust priorities.Patients have internet access and the ability to use the system.ED staff receive notifications about critical cases instantly.
Steps | The patient uses the Mister Ed system to report symptoms such as severe chest pain.The system collects relevant information about symptoms, medical history, and any pre-existing conditions.Mister Ed analyzes the input and identifies the patient as high-risk.The system instructs the patient to immediately go to the ED and notifies the nurses of the impending arrival of a critical case.Nurses then prepare for the patient’s arrival, ensuring they receive immediate treatment upon arrival.
Variations | Capacity Surge: If all local EDs are at full capacity, Mister Ed may recommend the patient either wait at home or seek alternative care at a primary care clinic or urgent care center.Distance Factor: Some patients may prioritize shorter travel distance over lower wait times, so Mister Ed allows filtering results by proximity.
Non-Functional | Scalability: The system should scale to support large numbers of users in dense urban areas with multiple EDs.Performance: The system must handle real-time data queries quickly, providing accurate and up-to-date information on ED capacity.Availability: The system must be available 24/7 since patients may need ED services at any time.Integration: Mister Ed must integrate seamlessly with hospital information systems to retrieve real-time data.
Issues | Data Accuracy: If the real-time data from hospitals is inaccurate or delayed, patients may select an ED expecting lower wait times, only to find it overcrowded when they arrive.Patient Mobility: Patients may not be willing or able to travel to a less crowded ED, especially if they are in severe pain or have mobility challenges.Hospital Participation: Not all hospitals may be willing to share their real-time capacity data with Mister Ed, reducing the system’s effectiveness in certain regions.

</div></b>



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