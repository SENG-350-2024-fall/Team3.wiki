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
  
  <!-- Questions for All Stakeholders-->
  <tr>
    <td>
      1. Are all stakeholders' roles and concerns listed in the AD? 
      <br><br> 2. Are concerns prioritized and addressed adequately in the documentation?  
      <br><br> 3. Does the architecture support the stakeholders’ ability to perform their roles effectively?
      <br><br> 4. Is there a rationale for key architectural decisions, and are these tied to ASRs?  
      <br><br> 5. Is the AD easy to navigate and comprehend for all stakeholders?   
    </td>
    <td>All Stakeholders</td>
    <td>
      1. Yes, all roles and concerns are listed.
      <br><br> 
      2. Yes, concerns are prioritized and addressed.
      <br><br> 
      3. Yes, the architecture supports stakeholder roles.
      <br><br> 
      4. Yes, decisions are tied to ASRs with rationale.
      <br><br> 
      5. Yes, the AD is easy to navigate and understand.
    </td>
  </tr>
  
  <!-- Final advice row -->
  <tr>
    <td colspan="4">5. Advice: Focus on ASRs and alignment with stakeholder needs across all groups.</td>
  </tr>
</table>

# Review 1
<table>
  <tr>
    <th colspan="2">Architects</th>
  </tr>
  <tr>
    <td>Are specific architecturally significant requirements (ASRs) identified and clear?</td>
    <td>The ASRs are mentioned, but they could be more explicit and defined in the document.</td>
  </tr>
  <tr>
    <td>Are ASRs prioritized and mapped to business goals?</td>
    <td>Business goals are stated, but there is no clear mapping to ASRs.</td>
  </tr>
  <tr>
    <td>Are the viewpoints and models used appropriate for capturing ASRs?</td>
    <td>Yes, the viewpoints and models seem appropriate, following standard templates.</td>
  </tr>
  <tr>
    <td>4a. Is there a rationale for key architectural decisions, and are these tied to ASRs?</td>
    <td>The rationale for decisions is provided, but the connection to ASRs is not always clear.</td>
  </tr>
  <tr>
    <td>4b. Are these decisions tied to ASRs?</td>
    <td>The architectural decisions are not explicitly linked to ASRs, but they appear to address them in a general sense.</td>
  </tr>
  <tr>
    <td>Are the trade-offs between competing architectural decisions documented?</td>
    <td>The document mentions some trade-offs, but a deeper analysis of competing decisions is lacking.</td>
  </tr>
  <tr>
    <td>Are dependencies between components or modules well-defined?</td>
    <td>Yes, the dependencies are clearly defined in the system diagrams.</td>
  </tr>
  <tr>
    <td>Is the documentation sufficient for developers to implement the architecture?</td>
    <td>The documentation provides a high-level overview, but more detailed implementation guidelines are needed.</td>
  </tr>

  <tr>
    <th colspan="2">Developers</th>
  </tr>
  <tr>
    <td>Can you identify the complete set of implementation units?</td>
    <td>Yes, the implementation units are clearly identified at a high level.</td>
  </tr>
  <tr>
    <td>Can you determine which units can be developed in parallel?</td>
    <td>Yes, based on the runtime and allocation views, parallel development seems feasible.</td>
  </tr>
  <tr>
    <td>Are dependencies between implementation units clearly defined?</td>
    <td>Yes, dependencies are well-documented in the diagrams and descriptions.</td>
  </tr>
  <tr>
    <td>Are the architectural constraints (e.g., patterns, styles, or principles) well-documented?</td>
    <td>Yes, the architectural constraints are detailed in the design section of the document.</td>
  </tr>
  <tr>
    <td>Is the architecture designed to support modular development and integration?</td>
    <td>Yes, the architecture is well-structured for modularity and integration.</td>
  </tr>

  <tr>
    <th colspan="2">All Stakeholders</th>
  </tr>
  <tr>
    <td>Are all stakeholders' roles and concerns listed in the AD?</td>
    <td>Yes, all roles and concerns are listed, but the concerns could be more detailed.</td>
  </tr>
  <tr>
    <td>Are concerns prioritized and addressed adequately in the documentation?</td>
    <td>The documentation addresses concerns, but prioritization could be more explicit.</td>
  </tr>
  <tr>
    <td>Does the architecture support the stakeholders’ ability to perform their roles effectively?</td>
    <td>Yes, the architecture supports most roles effectively, but more developer-centric details would improve the document.</td>
  </tr>
  <tr>
    <td>Are inconsistencies between views documented and resolved?</td>
    <td>There don’t seem to be any inconsistencies between views.</td>
  </tr>
  <tr>
    <td>Is the AD easy to navigate and comprehend for all stakeholders?</td>
    <td>Yes, the AD is well-structured and easy to follow for all stakeholders.</td>
  </tr>
