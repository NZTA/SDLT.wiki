## Certification and Accreditation
With the release of SDLTv3 in late 2021 we will introduce an automated Certification and Accreditation (C&A) process.

The C&A process will include:
- A new task type to automatically generate the Accreditation Report.
- New approval stages for certification and accreditation authorities.
- Issuing of Accreditation against Services stored in back-end Service Inventory.

For more information on Certification and Accreditation please check out [this link](https://www.nist.gov/nvlap/accreditation-vs-certification)

### The 100,000ft view
The C&A will be delivered through a new task that will take information from per-determined groups and build an automated memo. The entire C&A process has been designed to be relatively inflexible in terms of customization. This is to promote standardization of Certification and Accreditation across multiple organizations.

The C&A task can only be completed by members of the Security Architect SDLT security group. It will automatically pull data relating to Information Classification, Digital Risk and Task recommendations.

Two new approvals will be added to any submission with a C&A task. The first is a certification authority who are responsible for ensuring the process has been followed and completed to a suitable standard. The second is the accreditation authority who will grant accreditation resulting in the issuance of an accreditation for the defined service.

The back-end of the SDLT has a service inventory. This is a list of services and respective business owners. Each service has a list of accreditation with issue and expiration date to determine the overall Certification and Accreditation status of the service.

### The C&A Task
The C&A task will have 6 questions that need to be completed by the Security Architect.
1. A basic description of the change/project being delivered.
2. The name of the service to be accredited.
3. The information classification for the accreditation.
4. The results of the Digital Security Risk Assessments.
5. The scope of the accreditation and associated components.
6. The recommended type and period of the accreditation.

Once all questions have been completed, a review of the final report will be shown for the Security Architect to accept.

### Issuing an Accreditation
Any submission with a C&A task will be required to complete two extra approval stages to verify certification and grant accreditation.

The certification authority will decide to grant or deny certification.

The accreditation authority will decide to issue or deny accreditation.

_Note: If either authority deny the submission, then it's overall status will be denied. But it is possible for the certification authority to deny certification and the accreditation authority to still grant accreditation. Business rules will dictate how this is to be handled, but it would be expected that in this scenario the accreditation period would be short (1-3 months) to allow for remediation._

### Special Considerations
1. The C&A task has been purposely designed to not be configurable. We want to standardise the certification and accreditation while simplifying it as much as possible.
2. The C&A task will pull information classifcation from a task named "Information Classification". You can define your own results for that task as you wish, but the default values are that of the New Zealand Government's Information Classifications.
3. The Digital Security Risk Assessment is automatically pulled into the C&A task. No inclusion of manual risk assessment values are supported.
4. Tasks that have recommendations loaded (new functionality) will automatically be added to the C&A memo as well.


