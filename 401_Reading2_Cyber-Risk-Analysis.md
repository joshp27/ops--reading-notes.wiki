# Ops 401:Readings 3: Cyber Risk Analysis


*This topic is relevant because it discusses what Cyber Risk Analysis.* 

## **Consider a bank ATM that allows users to access bank account balances. What measures can the ATM incorporate to cover the principles of the CIA triad?**

**Integrity: Detect modification of information**

The integrity of information denotes protecting sensitive information from being modified by unauthorized parties.

Key areas for maintaining confidentiality:

- Implement encryption using integrity-based algorithms
- Prevent intentional or malicious modification (message digest, MAC, digital signatures)

## **Name three best practices that support the CIA triad.**

**Separation of duties:** Prevents any one person from becoming too powerful within an organization. This policy also provides singleness of focus. For instance, a network administrator who is concerned with providing users access to resources should never be the security administrator. This policy also helps prevent collusion as there are many individuals with discrete capabilities. Separation of duties is a preventative control.

**Mandatory vacations:** Prevents an operator from having exclusive use of a system.  Periodically, that individual is forced to take a vacation and relegate control of the system to someone else. This policy is a detective control.

**Need to know:** In addition to clearance, users must also have a “need to know” to access classified data.

**Dual control:** Requiring more than one user to perform a task.

## **What are the three stages of the risk management lifecycle? What is each stage’s main goal or objective?**

**Risk assessment**
Looks at risks corresponding to identified parameters for a specific period and must be reevaluated periodically. Managing risks is an ongoing process. The following steps are officially part of a risk assessment as per NIST 800-30:

- System characterization
- Threat identification
- Vulnerability identification
- Control analysis
- Likelihood determination
- Impact analysis
- Risk determination
- Control recommendation
- Results documentation

**Risk analysis**

> Risk can be analyzed through a qualitative and quantitative lens.

>  Qualitative analysis is subjective in nature and uses words like “high,” “medium,” “low” to describe the likelihood and severity of the impact of a threat exposing a vulnerability.

> Quantitative analysis is objective and numbers-driven. It requires more experience than qualitative analysis and involves calculations to determine a dollar value associated with each risk element. Business decisions are fundamentally driven by this type of analysis. It is essential in order to conduct a cost/benefit analysis

**Key pointers to be remembered for risk analysis include:**

- AV: Asset value
- EF: Exposure factor
- ARO: Annual rate of occurrence
- Single loss expectancy = AV * EF
- Annual loss expectancy = SLE * ARO
- Risk value = probability * impact (Probability is how likely it is for the threat to materialize and impact the extent of the damage)


**Mitigating risk**

There are three acceptable responses to risk mitigation:

- Reduce
- Transfer
- Accept

Organizations need to continue to monitor for risks. How an organization decides to mitigate business risks becomes the basis for security governance and policy.


[Refrences](https://resources.infosecinstitute.com/certification/security-risk-management/)


### *Things I want to know more about.* 
- Is mandatory time off paid?