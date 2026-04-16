# Odoo 19 Algerian Localization & Customization Guide

This document provides an overview of the Algerian localization in Odoo 19 and instructions on how to customize it to meet specific Algerian legal and accounting requirements.

## 1. Source Code Structure (`addons/l10n_dz`)

The core of the Algerian localization is located in the `addons/l10n_dz` directory. Here is a breakdown of its structure:

*   **`__manifest__.py`**: The module's manifest file. It defines dependencies (like `account` and `base_vat`), the module's name, version, and the data files that should be loaded.
*   **`data/`**: Contains XML data files for the module.
    *   `tax_report.xml`: Defines the Algerian Tax Report structure (G.50 related sections).
    *   **`template/`**: This subdirectory contains CSV files used to generate the Chart of Accounts and Taxes for a new company.
        *   `account.account-dz.csv`: The Algerian Chart of Accounts (COA) according to the SCF (Système Comptable Financier).
        *   `account.tax-dz.csv`: Definition of Algerian taxes (VAT 9%, 19%, etc.).
        *   `account.tax.group-dz.csv`: Groups for taxes.
        *   `account.fiscal.position-dz.csv`: Fiscal positions (e.g., National, Export, Exempt).
        *   `account.group-dz.csv`: Account groups for better organization.
*   **`models/`**: Contains Python models that extend Odoo's core functionality.
    *   `template_dz.py`: Logic for loading the Algerian templates when a company is configured.
*   **`i18n/`**: Translation files (French and Arabic).

## 2. Customizing Accounting

### Adding or Modifying Accounts
To add new accounts to the standard Algerian COA:
1.  Navigate to `addons/l10n_dz/data/template/account.account-dz.csv`.
2.  Add a new row following the existing format: `id, name, code, account_type, tag_ids, reconcile, name@fr`.

### Modifying Taxes
To update VAT rates or add new taxes (like the TAP - Taxe sur l'Activité Professionnelle):
1.  Edit `addons/l10n_dz/data/template/account.tax-dz.csv`.
2.  For TAP, you might need to create a new tax with a rate of 1.5% or 2% (depending on the specific activity and law).

### Updating Tax Reports (G.50)
The Tax Report (G.50) is defined in `addons/l10n_dz/data/tax_report.xml`. You can:
*   Add new lines to the report using `<record id="..." model="account.report.line">`.
*   Update formulas to include new tax tags.

## 3. Customizing for Other Algerian Laws

### Payroll (CNAS, IRG)
Algerian Payroll is usually handled in a separate module (often named `l10n_dz_hr_payroll`). It requires:
*   **Salary Rules**: Formulas for calculating IRG (Impôt sur le Revenu Global) based on the legal scale.
*   **Social Security**: Calculation of CNAS (9% employee share, 26% employer share).
*   **Legal Reports**: Generation of ATS (Attestation de Travail et de Salaire) and DAC (Déclaration d'Assiette de Cotisation).

### Legal Declarations
For specific legal declarations like the DAS (Déclaration Annuelle des Salaires), you would typically create a new report in a custom module that pulls data from the HR and Accounting modules.

## 4. How to Apply Your Changes

1.  **Modify the files** in the `l10n_dz` directory as described above.
2.  **Restart the Odoo server**.
3.  **Upgrade the module**: Go to the Apps menu in Odoo, search for "Algeria - Accounting", and click "Upgrade".
4.  **Reload the Template**: If you changed the COA or Taxes for a company that is already set up, you may need to use the "Update Chart of Accounts" feature in the Accounting settings to apply template changes to the active company.

---
*Note: Ensure you comply with the latest Algerian Finance Acts, as tax rates and regulations can change annually.*
