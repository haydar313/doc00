# Ask for credentials

!!! tip
    Since May 2024, we have also a [Databricks hosted on AWS](https://stellantis-ict-datalab.cloud.databricks.com/) for NA project. Here is the [NA documentation](https://shiftup.sharepoint.com/sites/StellantisICTDataEngineering){:target="_blank"} to access to this environment. More information in [this section](../../development_guidelines/databricks/na_env_specificities.md){:target="_blank"}

### Requesting Access with REUNIS

For all users (xP or xF), credentials in relation with the Lakehouse (Snowflake/Databricks) should be requested through [Access Services](../../glossary/glossary.md#access-service) (AS) using the [**REUNIS Self-service interface**](https://reunis.inetpsa.com/reunis/features/self-hub).

Here is how to proceed (and you can find the REUNIS documentation [here](http://dsin-vous-accompagne.inetpsa.com/index.php?id=4977&L=2)).

![image](../../datalab/reunis_pic.png)

- If the user finds the desired service then he can request it himself.
- If the user does not find the service then he has to write an email to `reunis-security-contacts@stellantis.com` in order to request the publication of the service in his security perimeter.
- When the applicative service is published in his security perimeter then the user can request the service with REUNIS self-service feature.


### To request Snowflake/Databricks Access Service


=== "For Global Azure env (databricks, snowflake) & EE Reginal Snowflake"


	You should request a **SNFx** in the step 1 ('Select service') and indicate a **valorisation** in the step 2 ('Enter the details of assignments of your request'). **Just select the right SNFx and valorisation based on the tables below.**

	* Select the right SNFx according to your domain

	|AS Code  	|Content   |
	|-----------|----------|
	|SNFF	|SNOWFLAKE AFS - **After Sales** Snowflake users|
	|SNFT	|SNOWFLAKE CRM - **Customer Relationship Management** Snowflake users|
	|SNFG	|SNOWFLAKE ENG - **Engineering** Snowflake users|
	|SNFH	|SNOWFLAKE FIN - **Finance** Snowflake users|
	|SNFI	|SNOWFLAKE HRC - **Human Resources** Snowflake users|
	|SNFJ	|SNOWFLAKE MFG - **Manufacturing** Snowflake users|
	|SNFL	|SNOWFLAKE PUR - **Purchasing** Snowflake users|
	|SNFM	|SNOWFLAKE QLT - **Quality** Snowflake users|
	|SNFN	|SNOWFLAKE SAL - **Sales** Snowflake users|
	|SNFO	|SNOWFLAKE SCM - **Supplier Chain Management** Snowflake users|
	|SNFVC	|SNOWFLAKE CEC - **Call center** Snowflake users|
	|SNFVD	|SNOWFLAKE CXS - **Customer experience** Snowflake users|
	|SNFVI  |SNOWFLAKE ICT - **ICT** Snowflake users|
	|SNFVH  |SNOWFLAKE PLA - **Planning** Snowflake users|
 	|SNFVK  |SNOWFLAKE MEA - **MEA snowflake account**|


	* Select the right valorisation according to your need	
 
	For the LAB access (to perform some exploration or POC in Databricks Notebooks for example), the value to chose is 'DTSANA'.

	!!! tip
		- If you need to request access for STAGE env, you have to request the valorisation **ITDEV** instead of **DTSANA**
                - If you need to request access for PROD env, for LLMOps or Run Level 2, you have to request the valorisation **AIOPS** instead of **DTSANA**
		- If you need to request access for C3 env, you have to request the SA : SNFU with [**domain code valorisation**](../../lhs_reference/business_domain_code.md)
		- If you need to request access for PI env, you have to request the SA : SNFVA with [**domain code valorisation**](../../lhs_reference/business_domain_code.md)


=== "For regional NA AWS env (Databricks, Snowflake)"

	For Databricks NA AWS access

	|AS Code  	|Content   |
	|-----------|----------|
	|KNAJ	|Databricks & snowflake access for Data Scientists - with **domain code valorisation**|

	Possible value for the valorisation : 

	|Code|Business domain|
	|----|---------------|
	| AFS |**Aftersales**|
	| COM |**Commercial**|
	| CRP |**Corporate**|
	| DLR |**Dealer Network**|
	| ENG |**Engineering**|
	| FIN |**Finance**|
	| HRC |**Human Resources**|
	| ICT |**Information & Communication Technology**|
	| MFG |**Manufacturing**|
	| MKT |**Marketing**|
	| PRC |**Procurement**|
	| PDT |**Product**|
	| QLT |**Quality**|
	| SAL |**Sales**|
	| SCM |**Supply Chain**|
	| TRN |**Training**|
	| WTY |**Warranty**|
	| CXS |**Customer Experience**|
	| DCO |**Datascience Comm**|
	| DIN |**Datascience Indus**|
	| CDP |**Datascience CDP**|


	!!! tip
		- If you need to request access for STAGE env, you have to request the SA : KNAG with **domain code valorisation** you have above
                - If you need to request access for PROD env, for LLMOps or Run Level 2, you have to request the SA : KNAL with **domain code valorisation** you have above
		- If you need to request access for C3 env, you have to request the SA : KNAE with **domain code valorisation** you have above
		- If you need to request access for PI env, you have to request the SA : KNAF with **domain code valorisation** you have above


The other snowflake roles are listed below:

![image](../../datalab/snowflake/img/snf_roles.png)

### Github SA Code

You should request **SNFCI** in the step 1 ('Select service') and indicate a **valorisation** in the step 2 ('Enter the details of assignments of your request').

Possible values for valorisation: [**domain code valorisation**](../../lhs_reference/business_domain_code.md)  

!!! tip
	- If you wish to work with multiple domains, it is necessary to request all associated Access Services (AS) accordingly.
	For SNFx, but also for SNFCI with 'domain' valorization.
	- Before to start a new AI project, please add project information (even if it's a PoC or Idea) into [brightidea](https://stellantis.brightidea.com/ct/ct_a_enter_idea.bix?c=67A3110F-D7F2-11EE-8FD1-0AE0F61E5A87). This is important to have a traceability of all projects that Stellantis is working on.

### GitHub SaaS Access (SVRI)

Request the application service **SVRI** for your personal user in [REUNIS](https://reunis.inetpsa.com/reunis/features/self-hub). This service allows connection to **GitHub SaaS** and being part of GitHub users.

!!! warning "Required for all project users"
	All project users must request **SVRI** access.
