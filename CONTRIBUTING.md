# Contributing

This repository contains a collection of Magento sample modules, including payment gateway, shipping, service-contract, UI component, and other integration examples.

Keep changes scoped to the relevant sample module and preserve its independent composer metadata and license notices. Check Magento/PHP compatibility before changing code. Where available, run PHP syntax checks, static analysis, and the module's unit tests. For payment examples, validate authorization, capture, void, callback validation, and order status handling with mocks or provider sandbox credentials only. Never test using live payment details.

Do not commit credentials, production configuration, customer data, or generated artifacts. Update the relevant module documentation and submit pull requests with concise summaries and test notes. Report vulnerabilities privately according to SECURITY.md.