</table>

# Review 2
<table>
  <tr>
    <th colspan="2">Architects</th>
  </tr>
  <tr>
    <td>Are specific architecturally significant requirements (ASRs) identified and clear?</td>
    <td>The ASRs are implied by the implementation of the system. But, the ASRs are not clearly identified.</td>
  </tr>
  <tr>
    <td>Are ASRs prioritized and mapped to business goals?</td>
    <td>Business goals are not clearly identified.</td>
  </tr>
  <tr>
    <td>Are the viewpoints and models used appropriate for capturing ASRs?</td>
    <td>Yes, the SAD follows the robust template from Carnegie Mellon University SENG.</td>
  </tr>
  <tr>
    <td>4a. Is there a rationale for key architectural decisions, and are these tied to ASRs?</td>
    <td>Yes, the decisions for including availability tactics and design patterns are detailed in the architectural approaches section.</td>
  </tr>
  <tr>
    <td>4b. Are these decisions tied to ASRs?</td>
    <td>These decisions are not explicitly tied to ASRs as the ASRs are not clearly identified. But one can derive the ASRs from these decisions.</td>
  </tr>
  <tr>
    <td>Are the trade-offs between competing architectural decisions documented?</td>
    <td>The implemented architectural decisions did not compete with each other and are best suited to support the system.</td>
  </tr>
  <tr>
    <td>Are dependencies between components or modules well-defined?</td>
    <td>Yes in the runtime and allocation views.</td>
  </tr>
  <tr>
    <td>Is the documentation sufficient for developers to implement the architecture?</td>
    <td>I don't know, I've never had to implement software from documentation.</td>
  </tr>

  <tr>
    <th colspan="2">Developers</th>
  </tr>
  <tr>
    <td>Can you identify the complete set of implementation units?</td>
    <td>On a high level, yes, but not on a very in-depth level.</td>
  </tr>
  <tr>
    <td>Can you determine which units can be developed in parallel?</td>
    <td>Yes in the runtime and allocation views.</td>
  </tr>
  <tr>
    <td>Are dependencies between implementation units clearly defined?</td>
    <td>Yes in the runtime and allocation views.</td>
  </tr>
  <tr>
    <td>Are the architectural constraints (e.g., patterns, styles, or principles) well-documented?</td>
    <td>Yes in the roadmap.</td>
  </tr>
  <tr>
    <td>Is the architecture designed to support modular development and integration?</td>
    <td>Yes.</td>
  </tr>

  <tr>
    <th colspan="2">All Stakeholders</th>
  </tr>
  <tr>
    <td>Are all stakeholders' roles and concerns listed in the AD?</td>
    <td>Yes, in the question set section.</td>
  </tr>
  <tr>
    <td>Are concerns prioritized and addressed adequately in the documentation?</td>
    <td>Yes, the SAD follows the robust template from Carnegie Mellon University SENG.</td>
  </tr>
  <tr>
    <td>Does the architecture support the stakeholders’ ability to perform their roles effectively?</td>
    <td>
      In the case of the architecture analyst stakeholder role, yes.  
      In the case of the developer role, I think more low-level documentation is needed.
    </td>
  </tr>
  <tr>
    <td>Are inconsistencies between views documented and resolved?</td>
    <td>Did not see any inconsistencies.</td>
  </tr>
  <tr>
    <td>Is the AD easy to navigate and comprehend for all stakeholders?</td>
    <td>Yes.</td>
  </tr>
</table>

# Results Analysis
The two reviews of the architecture document present a generally positive assessment but highlight areas for improvement, particularly in clarifying the connection between architectural decisions and architecturally significant requirements (ASRs). Both reviews agree that the architecture follows established templates and includes key viewpoints, such as runtime and allocation views, that are appropriate for capturing the system's needs. Furthermore, the overall structure is clear and easy to navigate for stakeholders.

One major issue raised across both reviews is the lack of explicit identification and prioritization of ASRs, which undermines the clarity of their connection to business goals and architectural decisions. While both reviews acknowledge that decisions are made with consideration for ASRs, they are not consistently tied to those requirements in the document. Additionally, the lack of a more detailed rationale for competing architectural decisions is flagged, especially in terms of trade-offs, which could be more thoroughly documented to provide greater transparency for stakeholders.

Developers, on the other hand, are generally satisfied with the clarity of implementation units and the definition of dependencies. Both reviews confirm that the modularity of the architecture supports parallel development and integration. However, Review 2 highlighted that more detailed low-level documentation would be beneficial for developers, a point not addressed in Review 1.

Overall, while the architecture document demonstrates a strong foundational structure and aligns well with most stakeholder needs, the critiques indicate that there is room for improvement in the areas of ASR clarity, decision-making rationale, and more detailed documentation for developers. These adjustments could enhance the document's usability and impact across all stakeholder groups.
