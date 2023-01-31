# Building Examples with CACAO

## 1.	Clearing all the data

In order to delete all the current data, execute the following command line using the ‘System operations’ feature. WARNING: **DO NOT DO IT IN PRODUCTION, BECAUSE IT WILL DELETE ALL THE EXISTING DATA OF THE ENTIRE SYSTEM!!!**

`delete -a`

## 2.	Creating ‘standard’ domain tables and templates

In order to get started with ‘standard’ domain tables and document templates, execute the following command line using the ‘System operations’ feature. This will create a couple of domain tables and also a couple of document templates useful for receiving accounting data.

`samples -t`

## 3.	Creating ‘random’ accounting data

You may use the following command lines for creating random data that affords to existent document templates. Each command line requires a ‘seed’ (some arbitrary ‘text’ that will start the process of random number generation), a ‘name’ of an existing document template, and the quantity of documents to generate.
You should enter each command individually. Just type in (or copy/past) one, press the RUN button, and then repeat this for all the other commands.
If you do this like illustrated here, you will end up creating 200 documents, where 100 refers to the year 2020 and 100 refers to the year 2021. For each year you will be creating documents for 5 different ‘templates’ (20 for each one).

`samples --docs "Chart Of Accounts" --limit_docs 20 --seed "TEST" --year 2020 -bg`

`samples --docs "Journal" --limit_docs 20 --seed "TEST" --year 2020 -bg`

`samples --docs "Opening Balance" --limit_docs 20 --seed "TEST" --year 2020 -bg`

`samples --docs "Income Statement" --limit_docs 20 --seed "TEST" --year 2020 -bg`

`samples --docs "Shareholding" --limit_docs 20 --seed "TEST" --year 2020 -bg`

`samples --docs "Chart Of Accounts" --limit_docs 20 --seed "TEST" --year 2021 -bg`

`samples --docs "Journal" --limit_docs 20 --seed "TEST" --year 2021 -bg`

`samples --docs "Opening Balance" --limit_docs 20 --seed "TEST" --year 2021 -bg`

`samples --docs "Income Statement" --limit_docs 20 --seed "TEST" --year 2021 -bg`

`samples --docs "Shareholding" --limit_docs 20 --seed "TEST" --year 2021 -bg`

## 4.	Wait for the processing

Each of the previous command lines triggers a background process for creating all the data, and it appears to finish very quickly. Actually the full validation and transformation process takes longer (perhaps some minutes). 

You should check and refresh periodically the ‘All Uploads’ screen, until it shows everything with ‘Processed’ status.

## 5.	Vertical and Horizontal Analysis

If you have created random data following the previous steps, you may use the following criteria to see some results:

`Taxpayer:`  93336749516782948372: Jeffrey Alston

`Analysis Type:` Both

`Base period:` December 2021

`Periodicity:` previous three months

`Show Level:` Level 3

## 6.	General Analysis

If you have created random data following the previous steps, you may use the following criteria to see some results:

`Qualifiers:` Legal Entity

`Qualifier Values:` Corporation, or Limited Liability Company, or S Corporation

`Source Data:` Journal

`Base Period:` 2021

## 7.	Income Statement Analysis

If you have created random data following the previous steps, you may use the following criteria to see some results:

`Taxpayer:` 93336749516782948372: Jeffrey Alston

`Base Period:` 2020

## 8.	Taxpayer View

If you have created random data following the previous steps, you may use the following criteria to see some results:

`Taxpayer:` 93336749516782948372: Jeffrey Alston

`Base Period:` 2020

## 9.	Customers vs Suppliers Reconcitiation

If you have created random data following the previous steps, you may use the following criteria to see some results:

`Taxpayer:` 17482778927271246550: Kevin Ansley

`Base Period:` 2021

Note that this taxpayer has declared ‘Robert Lamb’ as a customer, and this in turn has declared ‘Kevin Ansley’ as supplier, so there are values filled in both columns (declared value and calculad value), where the first is the value coming from Kevin Ansley accounting and the second is information coming from Robert Lamb.

## 10.	Accounting Flows

If you have created random data following the previous steps, you may use the following criteria to see some results:

`Taxpayer:` 93336749516782948372: Jeffrey Alston

`Period:` 2021-01-01   to  2021-12-31

`Suspicious flow:` 	Accounts Payable  to/from  Accounts Receivable
