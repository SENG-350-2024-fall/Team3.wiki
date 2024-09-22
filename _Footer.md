![Usecase_1](https://github.com/user-attachments/assets/980a1070-607e-46a8-8163-9fa26028dcce)
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-460c0efc-7fff-019b-e5fb-9f2db8a8dff8"><div dir="ltr" style="margin-left:0pt;" align="left">
Use Case | Virtual_Triage_ED_Patients
-- | --
Description | The following use case allows the patients to access the virtual triage system through the Mister Ed platform. It assesses their condition and directs them accordingly in regard to whether the patient should visit a primary care provider, take over-the-counter medication, wait for further instructions, make a virtual appointment with a care provider, or visit the emergency department.
Actors | Primary Actor: PatientSecondary Actors: Primary Care Providers, ED System, Virtual Primary Care Providers, Triage Nurse/Assistant.
Assumptions | The triage algorithm accurately and successfully assesses patient symptoms.There is a communication link between the patient, Mister Ed, and the healthcare providers. The patient has access to the Mister Ed platform either through a dedicated app or a web application.
Steps | The patient opens the Mister Ed platform and selects the “Emergency Department Virtual Triage” option on the screen.The system prompts the user to provide details of their symptoms through a questionnaire.The system processes the information provided using the triage algorithm implemented in the application.The system evaluates whether the symptoms require an immediate ED visit, can be treated by a primary care provider, be managed with home remedies, or can be further expanded upon by setting up a meeting/call with a care provider. Based on the assessment above:If the situation is urgent, the patient is advised to proceed to the nearest EDIf non-urgent, the user is given options such as booking a General Practitioner appointment or using over-the-counter medicationIf intermediate, the patient is notified of the possibility of a remote consultation or a follow-up.
Variations | The patient may skip questions or potentially provide unclear or incorrect answers, in which case the system, can escalate the situation to a live nurse or a clinicianThe patient may prefer to see a general practitioner in person rather than complete the virtual triage.
Non-Functional | The system must respond within a 30 second periodThe virtual triage must meet a 95% accuracy threshold for symptom evaluation.
Issues | How would a system handle incomplete, incorrect, or ambiguous patient information?What kind of inputs should the questionnaire accept (images, voice recordings, videos, text, etc..)?

</div></b><!--EndFragment-->
</body>
</html>