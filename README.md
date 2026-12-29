# CIUScope

Local-first XRechnung regression workbench for developers, QA teams and accountants debugging e-invoices.

[Open CIUScope](https://ciuscope.onrender.com/) · [XRechnung and KoSIT troubleshooting guide](https://ciuscope.onrender.com/guides/xrechnung-validation) · [Regression checklist](https://gist.github.com/jjurcys/c0c0fc3fcd32d662a62b06ac23b23495)

## What it does

- Inspect and compare invoice XML in the browser.
- Run batch validation locally using your own KoSIT validator and XRechnung configuration.
- Compare validation reports, record configuration fingerprints and export JSON or HTML.
- Extract recognized invoice XML attachments from PDFs in local mode.

The browser preview handles XML inspection and comparison. Local validation requires the separately obtained CIUScope application, Node.js, Java, and a KoSIT validator and rules configuration. KoSIT and its rules are not bundled. PDF/A conformance and every ZUGFeRD profile are not covered. CIUScope is not an official certification tool.

## Pricing

The website lists one-time Personal, Company and CI options and Stripe checkout. All tiers currently receive the same application; licence terms have not yet been published. Review the current price and payment details before purchasing.

## Feedback

Use the [issue tracker](https://github.com/jjurcys/ciuscope-workbench/issues) for product feedback or reproducible issues. **Do not post real invoices, customer data, payment information or checkout references.** For a purchase issue, use the seller support details on your Stripe receipt.

This repository contains public product information and an issue tracker, not the application source code.
