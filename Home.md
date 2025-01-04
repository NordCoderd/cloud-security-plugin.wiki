# Welcome to the *infrastructure-security* Wiki!

This wiki provides documentation for every implemented verification. Follow these guidelines to maintain clarity and consistency across rules.

---

## Guidelines for Describing Rules

1. **Assign an External ID to Each Rule**  
   1.1 The ID should start with the supported prefix and end with **IS** (Infrastructure Security).  
   &nbsp;&nbsp;&bull; **Dockerfile → DFIS**  
   &nbsp;&nbsp;&bull; **docker-compose → DCIS**  
   1.2 Follow the prefix with a three-digit order number in **XXX** format.  
   &nbsp;&nbsp;&bull; Example: **DFIS-001**  
   1.3 Use the external ID in the plugin as well to keep documentation consistent (since there is currently some disorganization).

2. **Provide a Short Title for the Implemented Verification**  
   2.1 This short title should also be used as a key in the localization bundle alongside the external ID.

3. **Provide a Description of the Inspection**

4. **Provide Information About Severity**

5. **Explain in Detail Why It Is a Problem**

6. **Provide Examples of the Problem and a Solution**
