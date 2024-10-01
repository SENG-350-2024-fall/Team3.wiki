![Screenshot 2024-09-30 at 1 47 35 PM](https://github.com/user-attachments/assets/b390c470-d28c-45e1-8c69-f3c469cfc382)

| **Description**          | Mister Ed offers patients a tool to compare the real-time capacity of nearby EDs, helping them choose the best location for quicker service. By displaying current load and average wait times at each facility, the system optimizes patient distribution across hospitals, reducing wait times and overloading. |
|--------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Actors**               | Nurse, Patient, Mister Ed system, ED staff                                                                                                                                                      |
| **Assumptions**          | The virtual triage system is capable of assessing high-risk conditions accurately. Mister Ed has access to real-time updates provided by Nurses and the ability to adjust priorities. Patients have internet access and the ability to use the system. ED staff receive notifications about critical cases instantly. |
| **Steps**                | 1. The patient uses the Mister Ed system to report symptoms such as severe chest pain. <br> 2. The system collects relevant information about symptoms, medical history, and any pre-existing conditions. <br> 3. Mister Ed analyzes the input and identifies the patient as high-risk. <br> 4. The system instructs the patient to immediately go to the ED and notifies the nurses of the impending arrival of a critical case. <br> 5. Nurses then prepare for the patient’s arrival, ensuring they receive immediate treatment upon arrival. |
| **Variations**           | - **Capacity Surge**: If all local EDs are at full capacity, Mister Ed may recommend the patient either wait at home or seek alternative care at a primary care clinic or urgent care center. <br> - **Distance Factor**: Some patients may prioritize shorter travel distance over lower wait times, so Mister Ed allows filtering results by proximity. |
| **Non-Functional**       | - **Scalability**: The system should scale to support large numbers of users in dense urban areas with multiple EDs. <br> - **Performance**: The system must handle real-time data queries quickly, providing accurate and up-to-date information on ED capacity. <br> - **Availability**: The system must be available 24/7 since patients may need ED services at any time. <br> - **Integration**: Mister Ed must integrate seamlessly with hospital information systems to retrieve real-time data. |
| **Issues**               | - **Data Accuracy**: If the real-time data from hospitals is inaccurate or delayed, patients may select an ED expecting lower wait times, only to find it overcrowded when they arrive. <br> - **Patient Mobility**: Patients may not be willing or able to travel to a less crowded ED, especially if they are in severe pain or have mobility challenges. <br> - **Hospital Participation**: Not all hospitals may be willing to share their real-time capacity data with Mister Ed, reducing the system’s effectiveness in certain regions. |


| **Description**          | Conduct a virtual assessment of the patient's symptoms to determine the appropriate course of action. |
|--------------------------|-----------------------------------------------------------------------------------------------------|
| **Actors**               | Nurse, Patient                                                                                      |
| **Assumptions**          | Patient has access to the internet and is registered in the system.                               |
| **Steps**                | 1. Patient initiates virtual triage. <br> 2. Nurse conducts the triage. <br> 3. Nurse assesses symptoms and provides recommendations. |
| **Variations**           | If the nurse determines the patient needs in-person evaluation, they will refer the patient to the ED. |
| **Non-Functional**       | The system should be accessible and responsive during peak hours.                                 |
| **Issues**               | Internet connectivity issues may affect the triage process.                                      |

| **Description**          | Provide medical advice and guidance to patients who contact the hotline.                          |
|--------------------------|-----------------------------------------------------------------------------------------------------|
| **Actors**               | Nurse, Patient                                                                                      |
| **Assumptions**          | Patient contacts the nurse through a functioning hotline.                                          |
| **Steps**                | 1. Patient calls the hotline. <br> 2. Nurse answers the call. <br> 3. Nurse provides advice based on the patient’s concerns. |
| **Variations**           | If the nurse determines the patient requires further assistance, they will advise a visit to the ED or a primary care clinic. |
| **Non-Functional**       | The hotline should have minimal wait time for patients.                                            |
| **Issues**               | High call volume may lead to longer wait times for patients.                                       |

| **Description**          | Assess patients in-person to determine urgency and required care.                                 |
|--------------------------|-----------------------------------------------------------------------------------------------------|
| **Actors**               | Nurse, Patient, ED                                                                                 |
| **Assumptions**          | Patient arrives at the ED for in-person triage.                                                  |
| **Steps**                | 1. Patient arrives at the ED for in-person triage. <br> 2. Nurse conducts the triage assessment. <br> 3. Nurse determines the urgency and nature of the patient's condition. |
| **Variations**           | If the patient is stable, the nurse may recommend they wait at home until called back.           |
| **Non-Functional**       | The triage process should be completed within a reasonable time frame.                           |
| **Issues**               | Inadequate space or staff may slow down the triage process.                                      |

