# Question Set
<table>
  <!-- First three rows with all columns merged -->
  <tr>
    <td colspan="4">1. Question Set Name: Architecture Review</td>
  </tr>
  <tr>
    <td colspan="4">2. Purpose: Assess architecture to meet stakeholder needs and document decisions.</td>
  </tr>
  <tr>
    <td colspan="4">3. Stakeholders and Concerns: Architects, Developers, Business Managers, Analysts, Acquirers</td>
  </tr>
  
  <!-- Fourth row with four columns -->
  <tr>
    <td>4. Questions</td>
    <td>4a. Respondents</td>
    <td>4b. Expected Answers</td>
    <td>4c. Criticality</td>
  </tr>
  
  <!-- Questions for Architects -->
  <tr>
    <td>
      1. Are specific architecturally significant requirements (ASRs) identified and clear?  
      <br><br> 2. Are ASRs prioritized and mapped to business goals?  
      <br><br> 3. Are the viewpoints and models used appropriate for capturing ASRs?  
      <br><br> 4. Is there a rationale for key architectural decisions, and are these tied to ASRs?  
      <br><br> 5. Are the trade-offs between competing architectural decisions documented?  
      <br><br> 6. Are dependencies between components or modules well-defined?  
      <br><br> 7. Is the documentation sufficient for developers to implement the architecture?  
    </td>
    <td>Architects</td>
    <td>
      1. Yes, ASRs are identified and documented.  
      <br><br> 2. ASRs are clearly prioritized.  
      <br><br> 3. Models are appropriate and sufficient.  
      <br><br> 4. Decisions are tied to ASRs.  
      <br><br> 5. Trade-offs are documented.  
      <br><br> 6. Dependencies are clearly defined.  
      <br><br> 7. Documentation meets developer needs.  
    </td>
    <td rowspan="5">High</td>
  </tr>
  
  <!-- Questions for Developers -->
  <tr>
    <td>
      1. Can you identify the complete set of implementation units?  
      <br><br> 2. Can you determine which units can be developed in parallel?  
      <br><br> 3. Are dependencies between implementation units clearly defined?  
      <br><br> 4. Are the architectural constraints (e.g., patterns, styles, or principles) well-documented?  
      <br><br> 5. Is the architecture designed to support modular development and integration?  
    </td>
    <td>Developers</td>
    <td>
      1. All implementation units are identified.  
      <br><br> 2. Parallel development is feasible.  
      <br><br> 3. Dependencies are clearly defined.  
      <br><br> 4. Constraints are well-documented.  
      <br><br> 5. Modular development is supported.  
    </td>
  </tr>
  
  <!-- Questions for Business Managers -->
  <tr>
    <td>
      1. Are the business goals and their corresponding ASRs clearly documented?  
      <br><br> 2. Is there traceability from business goals to technical decisions and risks?  
      <br><br> 3. How does the architecture mitigate identified risks to business objectives?  
      <br><br> 4. Does the architecture support scalability for future business growth?  
      <br><br> 5. Are the long-term costs of maintaining and evolving the architecture estimated?  
    </td>
    <td>Business Managers</td>
    <td>
      1. Goals and ASRs are documented.  
      <br><br> 2. Traceability exists.  
      <br><br> 3. Risks are mitigated effectively.  
      <br><br> 4. Architecture supports scalability.  
      <br><br> 5. Costs are estimated.  
    </td>
  </tr>
  
  <!-- Questions for Analysts -->
  <tr>
    <td>
      1. How does the architecture handle user authentication and authorization?  
      <br><br> 2. Are data protection mechanisms (e.g., encryption, secure storage) in place?  
      <br><br> 3. Are common vulnerabilities (e.g., SQL injection, XSS) addressed?  
      <br><br> 4. Is there documentation for security testing procedures?  
      <br><br> 5. Are there contingency plans for data breaches or system failures?  
    </td>
    <td>Analysts</td>
    <td>
      1. Robust authentication is implemented.  
      <br><br> 2. Data protection measures are in place.  
      <br><br> 3. Vulnerabilities are addressed.  
      <br><br> 4. Security testing is documented.  
      <br><br> 5. Contingency plans exist.  
    </td>
  </tr>
  
  <!-- Questions for Acquirers -->
  <tr>
    <td>
      1. Is the relationship between ASRs and business goals documented and traceable?  
      <br><br> 2. Does the architecture provide adequate information for procurement decisions?  
      <br><br> 3. Are all concerns addressed by at least one viewpoint or model?  
      <br><br> 4. Are the costs and benefits of key architectural decisions documented?  
      <br><br> 5. Is the AD complete and sufficient for analysis purposes?  
    </td>
    <td>Acquirers</td>
    <td>
      1. ASRs and goals are traceable.  
      <br><br> 2. Procurement information is adequate.  
      <br><br> 3. Concerns are addressed comprehensively.  
      <br><br> 4. Costs and benefits are documented.  
      <br><br> 5. AD is complete and sufficient.  
    </td>
  </tr>
  
  <!-- Final advice row -->
  <tr>
    <td colspan="4">5. Advice: Focus on ASRs and alignment with stakeholder needs across all groups.</td>
  </tr>
</table>

# Review 1
<table border="1" style="border-collapse: collapse; width: 100%;">
  <tr>
    <th>Question</th>
    <th>Answer</th>
  </tr>
  <tr>
    <td>Can you determine a test approach for the set of implementation units?</td>
    <td>Yes, by implementing unit tests for each component.</td>
  </tr>
  <tr>
    <td>Can you determine approaches for error handling, resource management, human-computer interaction, data management and persistence, variation and variability (e.g., across a product line or evolution over time), etc.?</td>
    <td>Yes, with continuous monitoring with a system heartbeat status.</td>
  </tr>
  <tr>
    <td>Can you tell how solid each decision is?</td>
    <td>The scope of the project is well-organized and concise. The decisions made aren't elaborate, but they make sense. Monitoring systems such as heartbeat helps with troubleshooting the system for errors and faults.</td>
  </tr>
  <tr>
    <td>Can you tell what needs to change as the result of entering a new cycle?</td>
    <td>Each component is well documented and they're able to be incrementally developed throughout multiple sprints.</td>
  </tr>
  <tr>
    <td>Do you understand how conformance to the AD will be determined?</td>
    <td>Nah.</td>
  </tr>
  <tr>
    <td>Can you determine which units can be cost-effectively tested in isolation?</td>
    <td>Yes. For instance, the triage submissions, patients interacting with hotline nurses, and the hospital locator can be tested in isolation.</td>
  </tr>
  <tr>
    <td>For each unit, can you determine what is needed (e.g., data, special hardware, other units) to test it?</td>
    <td>A computer, a server, a backup server.</td>
  </tr>
  <tr>
    <td>For each unit, can you determine what constitutes test success criteria?</td>
    <td>The triage ticket has successfully been delivered to the nurse; when the patient and hotline nurse are functionally able to communicate through the application.</td>
  </tr>
  <tr>
    <td>Can you test the system as a whole?</td>
    <td>Partially, the application testing off of different scenarios of what is currently realized.</td>
  </tr>
  <tr>
    <td>Can you identify open, partially resolved, or unresolved issues in the AD?</td>
    <td>Yes, I can't fully understand the triage functionality based off of the AD. The GUI is partially resolved - still a work in progress.</td>
  </tr>
  <tr>
    <td>Can you determine what is likely to change and how it impacts your design?</td>
    <td>Yes, the heartbeat monitoring has the potential to change. Also, the backup server may be obsoleted, as it seems unnecessary.</td>
  </tr>
</table>
