## Tasks
A task is a discrete piece of work that must be completed by the user prior to sending the submission through for approval. Tasks are allocated to a submission dependent on how the user answers questions in the pillar questionnaire. Once the pillar questionnaire has been submitted, the SDLT will check the answers and create a list of tasks to be completed. These tasks will be displayed on the summary screen for the user. All allocated tasks must be completed before the submission can be sent for approval.

_Note: If two questions in the same pillar create the same task, only one instance of that task will be created for the user to complete. A pillar therefore can have multiple paths to creating the same task without causing issues._

_Note: Tasks can be configured to have approval groups on them. The task will be marked as "awaiting approval" when the user completes it. Once it has been approved, it'll be marked as "Approved by X". Only after it's approved will the SDLT consider it complete._

Tasks can be any of the 5 major object types within the SDLT. The currently supported types are:
1. Questionnaire
2. Risk Questionnaire
3. Selection
4. Control Validation Audit
5. Security Risk Assessment

#### Questionnaire
A Questionnaire Task functions the same as a pillar questionnaire. The user is asked questions that are either input or action types and provide data to the SDLT. The questionnaire task is designed to solicit information from the user.

A questionnaire task can be configured to provide a result on completion. This allows for use-cases where the user is asked to answer some yes/no questions to inform a specific output (e.g. The classification of information through the "Information Classification" task).

#### Risk Questionnaire
The risk questionnaire functions the same as a questionnaire, except that it has added functionality when completed. The risk questionnaire will display a list of risks and ratings when completed. The risks and ratings are defined within individual questions (see default "Initial Risk Impact" task).

The default SDLT configuration uses the risk questionnaire as the first part of the digital security risk assessment. The Initial Risk Impact task will calculate an initial risk impact position. 

#### Selection (aka Component Selection)
The selection task is used as part of the digital security risk assessment. It will allow a user to pick different security components to assign to their deliverable. Each security component has it's own set of controls that can be implemented as part of the delivery to reduce the current trisk rating.

#### Control Validation Audit
The control validation audit task will use the security components chosen via the selection task to display a list of security components and controls to the user. Each control will have a description, implementation guidance, evidence of implementation and implementation status. The control validation audit information is used by the security risk assessment task to calculate the current risk rating.

#### Security Risk Assessment
The security risk assessment task takes information from risk questionnaire, selection and control validation audit tasks to build a view of the current risk position. This task is non-interactive and used as a display mechanism to the user. As the user updates the implementation status of controls in the control validation audit, the security risk assessment task will automatically update the current risk rating value.

Once all other tasks have been marked as 'complete', the security risk assessment can be finalized to mark it as complete. This will allow the user to submit their submission through for approval.

# Default Task List
The default tasks that are provided and implemented with the SDLT are:
The default tasks provided with the SDLT are:
* Information Classification - Determination of the classification of information based on New Zealand Government standards.
* Penetration Test - The collection of penetration test and remediation information
* Initial Risk Assessment - The initial risk rating for a deliverable based on high level information
* Controls Validation Audit - Attestation that controls have been implemented as required
* Third-Party PCI-DSS Assessment - A questionnaire asking user to provide evidence of the 3rd parties PCI-DSS status
* Security Risk Assessment link - A questionnaire, requests a link to a completed SRA document/spreadsheet
* PCI-DSS Assessment - A questionnaire, asks user to attest to the PCI-DSS 3.2 SAQ-A requirements
* Certification and Accreditation - A questionnaire, asks user to provide link to a completed C&A document
* Information and Data Management Assessment - A questionnaire, asks user to provide information relevant to their information management
* SaaS Penetration Test - A questionnaire, asks user to provide recent penetration test and remediation report from vendor
* Do I need the SDLT? - A questionnaire, linked to the landing page, provides guidance on what SDLT pillar is suitable for users deliverable type
* Security Risk Assessment - A security risk assessment ask, used for the DSRA
* Initial Risk Impact Assessment - A risk questionnaire, determines the initial risk position for the security risk assessment
* Digital Security Risk Assessment Tutorial - A questionnaire, provides tutorial information for the DSRA
* Control Validation Audit - A control validation audit, used to provide control information to the DSRA
* Web Security Configuration - A questionnaire, asks user to check/report on SSL/TLS and HTTP Headers security position
* Release Notes - A questionnaire, asks user to provide release notes for the technical change
* Simplified GCIO105 - A questionnaire, shortened version of the GCIO105 questionnaires suited for use by Transport Agency


The SDLT also contains tasks that have been loaded, but are not implemented. This means that they will not be spawned on any submissions, as they do not have any questions that will allocate them.
* GCIO105 - A carbon copy of the DIA ICT Cloud Security Risk Assessment spreadsheet provided to Agencies for use when vetting external organisations
* GCIO105 Agency - The GCIO105 questions for the Agency to complete
* GCIO105 Vendor - The GCIO105 questions for the vendor to complete questions
* Privacy Threshold Assessment - A digital implementation of the Transport Agencies 2019 PTA
* Privacy Impact Assessment - A digital implementation of the Transport Agencies 2019 PIA
* Component Selection - A selection task
* Control Validation Audit (JIRA) - A control validation audit task that creates issues in JIRA to track implementation status
* JIRA Product Management - Defunct
* SaaS Digital Security Risk Assessment Tutorial - Not yet implemented



