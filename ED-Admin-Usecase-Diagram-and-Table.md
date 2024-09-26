![Screenshot 2024-09-25 180011](https://github.com/user-attachments/assets/dc737ec7-73c1-4a69-8518-3c20ed05b4ac)

| Element           | Details |
|-------------------|---------|
| **Use Case**      | Managing Patient Notifications |
| **Description**   | The ED admin receives notifications from the patient regarding their current condition and well-being and are assessing the patient's urgency for medical assistance. |
| **Actors**        | Primary: ED Admin, Secondary: Patient |
| **Assumptions**   | The system is operational 24/7. The paramedics are able to receive real-time notifications. The virtual triage system is accurate in determining the need for intervention of the paramedics. |
| **Steps**         | 1. Virtual Triage system assesses patient symptoms and determines that the paramedics are needed.<br>2. Notification system identifies a need for intervention from the paramedics.<br>3. An alert is sent out to the nearest paramedic team that is available.<br>4. Paramedics receive and acknowledge the notification. |
| **Variations**    | If a notification is not acknowledged within a specific timeframe the system may escalate the notification. |
| **Non-Functional**| The system must be able to send out reliable and timely notifications.<br>The alerts should be clear and easily understandable. |
| **Issues**        | Dependency of the system on network availability and connection.<br>Delayed response times could happen if delays in notification occur. |