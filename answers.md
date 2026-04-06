Task 1 — Classify and Handle PII Fields:

Direct PII needs to be dropped
Indirect PII needs to be masked
Sensitive data needs to be Pseudonymize

Field	         Type of PII	           Action	                 Comments
full_name     	Direct PII	            Drop	        It can identify the person & not needed fror research.
email	          Direct PII	            Drop	        It identifies a person and is a sensitive contact information.
date_of_birth	  Indirect PII	          Mask	        The exact DOB can identify a person.
zip_code	      Indirect PII	          Mask	        ZIP code combined with DOB & job can identify individuals.
job_title	      Indirect PII	          Keep	        It does not directly identify a person and may needed for a research.
diagnosis_notes	Sensitive Personal Data	Pseudonymize	Medical info is sensitive; remove identifiers but keep medical info for research.


Task 2 — Audit the API Script for Ethical Compliance:

Issue 1 - Hardcoded API Key >> This is a security risk because if the code is shared on GitHub, anyone can see and misuse the API key and violates TOS.
Issue 2 - Storing Raw Personal Data Permanently >> The script stores all patient records permanently without removing personal information. 
                                                   This violates data privacy principles because personal data should be anonymized before storing or sharing with external partners.
