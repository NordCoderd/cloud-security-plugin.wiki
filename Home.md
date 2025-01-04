Welcome to the infrastructure-security wiki!

There will be documentation for every implemented verification.

How rules should be described:
1. Give external ID to the rule.
1.1 ID should starts from the supported prefix, is at the end means Infrastructure Security.
- Dockerfile - DFIS
- docker-compose files - DCIS
1.2 Next there should be order number like DFIS-001 in XXX format.
1.3 All the external id should be used in the plugin too for better documentation, currently there is a chaos.
2. Provide short title for the implemented verification.
2.1 Short title should be used as a key in the localization bundle with external id.
3. Provide description of the inspection.
4. Provide information about severity.
5. Provide detailed explanation why it is problem.
6. Provide examples of the problem and solution.