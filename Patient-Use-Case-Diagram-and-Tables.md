<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-10a4c494-7fff-e2d4-d26c-119ee4268018"><div dir="ltr" style="margin-left:0pt;" align="left">
Use Case | Wait at Home until notified
-- | --
Description | The following case shows a patient which completes the Virtual Triage and is told to wait at home until notified.
Actors | Primary Actor: PatientSecondary Actor: ED System
Assumptions | The ED system makes a correct assessment of the patient.The patient gives truthful answers to the questions asked to them.
Steps | The patient logs into the system.The patient completes the Virtual Triage.The patient is told that they should stay home until notified.
Variations | The patient might try to change answers and try triage again to get sooner treatment or still go in person sooner than assessed.
Non-Functional | The ED system must ensure the patient receives notification within 30 seconds max after finishing assessment.
Issues | Patients might try to do more assessments to get treatment sooner.

</div></b><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-81c95798-7fff-566e-6116-cb22584a5348"><div dir="ltr" style="margin-left:0pt;" align="left">
Use Case | Home Treatment for Patient
-- | --
Description | The following case shows how a patient after being assessed by the Virtual Triage is instructed to stay home for treatment as it is treatable from home.
Actors | Primary Actor: PatientSecondary Actor: ED System
Assumptions | The ED system makes a correct assessment of the patient.The patient gives truthful answers to the questions asked to them.
Steps | The patient logs into the system.The patient completes the Virtual Triage.The patient is told that they should stay home and be treated themselves.
Variations | The patient might try to change answers and try triage again to get sooner treatment or still go in person sooner than assessed.
Non-Functional | The ED system must ensure the patient receives notification within 30 seconds max after finishing assessment.The ED system must give specific and practical instructions to the patient.
Issues | How can the system be informed that the patient followed the orders?

</div></b><!--EndFragment-->
</body>
</html>

![Screenshot 2024-09-23 232300](https://github.com/user-attachments/assets/649b67a1-8c68-4cb9-a727-4de4c76ac250)
