# Home

In this wiki, you will find documentation for every implemented verification.

## How to Describe Rules

1. **Assign an external ID to each rule**  
   1.1. The ID should start with a supported prefix and end with “IS” (Infrastructure Security).  
   - **Dockerfile** → **DFIS**  
   - **docker-compose** → **DCIS**  
   1.2. Include the order number in the XXX format, for example: **DFIS-001**.  
   1.3. Use the external ID in the plugin as well, ensuring better documentation (currently, it is disorganized).

2. **Provide a short title for each implemented verification**  
   2.1. This short title should be used as a key in the localization bundle along with the external ID.

3. **Provide a description of the inspection**

4. **Provide information about the severity**

5. **Provide a detailed explanation of why it is a problem**

6. **Provide examples of the problem and a solution**

Prefer next guideline: 
- https://plugins.jetbrains.com/docs/intellij/inspections.html
- https://plugins.jetbrains.com/docs/intellij/writing-short.html
