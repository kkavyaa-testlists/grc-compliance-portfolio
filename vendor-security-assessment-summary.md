# Third-Party Vendor Security Assessment Summary (Sample)

- **Vendor Name:** CloudPulse Analytics (Sample Reporting SaaS)
- **Requesting Team:** Operations & Reporting
- **Data Scope:** Internal operational metrics and non-sensitive identifiers (no payment card data or SSNs)
- **Prepared By:** Kavya Koneru (Portfolio Sample)
- **Overall Rating:** Conditional Approval (Medium Risk)

## 1. Purpose
Evaluate whether the proposed reporting tool meets baseline security, access, and data-protection expectations before onboarding.

## 2. Assessment Highlights
- **Independent Assurance:** Vendor provides a recent SOC 2 Type II report covering security and availability controls.
- **Encryption:** Data is protected in transit and at rest using standard encryption.
- **Access & Authentication:** Role-based access is supported, though single sign-on (SSO) is only available on a higher plan tier.
- **Data Retention:** Standard contract terms retain logs after termination longer than desired.

## 3. Conditions Before Approval
1. **Enforce SSO:** Confirm the selected subscription tier includes SSO and centralized user deprovisioning.
2. **Clarify Data Deletion:** Confirm data removal/deletion timelines in writing prior to signing the agreement.

## 4. Recommendation
**Approve conditionally** once SSO availability and data-deletion terms are confirmed, with an annual review thereafter.
