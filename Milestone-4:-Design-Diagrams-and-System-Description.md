# Decorator Pattern Class Diagram:

![DecoratorPattern](https://github.com/user-attachments/assets/3ef2acd1-bfef-41e0-aedd-fbd9c70af398)

# Form-View Pattern Class Diagram:

![FVpattern](https://github.com/user-attachments/assets/bfebd688-ed0a-4411-a6ef-0673b4c5cb17)

# Strategy Pattern Class Diagram:

![StrategyPattern](https://github.com/user-attachments/assets/cb55254c-f008-4b14-888d-36e84f557341)

# Factory Pattern Class Diagram:

![FactoryPattern](https://github.com/user-attachments/assets/01d315e4-e4f5-43e6-bbaf-ad8b7bff2bde)

# Model-View-Template Pattern Class Diagram:

![MVTpattern](https://github.com/user-attachments/assets/aba51b1b-1156-44a8-8d4f-a1044ed6eb7d)

# Updated Description:

The **Mister Ed** application is designed to enhance the efficiency and accessibility of Emergency Departments by streamlining the patient intake and triage process. As EDs often face overcrowding and long wait times, **Mister Ed** serves as a tool for both patients and healthcare providers, to manage healthcare needs more effectively. By the use of a virtual triage and knowledge of the current load EDs in their area, the system will assess the symptoms of patients who may require medical assistance at a nearby ED, and recommend the best course of action for each individual case - for instance, to attend the ED, attend a clinic, at home treatment, etc. This way, the patients who require immediate medical assistance can be given priority among others, and consequently, lines and wait times will significantly decrease. The **Mister Ed** system can also be interfaced by the healthcare workers at each respective ED. By using virtual triages, the application not only improves operational efficiency but also elevates the overall patient experience in emergency healthcare settings.

# Old one:

The **Mister Ed** application is designed to enhance the efficiency and accessibility of Emergency Departments by streamlining the patient intake and triage process. As EDs often face overcrowding and long wait times, **Mister Ed** serves as a tool for both patients and healthcare providers, to manage healthcare needs more effectively. By the use of a virtual triage and knowledge of the current load EDs in their area, the system will assess the symptoms of patients who may require medical assistance at the closest ED, and recommend the best course of action for each individual case - for instance, to attend the ED, attend a clinic, at home treatment, etc. This way, the patients who require immediate medical assistance can be given priority among others, and consequently, lines and wait times will significantly decrease. The **Mister Ed** system can also be interfaced by the healthcare workers at each respective ED. They will have access to patient information provided in the virtual triage, and can continuously monitor their condition and symptoms if required. By using virtual triages, the application not only improves operational efficiency but also elevates the overall patient experience in emergency healthcare settings.

# Reasons for change:

Our team has made the decision to not implement the features of checking the patient's symptoms, and monitoring their condition from the Doctor/Nurse interface because the time frame was not enough to build that part as well. After all, they were complex requirements. Therefore, we prioritized our time and resources for the user side over the rest because we considered the patient side to be more important.

# Updated Diagrams:

After updating our diagram in milestone 3 we tried to stick closely do them so this milestone we didn't have many changes to make. Our few changes include:

### Sequence Diagrams:

We Reverted this sequence diagram back to our original one in milestone 2, as we had enough to time implement the feature:

![image](https://github.com/user-attachments/assets/acf60a69-0c37-49be-8ee0-dda4d4943893)

### Level 1 DFD

Similarly we change this one back to the milestone 2 version because the feature was easier than expected to implement and we felt it was a useful addition to the application.

![Capture](https://github.com/user-attachments/assets/62690d9b-463b-475c-bc25-7098c2bb00a8)

### ERD

Lastly, in this diagram we brought back the Scheduler, but changed Shift, or appointment times, as we felt the shifts are up to the hospitals admins, but the patients appointments and the times for the nurses and doctors to see the patients is something we should have.

![Capture](https://github.com/user-attachments/assets/b5994ff5-aab3-42f7-a236-3047d0db2e42)

