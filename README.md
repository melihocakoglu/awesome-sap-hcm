# Awesome SAP HCM [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Documentation, examples and tools for ABAP development in SAP HCM and SAP HCM for SAP S/4HANA (H4S4).

SAP HR code has its own rules: infotypes with validity periods, payroll clusters, structural authorizations, retroactive accounting. This list collects public material that helps with them. Most SAP Help links point to the SAP S/4HANA documentation; the same pages exist for SAP ERP HCM. The maintainer of this list also builds hcmguard and writes melihocakoglu.com.tr; entries from those sites say so in their description.

## Contents

- [Reading master data](#reading-master-data)
- [Changing master data](#changing-master-data)
- [Custom infotypes and enhancements](#custom-infotypes-and-enhancements)
- [Organizational Management](#organizational-management)
- [Payroll](#payroll)
- [Time Management](#time-management)
- [Authorizations](#authorizations)
- [Forms](#forms)
- [SAP HCM for SAP S/4HANA](#sap-hcm-for-sap-s4hana)
- [Employee Central integration](#employee-central-integration)
- [Country versions](#country-versions)
- [Code quality](#code-quality)
- [Tools](#tools)
- [Community](#community)

## Reading master data

- [Reporting for Concurrent Employment](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/c6c3ffd90792427a9fee1a19df5b0925/bc2ee153038a424de10000000a174cb4.html) - When to use the logical database PNPCE instead of PNP, and how to write reports with it.
- [HR Logical Databases](https://help.sap.com/saphelp_470/helpdata/en/c6/8a15381b80436ce10000009b38f8cf/content.htm) - Overview of PNP, PAP and PCH (older release, still accurate).
- [Processing a Specific Infotype Record](https://help.sap.com/saphelp_46c/helpdata/en/4f/d527e1575e11d189270000e8322f96/content.htm) - `RP_PROVIDE_FROM_LAST` and `RP_PROVIDE_FROM_FRST` with an example (older release).
- [PROVIDE](https://help.sap.com/doc/abapdocu_latest_index_htm/latest/en-US/ABAPPROVIDE.html) - ABAP keyword documentation for processing several infotype tables over the same periods.
- [Reading Infotypes](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/c6c3ffd90792427a9fee1a19df5b0925/c29ee2539c70424de10000000a174cb4.html) - How `IF_HRPA_READ_INFOTYPE` returns infotype records in the decoupled framework.
- [Infotype validity dates](https://hcmguard.com/en/guides/infotype-validity-dates) - Key date and period conditions, time constraints, subtypes and locked records, from the hcmguard guides.

## Changing master data

- [Decoupling Infotypes](https://help.sap.com/doc/dba7e2539c70424de10000000a174cb4/3.6/en-US/f037df530404414de10000000a174cb4.html) - How the decoupled infotype framework separates business logic from screens.
- [Programming User Interfaces in the De-Coupled Framework](https://help.sap.com/doc/dba7e2539c70424de10000000a174cb4/3.6/en-US/e29ee2539c70424de10000000a174cb4.html) - The UI layer of the decoupled framework.
- [Migrating an Infotype](https://help.sap.com/doc/dba7e2539c70424de10000000a174cb4/3.6/en-US/299fe2539c70424de10000000a174cb4.html) - Moving a customer infotype to the decoupled framework.
- [Changing BEGDA and ENDDA with the decoupled framework](https://community.sap.com/t5/application-development-and-automation-blog-posts/example-on-how-to-modify-begda-and-or-endda-of-any-pa-infotype-using-the/ba-p/13194852) - Code example with the master data factory and business logic classes.
- [Updating infotypes from a program](https://hcmguard.com/en/guides/updating-infotypes) - Lock, `HR_INFOTYPE_OPERATION`, RETURN handling, test runs and COMMIT, from the hcmguard guides.
- [hcm-time-constraint-utils](https://github.com/ycohen-dev/hcm-time-constraint-utils) - Applies infotype time constraint rules to time-dependent tables, including date splits.
- [ABAP_EMPLOYEE_CREATE](https://github.com/eliramy/ABAP_EMPLOYEE_CREATE) - Creates employees with decoupled infotypes and shows a buffer workaround for `HR_INFOTYPE_OPERATION`.
- [saphcmhire](https://github.com/XW-ABAP/saphcmhire) - Interface pattern for external systems that hire employees and change infotypes in PA.

## Custom infotypes and enhancements

- [Developing an Infotype](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/c6c3ffd90792427a9fee1a19df5b0925/2c9fe2539c70424de10000000a174cb4.html) - Creating customer infotypes in the 9000 range with PM01.
- [What is an infotype and how is it created?](https://melihocakoglu.com.tr/en/abap/hr-abap-bilgi-tipi) - Infotype basics and a custom infotype built step by step with PM01, from the maintainer's blog.
- [Enhancing the Single Screen](https://help.sap.com/doc/dba7e2539c70424de10000000a174cb4/3.6/en-US/9aa1e2539c70424de10000000a174cb4.html) - Adding fields to a standard infotype with the `CI_Pnnnn` include.
- [Infotype Characteristics](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/c6c3ffd90792427a9fee1a19df5b0925/7ca1e2539c70424de10000000a174cb4.html) - Infotype attributes and the tables behind them, such as T588Z dynamic actions and T588M screen control.
- [Dynamic Actions](https://help.sap.com/saphelp_46c/helpdata/en/57/5184ab7b35d111950d0060b03c6b76/content.htm) - What dynamic actions do when an infotype is saved (older release).
- [Framework for Tracking Infotype Changes](https://help.sap.com/docs/SAP_BS_FOUNDATION/89953f8ef437425bb10c4f664fbf4fd0/a07d19513700451daf925a77c68ab4e9.html) - Where the BAdIs `HRPAD00INFTY` and `HRPAD00INFTYDB` fit.
- [BAdI to default values in PA infotypes](https://community.sap.com/t5/enterprise-resource-planning-blog-posts-by-members/badi-to-default-values-in-pa-infotypes/ba-p/13295102) - Step-by-step `HRPAD00INFTY` implementation.
- [ZPDYNMAS](https://github.com/Define2017/ZPDYNMAS) - Report for maintaining dynamic actions (T588Z) with a customizing transport.

## Organizational Management

- [Structural Profiles](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/c6c3ffd90792427a9fee1a19df5b0925/5d03dd5321e8424de10000000a174cb4.html) - Object types, relationships and evaluation paths as used for structural authorizations.
- [Creation of Evaluation Paths and Structural Profiles](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/0e2039e91fb04efea915b996c475e8b8/5a235853e4aaff4fe10000000a44176d.html) - Where evaluation paths are maintained in Customizing.
- [Evaluation path: how to create and use](https://community.sap.com/t5/application-development-and-automation-blog-posts/evaluation-path-how-to-create-and-use/ba-p/13240379) - OOAW, `RH_STRUC_GET` and RHSTRU00 with examples.

## Payroll

- [Transaction Codes for Payroll](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/ff854a903cbf4c10910a5825d787693f/fe4ddd538636424de10000000a174cb4.html) - PE01 schemas, PE02 rules, PE03 features, PE04 functions and operations, PE51 forms.
- [Files PCL1, PCL2, PCL3 and PCL4](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/c6c3ffd90792427a9fee1a19df5b0925/17a2e2539c70424de10000000a174cb4.html) - Which cluster file holds which HR data.
- [Cluster Directory](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/c6c3ffd90792427a9fee1a19df5b0925/47a2e2539c70424de10000000a174cb4.html) - RGDIR and the sequence numbers of payroll results.
- [Function Modules for Selecting Payroll Results](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/c6c3ffd90792427a9fee1a19df5b0925/4aa2e2539c70424de10000000a174cb4.html) - Selecting the right results for a period, including retroactive runs.
- [Import Macros](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/c6c3ffd90792427a9fee1a19df5b0925/5da5e2539c70424de10000000a174cb4.html) - Why payroll clusters are read only with the delivered macros or function modules.
- [Editor for Personnel Calculation Schemas](https://help.sap.com/doc/dba7e2539c70424de10000000a174cb4/3.6/en-US/c4d7e153038a424de10000000a174cb4.html) - Maintaining schemas.
- [Editor for Functions and Operations](https://help.sap.com/doc/dba7e2539c70424de10000000a174cb4/3.6/en-US/67b3e0535e56424de10000000a174cb4.html) - Creating, activating and transporting functions and operations.
- [Step-by-step guide to create a payroll custom function](https://community.sap.com/t5/enterprise-resource-planning-blog-posts-by-members/step-by-step-guide-to-create-payroll-custom-function/ba-p/13256043) - Customer include and PE04, with code.
- [Custom functions and operations in PE04](https://hcmguard.com/en/guides/pe04-functions-and-operations) - When you need one, where the code goes and how to test it, from the hcmguard guides.
- [SAP HCM payroll function: a developer guide](https://melihocakoglu.com.tr/en/abap/hcm-bordro-fonksiyonu-olusturma) - Writing a custom payroll function from scratch with PE04 and PE01, with sample code and pitfalls, from the maintainer's blog.
- [Retrieving the last payroll results](https://community.sap.com/t5/enterprise-resource-planning-blog-posts-by-members/sample-report-program-to-retrieve-last-run-payroll-results-data-from/ba-p/13230508) - Sample report that reads the latest payroll result.
- [Reading payroll results](https://hcmguard.com/en/guides/reading-payroll-results) - The payroll directory, SRTZA, for-period and in-period after retro runs, and RT, CRT and WPBP, from the hcmguard guides.
- [py_demo](https://github.com/bizhuka/py_demo) - Demo report that declusters RT results into an ALV with wage type drill-down.
- [ABAP-Schema-export](https://github.com/Gazzty/ABAP-Schema-export) - Exports a payroll or time schema with all referenced rules and sub-schemas to one text file.

## Time Management

- [Tables in Cluster B2](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/c6c3ffd90792427a9fee1a19df5b0925/e035e153a217424de10000000a174cb4.html) - ZES, SALDO, ZL and the other time evaluation result tables.
- [Cluster Tables for the Time Statement](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/c6c3ffd90792427a9fee1a19df5b0925/803ae153a217424de10000000a174cb4.html) - Which B2 tables the time statement reads, by period.
- [Declustering in Time Evaluation](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/c6c3ffd90792427a9fee1a19df5b0925/5c04f711f10b4255868bba176ca70f80.html) - B2 in PCL2 and its declustered tables.
- [SAP_AZP](https://github.com/DimiDR/SAP_AZP) - Tool to model, check and maintain work schedule rules, with an optional Fiori app.

## Authorizations

- [Authorization check with P_ORGIN, P_ORGXX and P_NNNNN](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/c6c3ffd90792427a9fee1a19df5b0925/5b04dd5321e8424de10000000a174cb4.html) - How the main switches decide which HR authorization objects are checked.
- [Authorization Objects](https://help.sap.com/doc/c704dd5321e8424de10000000a174cb4/3.6/en-US/c903dd5321e8424de10000000a174cb4.html) - P_ORGIN, P_ORGINCON, P_PERNR and the other HR objects.
- [P_ORGINCON](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/c6c3ffd90792427a9fee1a19df5b0925/a803dd5321e8424de10000000a174cb4.html) - Context-dependent structural authorization.
- [HR Authorization: in a nutshell](https://community.sap.com/t5/additional-blog-posts-by-members/hr-authorization-in-a-nutshell/ba-p/12883928) - Overview of general and structural HR authorizations.

## Forms

- [Tools for the Remuneration Statement](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/b1948595760041e6b06418c67b089674/b237dd538636424de10000000a174cb4.html) - HR Form Editor (PE51) compared with HR Forms Workplace (HRFORMS).
- [Creating Forms](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/c6c3ffd90792427a9fee1a19df5b0925/09adde537187424de10000000a174cb4.html) - Building country-specific forms such as the remuneration statement in HR Forms Workplace.

## SAP HCM for SAP S/4HANA

- [SAP Human Capital Management for SAP S/4HANA](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/c6c3ffd90792427a9fee1a19df5b0925/18cbddfa5691416d8f004dc97ac98634.html) - Product overview with the SAP Notes that describe the move from the compatibility pack.
- [HCM Support Package Schedules](https://support.sap.com/en/release-upgrade-maintenance/maintenance-information/schedules-for-maintenance-deliveries/hrsp-s4hcm.html) - Planned HR support packages for SAP S/4HANA.
- [SAP HCM for SAP S/4HANA 2025](https://community.sap.com/t5/human-capital-management-blog-posts-by-sap/sap-hcm-for-sap-s-4hana-2025/ba-p/14181762) - What changed in release 2025.
- [When simplification items change the migration](https://community.sap.com/t5/human-capital-management-blog-posts-by-sap/sap-hcm-for-sap-s-4hana-when-simplification-items-change-the-migration/ba-p/14536174) - How simplification items affect an H4S4 migration.
- [Enhancement packs and compatibility packs](https://community.sap.com/t5/human-capital-management-blog-posts-by-sap/enhancement-packs-compatibility-packs-same-thing/ba-p/13574014) - The difference between the two, explained by SAP.
- [H4S4 vs compatibility packs](https://community.sap.com/t5/enterprise-resource-planning-blog-posts-by-members/h4s4-vs-sap-hcm-compatibility-packs-high-level-overview/ba-p/13530641) - High-level comparison.

## Employee Central integration

- [BAdIs for EC to SAP ERP replication](https://help.sap.com/docs/SAP_SUCCESSFACTORS_EMPLOYEE_CENTRAL_INTEGRATION_TO_SAP_BUSINESS_SUITE/9893854eff274a77b29fc02d3b19b116/8f3d4fe2f9504f3daf357c46d04bbed1.html) - Which BAdIs change replicated employee data, and why not `HRPAD00INFTYDB`.
- [Data Models in Employee Central and SAP ERP HCM](https://help.sap.com/docs/SAP_SUCCESSFACTORS_EMPLOYEE_CENTRAL_INTEGRATION_TO_SAP_BUSINESS_SUITE/9893854eff274a77b29fc02d3b19b116/d0c0cedcbad946af86d190faac719da6.html) - How a person and their employments map to central person and personnel numbers.
- [What's Different in Non-BIB and BIB](https://help.sap.com/docs/SAP_SUCCESSFACTORS_EMPLOYEE_CENTRAL_INTEGRATION_TO_SAP_BUSINESS_SUITE/07f3c9807ae24dfd864a864a4f4764ef/5f0258c6172e4844b03ed8358b7f69a9.html) - Extension options for each integration type.
- [ZSEZ](https://github.com/lucodealethea/ZSEZ) - Infotype data viewer built with AMDP for a SuccessFactors migration.

## Country versions

### Turkey

- [HCM Local Version for Turkey](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/adb8ccdad5eb4d9a96fd4ec2b14d5806/e248924aa2dd4bb4837cce4f208d1695.html) - Personnel Administration and Payroll for Turkey.
- [Payroll Turkey: General Information](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/adb8ccdad5eb4d9a96fd4ec2b14d5806/40830f5452e7024be10000000a44176d.html) - How Turkish payroll is built on the Localization Development Kit.
- [Employment certificate in SAP HR](https://melihocakoglu.com.tr/en/abap/sap-hr-calisma-belgesi) - The Turkish employment certificate as a PNP report: T7TRG01, Turkish characters, date arithmetic, the /102 tax base and SmartForm output, from the maintainer's blog.

### Spain

- [ZRPCLSTXE](https://github.com/jjtorres8/ZRPCLSTXE) - Reads the Spanish extra pay cluster (XE) in the style of PC_PAYRESULT.

## Code quality

- [hcmguard](https://hcmguard.com) - Free checks for HR ABAP mistakes such as PA writes without a lock and infotype reads without authorization, as CLI, editor plugins, GitHub Action and ATC check, by the maintainer of this list.
- [Code Inspector](https://help.sap.com/docs/ABAP_PLATFORM_NEW/ba879a6e2ea04d9bb94c7ccd7cdac446/49205531d0fc14cfe10000000a42189b.html) - SAP's framework for static checks, which ATC runs.
- [abapOpenChecks](https://github.com/larshp/abapOpenChecks) - Open-source Code Inspector and ATC checks, useful as examples for writing your own.
- [abaplint](https://abaplint.org/) - Static analysis for ABAP outside the SAP system, with a [rule catalog](https://rules.abaplint.org/).

## Tools

- [HR_DME](https://github.com/ysichov/HR_DME) - One report that shows the infotypes, payroll clusters and quotas of a person or organizational object as a tree.
- [abapGit](https://docs.abapgit.org/) - Git client for ABAP; most repositories in this list install with it.
- [zconcurrency_api](https://github.com/victorizbitskiy/zconcurrency_api) - Parallel processing API for ABAP, with a section on use in HCM.
- [abap-reference](https://github.com/kkayacan/abap-reference) - Templates and snippets, including HR ones such as infotype screen defaults and subtype value helps.
- [SAP employee photo with ArchiveLink](https://melihocakoglu.com.tr/en/abap/personel-fotografi-archivelink) - Where employee photos are stored, the CMS002 error and moving to a new content server, from the maintainer's blog.

## Community

- [Human Capital Management community](https://community.sap.com/t5/human-capital-management/ct-p/hcm) - SAP Community area for HCM questions and blog posts.
- [HCM tag](https://community.sap.com/t5/c-khhcw49343/HCM%2520%28Human%2520Capital%2520Management%29/pd-p/26220882342286075781792349618930) - All posts tagged with SAP HCM.

## Contributing

Contributions are welcome. Read the [contribution guidelines](CONTRIBUTING.md) first.
