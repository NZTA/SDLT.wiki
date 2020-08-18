## Digital Security Risk Assessment (DSRA)
The DSRA is a combination of a security risk assessment and patterns delivery for the user. By being a mechanism for the delivery of technology and security patterns, delivery teams are encouraged to engage with the SDLT and DSRA as early as possible.

The DSRA is designed to provide an end-to-end approach to security within the concept of delivery. Controls are provided to the user with an initial risk impact position at (or before) high-level design. The delivery team can then asses what controls, technologies and patterns are appropriate for the deliverable and plan around that. The DSRA represents this by introducing gamification and shopping-down risk.

A key aspect of digitizing the security risk assessment process is the move from a qualitative to quantitative approach. Where the assessment of impacts and likelihoods is traditionally done through risk workshops, the DSRA handles this internally.

_Note: For the rest of this page, we'll refer to a control that has not been implemented as a treatment in line with traditional risk terminology._

### The 100,000ft view
The DSRA process is score based. The delivery team will get an impact score and a likelihood score. They'll be able to shop-down their scores by picking treatments from the recommended treatment list that fit with their delivery.

A delivery team can pick from a list of available treatments those that:
* Fit within the time and budget allowed
* Reduce the risk position to an acceptable “Low”
As each treatment is implemented, the risk value shown in the DSRA moves. This provides an ongoing “live” view of risk to the delivery team. 

This process can be started after the high-level design is understood, so at the very beginning of the project life-cycle. The decision of controls to be implemented to shop-down risk can be incorporated into the high-level design with the knowledge that the final risk rating will be acceptable to the agency. This provides full transparency to the delivery team and persons accepting risk on behalf of the Agency.

The DSRA purposely sets out to gamify the risk assessment process. Everything within the DSRA has scores attached to it that influence the level of risk up or down. This encourages delivery teams to work with the DSRA to figure out the best return on investment for them. They can choose controls that work best with their delivery time-frames and budgets, but ultimately bring their final risk position down to an acceptable level.

### What are the Risks
The SDLT ships with a pre-configured DSRA that represents 6 risks. These risks represent the CIA triad as well as some practical risks that are applicable to the Transport Agency. Removal of risks is not necessary if they are not applicable to your scenario. Risks will only show up in the DSRA when they have an assigned impact through the Risk Questionnaire.

1. Information Disclosure (incl Privacy Breach) – The information is disclosed to an unauthorised internal or external party.
2. Information Modification – The information is changed, removing data integrity and truth.
3. Information Loss – The Agency loses the information and all backups.
4. Sustained Service Unavailability – The service is gone for an extended or indefinite period.
5. Degraded Service Performance – The service is having sustained performance issues.
6. Human Damage or Loss of Life – A person is harmed, or person(s) are killed.

### Controllable vs Absolute Risk
The move from a manual qualitative risk framework to a digital quantitative risk framework does require some key changes to the way risk is measured and reported. One of the key changes required is the move from "Absolute" to "Controllable" risk.

Absolute risk means all risk of the encompassing environment, data or systems. A traditional risk assessment methodology will consider the absolute risk and use this as a starting point for the recommendation of treatments. 

The DSRA looks only at controllable risk. This means risk that is within the control of the delivery team for the deliverable that is being accessed. It is expected that all controllable risk be "Low" as reported by the DSRA for a delivery to continue to production.

### Impact x Likelihood = Current Risk Rating
The DSRA uses the traditional approach of having a matrix and calculating the risk rating by looking up Impact x Likelihood. This approach was purposely retained to make it easier to understand for users. It is expected that most people are familiar with tradtional  

![Hipster Greyhound](https://github.com/Zaita/DevOpsTest/blob/master/hipster_greyhound.jpg)

### Calculating: Impact
### Calculating: Likelihood
### Calculating: Current Risk Rating
### Calculating: Treatments and Controls
### Security Components and Controls
### Baseline Control Set

