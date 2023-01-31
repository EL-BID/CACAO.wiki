# Creating new document templates

## Scenario 1

**File format:** Consider this scenario:

![image](https://user-images.githubusercontent.com/73801588/215880389-c3321d67-6a32-440b-af0c-47a4cb95ce9b.png)

- Excel file format (XLSX) containing 'general ledger' entries.
- Multiple spreadsheets: one for each account.
- Each spreadsheet containing:
  - Header and footers notes (e.g.: date/time of the report, page number, etc.)
  - Titles and subtitles for the columns.
  - General ledger entries (dates, amounts, descriptions).
  - Summarization (sub-totals).
- The account code and the account name provided are texts inside a cell, like this one:

GL Account Number: 40000-10-00-000 Oil Sales Intl-E&P-G&A-G&A

**Work** : let's try to do all of these:

- import all this data into CACAO as customized structure
- build reports for retrieving imported data as dashboards

### Step 1 - Create Document Template

CACAO has two abstract concepts regarding documents: TEMPLATES and INPUTS. The 'TEMPLATE' is some sort of 'table' that we want to keep stored in CACAO for performing all the data analysis, reports, and dashboards. For holding accounting information, we may define different templates, one for each data structure, like these: Chart of Accounts, Opening Balances, Journal, General Ledger, Statement of Incomes, etc. We define one or more INPUT's for any particular TEMPLATE in order to tell the system how the incoming data should be processed. Each TEMPLATE should have at least one INPUT, but it's possible to define multiple INPUT's for the same TEMPLATE if we want to give alternative options for feeding information into the same data structure. For example, we may find it necessary to feed information coming from different taxpayers given in different file formats, such as PDF, XLSX and DOCX.

CACAO already has a set of built-in document templates, but in this case, we are going to explore the flexibility of configuring new customized templates. We will create something that resembles the 'General Ledger' structure for this case.

Click the ' **Document Templates**' from the menu options. You may also find this option at the home screen with the following icon:

![image](https://user-images.githubusercontent.com/73801588/215880472-6cc3f227-4c2a-4b8a-b8cd-e96b3caf6890.png)

Click the ' **Manage Templates**' button.

![image](https://user-images.githubusercontent.com/73801588/215880491-f429b636-ed2b-4650-b0ba-6dd2d5b617ed.png)

CACAO may speed up the template creation if you want to begin with something that resembles one of the built-in structures (also known as 'archetypes'). But in this case, we are going to start from scratch. Choose the option ' **Empty Document Template**'.

![image](https://user-images.githubusercontent.com/73801588/215880514-15c0b8b7-aee2-44b2-831a-de4294ad3e9f.png)

At the 'New Document Template', you must provide name, version, and 'fields'. These are the 'template definitions'.

**Document name:** If this is your first time creating a template and if you want to create something just for yourself, without worrying about some other user interfering with your work, you may choose for 'template name' your own name, followed by something specific to this case (e.g. "\<your name\> General Ledger"). For example, Gustavo would create a template called 'Gustavo General Ledger'.

**Version:** For 'version', you may start with something like '1.0'. If you were creating a structure evolution over an existing one, without removing the previous layout, you would probably choose another version number (e.g. '1.1', '2.0' and so on).

**Active:** You should remember to click on 'ACTIVE' toggle button to make it available for use once it's complete. Usually, in a real case scenario, you would only 'activate' a template after you have completed all the steps regarding fields and inputs configurations. But, in this case, we may start ahead with an 'active' template (which means that other users – in particular, all declarants – may start uploading files according to this definition).

**Periodicity** : This is where you inform to CACAO if there is some periodicity for receiving files. In this case you may keep 'Undefined' periodicity since we don't care about periodicity in this scenario.

**Group** : This is where you inform a name to group up other related templates together. Since this is a one-of-a-kind template, you may fill in whatever you want – like your own name. Just remember: if you wanted to define a set of related templates, you would write in the same 'group' name for all of them.

**Required** : This field is only useful if you have more than one template grouped together (i.e.: with the same 'group' name). A 'required' template is one that must be present to proceed parsing other templates of the same group. This is what happens with the 'built-in' accounting templates: you must have at least three files from three different templates to process all of them (the 'Chart of Accounts', the 'Opening Balance' and the 'Journal'). So, for these specific 'built-in' templates you would indicate they are 'required'. Since we are creating something new, independent from any other templates, you may keep this option 'off' (i.e. ours is NOT required).

This is what it would look like (remember to put in your own name for Document Name).

![image](https://user-images.githubusercontent.com/73801588/215880568-60112a3e-91b2-4e37-a57d-b724e45783d0.png)

At the bottom of the screen, you will create the 'template fields'. This is the final structure your data will have once it has passed through all data processing phases (i.e. validation, extract, transform and load). For each field you need to press the 'New Template Field' button and fill in the field specification.

![image](https://user-images.githubusercontent.com/73801588/215880596-fc8fa515-2c52-43f8-832d-513e78492fca.png)

![image](https://user-images.githubusercontent.com/73801588/215880629-99eef91c-53f8-4408-8583-ac51f778b6a9.png))

For this template, you will need to create all these fields with these configurations:

| **Field Name** | **Field Type** | **Mapping** | **Required** | **Personal Data** | **File Uniqueness** |
| --- | --- | --- | --- | --- | --- |
| TaxPayerId | Character | Taxpayer ID | YES | YES | YES |
| AccountName | Character | - | NO | NO | NO |
| AccountCode | Character | - | NO | NO | NO |
| PostDate | Date | - | NO | NO | NO |
| BatchDate | Date | - | YES | NO | NO |
| PostingJournal | Character | - | NO | NO | NO |
| BeginningNumber | Character | - | NO | NO | NO |
| Currency | Character | - | NO | NO | NO |
| Balance | Decimal | - | NO | NO | NO |
| Debit | Decimal | - | NO | NO | NO |
| Credit | Decimal | - | NO | NO | NO |
| BalanceUSD | Decimal | - | YES | NO | NO |

The ' **field name**' must not correspond to the file contents. You are free to choose something meaningful for the purpose of data analysis. You should think about all the other files that you would eventually like to store in this same table, possibly coming from other taxpayers or other periods. You should try to keep it simple and not to include something very specific to a particular taxpayer or a particular file.

The ' **field type**' should match what is expected for each field. There are only a few options to select from. For example, fields containing dates should indicate 'Date' for the 'Field Type'. This is relevant for the purpose of 'data validation'. CACAO will try to validate the data according to their field types. It's very flexible though. Different formats are allowed for each of them.

The ' **field mapping**' is only necessary for that information that are treated in special ways by CACAO. In this case we only have one field with a specific mapping (the 'taxpayer ID'). For all the other fields you may keep 'no mapping', which means they will be treated as 'generic data types'.

The ' **required**' flag is used for declaring some field as mandatory. If some field is configured as 'required', the file contents are considered if they provide some valid data for those fields. All the other fields are considered 'optional', in which case they may be absent. For this example, we are defining three fields as 'required', so that all the remaining lines of the incoming file that don't fit to their specification will be discarded.

The ' **personal data**' flag is used only for documentation purposes, to easily identify among all the collected data which ones should be considered as 'personal data' (things like names, identification numbers, addresses, etc.).

The ' **file uniqueness**' flag is used for determining which field (or a combination of multiple fields) should be used as 'uniqueness criteria'. If eventually another uploaded file matches the same criteria, the contents from the previous one will be automatically deleted from the database. In this case we are considering the 'taxpayer id' as the 'uniqueness criteria', which means that any other file we upload regarding the same taxpayer will fully replace the previous one. This may not be the case for other materials. For example, if you want to hold different data for the same taxpayer regarding different years, you should point out an additional field (maybe one called 'year') as also being a 'file uniqueness' criteria (both the 'taxpayer id' AND the 'year'). Please note that any additional criteria must somehow be informed in each incoming file.

Once you have provided all the information regarding a template, click the 'Save' button to store these definitions in CACAO.

We are almost done. We just did the first part (we defined the 'structure' o four data). Now we need to specify 'how' this data is going to be fetched from incoming files. This is what we will see in the next chapter.

### Step 2 – Define an Input and Field Mappings

In the previous step we defined the 'template', which accounts for the final structure of our data. In this step we need to inform to CACAO the means for retrieving this information out of the incoming files. This is what we call 'Document Input'. For each template you may inform multiple alternative ways (multiple document inputs). But in this example we are only going to inform one Document Input: one related to the Excel file that we just described at the beginning.

First, select the template we just created at the previous step, and then click over the 'Document Inputs' just like shown in the following image:

![image](https://user-images.githubusercontent.com/73801588/215880752-becf6e29-a8ab-4ef2-a688-0ee3c28c7e62.png)

Click the ' **New Document Input**' button and choose the ' **Excel**' option.

![image](https://user-images.githubusercontent.com/73801588/215880790-3ba4d0cc-0873-4414-bf9a-39525f426885.png)

The next screen shows all the pre-defined template fields (the fields we defined in the previous step). In this screen you will configure one of the different possible ways of gathering each of these fields. Please note that you later define a new template field, you will have to also define here how the new information will be retrieved.

![image](https://user-images.githubusercontent.com/73801588/215880823-74776183-efb1-4b78-9266-f335fc7a07e5.png)

The choices you may have to configure depend on the file format you chose as 'input'. In this case we are configuring an Excel file format as input, so we have several choices regarding Excel concepts (e.g.: sheets, rows, columns and cells). If we were configuring a different file format (e.g., some 'TEXT/CSV' file or some 'XML' file), the options would be different.

There are several options to configure because CACAO is very flexible. But you don't have to provide all of them. You should focus on only those criteria that match your needs.

Each field may come from different parts of the file. Therefore, you provide independent configurations for each one.

Since there are so many options, it may be hard to properly configure it for the first time. This is a way to reason about all the possible choices:

- Is the information gathered from the original filename or is it informed inside the file contents? If it's coming from the filename, you should only inform for the field the 'Filename expression' criteria and ignore all the other criteria. In general, it will be gathered from the file contents. But if you want, you may indicate that some information must be provided as the filename itself – in this case, someone uploading files should pay attention to the names of the files they are uploading.

- Is the information gathered from one particular sheet? If there is only one sheet of interest for a particular field, you should provide either the sheet name (as 'Sheet Expression' criteria) or the 0-based sheet position in the file (as 'Sheet Index' criteria). If the information may come from any sheet, you should keep both sheet-related criteria empty.

- Is the information gathered from one particular column? If there is only one column of interest for a particular field, you may inform this in different ways:

- If the column position is fixed and if it's known beforehand, you may either inform the 0-based column position as the 'Column Index' criteria (e.g: '0' for the first column), or the 'Excel-like column range expression' as the 'Cell Name/Expression' criteria (e.g.: 'A:A' for the first column). The option ('Column Index') expects that one line of the table contains 'column titles', so the first row of the table will be ignored. The option ('Cell Name/Expression') doesn't make this assumption, so all rows will be treated as data. Please note that if the incoming file does not match exactly the same expected column order (e.g. if it eventually included or suppressed other columns, shifting the desired column to the right or to the left), this will ruin the column ordering, thus preventing this file from being successfully validated.

- If the information comes from a particular column, but you want to give some flexibility to the column position (maybe the column position may vary from file to file), you may provide in the 'Column Expression' criteria some text that should match the 'column title' of interest. In this case it's expected that one line of the table contains 'column titles'. These are the texts that will be matched with the provided expression. For example, if the data contains 3 columns and if the first line contains the cells 'Date', 'Taxpayer' and 'Amount', and if the provided 'Column Expression' is 'Amount', only the third column will be considered for the field. If eventually another file changes the column order (let's say the second file informs the 'Amount' as the first column) it will be properly parsed by CACAO, since it's looking for the column whose title matches the provided text expression.

- Is the information gathered from one particular row? If there is only one row of interest for a particular field, you may inform this as the 0-based 'Row Index' criteria. The first cell of the row will be discarded (it will be treated as some sort of data 'label'). All the remaining cells of the provided row will be considered as data for that field.

- If none of the above criteria match your needs, you may use the 'Cell Name/Expression' for your criteria in one of the different ways:

- The 'Cell Name/Expression' may refer to some 'name' you provided in Excel file. Please note that ' **named cell**' is a feature specific to Excel. You may give 'names' to any particular cell or to any range of multiple cells – and this is performed in Excel file itself. For example, you could indicate in Excel file that one particular column corresponds to the name 'Amount'. If this is the case, you may inform the same name (in this case, the name 'Amount') as the 'Cell Name/Expression' criteria. Doing this way, CACAO will locate in Excel for all cells whose names are declared as provided.

- The 'Cell Name/Expression' may refer to some 'cell address'. For example, 'A1' is a valid cell address that corresponds to the first column and the first row. You could also provide something like 'A1:C3' to refer to multiple cells (in this case, to all the cells spanning over the first 3 columns and 3 rows). You could also write an expression like 'A:A' to refer to an entire column (in this case, the first column). There are many other possibilities regarding 'cell range expressions'.

- The 'Cell Name/Expression' may also refer to some kind of 'regular expression' including a 'group capture' syntax to extract specific information from cell contents, wherever they occur. This is a very advanced topic and may be useful for those situations where the contents must be extracted from inside individual cells spread over the workbook sheets.

As you can see, there are many different options of file layouts that can be mapped into CACAO. Some of them are very simple to represent (like those ones that have some sort of 'static table structure') and some may require the use of some advanced techniques like 'regular expressions'.

For this case, we will be using all these criteria:

| **Name** | **Filename Expression** | **Cell Name/Expression** |
| --- | --- | --- |
| TaxPayerId | \d+ |
 |
| AccountName |
 | GL Account Number:\s\*\S+\s+(.\*) |
| AccountCode |
 | GL Account Number:\s\*(\S+) |
| PostDate |
 | B:B |
| BatchDate |
 | C:C |
| PostingJournal |
 | D:D |
| BeginningNumber |
 | E:E |
| Currency |
 | H:H |
| Balance |
 | L:L |
| Debit |
 | J:J |
| Credit |
 | K:K |
| BalanceUSD |
 | M:M |

As you can see, we provided different strategies for retrieving different fields:

- One of the fields (the 'TaxPayerId') will be collected from the filename itself. In this case we provided a 'regular expression' that is interpreted as 'collect any sequence of numbers'). Anything else that is not a number will be discarded from the filename for the purpose of collecting the 'taxpayer ID'.
- Two fields (the 'AccountName' and the 'AccountCode') are given as 'regular expressions'. In this case, the system will scan the entire file for all cells that match the provided expression. In this case it expects to find some cell containing the text 'GL Account Number:' followed by any number of spaces (this is what '\s\*' means), followed by some expression containing numbers, letters or any other symbol that is not a space (this is what '\S+' means), followed by one or more spaces (this is what '\s+' means), followed by anything else up to the end of the cell (this is what '.\*' means). The parenthesis are placed over the parts of interest. In this case we are assigning different parts of the same expression to different fields (one will hold the 'account number' and the other will hold the 'account name', even though both information may be gathered from the same cell).
- All the other fields are given as 'column range expressions', which means they are expected from these particular columns – they should match the same order of the columns in the file.

For this example, please also turn on the option 'ACCEPT PARTIALLY INVALID FILES'.

![image](https://user-images.githubusercontent.com/73801588/215880892-901f403b-dc33-4647-b6e1-2bfcaa8c6216.png)

This option makes it possible to accept incoming files whose contents may not satisfy all the criteria (the ones related to 'required' fields). In our example it is expected to find a 'date' at column 'C', and this field was marked as 'required' at document template. If the file contains any other kind of information at this column that is not a valid date, the whole file would be considered 'invalid' and would be 'rejected'. In fact, it is the case – the 'footer' information below each table of data has arbitrary information, which in turn would make the file invalid. If we indicate the 'ACCEPT PARTIALLY INVALID FILES' option, these 'invalid lines' will be simply ignored from the outcome – but we will still be able to know about their existence if we check the situation of importing such file.

After all these configurations, press the ' **Save**' button for saving these definitions.

It may seem to be a lot of effort for importing one file. In fact, it's expected to be used for multiple files, including one or more taxpayers and one or more periods. Once you do this work for one file, you will ' **reuse**' it as many times you want, if the other files follows the same 'structure' you provided.

### Step 3 – Import the File

Since we already have one template configured with the input format that matches our needs, let's just go for the step needed for 'importing' the file.

IMPORTANT: in the previous step we defined that the 'taxpayer id' will be informed at the 'filename'. So, before proceeding, please make sure your local file indeed informs some 'taxpayer ID' as 'filename'. You should rename it if necessary. Just type in any sequence of numbers and make sure there is a taxpayer with this same name already registered in CACAO database (we did not mention this in this tutorial, but it's possible to list/create/edit/delete taxpayers – their names and their id's – at CACAO's taxpayers registry).

This is all it's necessary to do in the case we are 'reusing' the same template we already have defined in our system.

Access the 'Upload Documents' menu item to get started. Alternatively, choose the 'All Uploads' icon from the home screen and then press the 'Upload Documents' button.

![image](https://user-images.githubusercontent.com/73801588/215880942-a5749161-d755-43f9-9d32-6d152cfbbaf9.png)![image](https://user-images.githubusercontent.com/73801588/215880965-e68e52af-c3c0-40b6-8477-e55b5edf47f9.png)

At the 'Upload Documents' screen, choose at the 'Document Template' field the template name and version you just created at the previous steps.

![image](https://user-images.githubusercontent.com/73801588/215881000-29116516-dc5e-40f4-98e0-ba451118a057.png)

After selecting the template, press the 'Upload file' button and locate the file

![image](https://user-images.githubusercontent.com/73801588/215881022-60b18298-d3cc-4fc1-a0e5-e866751ff956.png)

Once you have selected the file, click 'Open' and wait until the file has been submitted to the CACAO server.

This operation may take a while. Once the file gets transferred to the CACAO server, it follows several automatic steps:

- The file gets stored and its hashcode is calculated to allow integrity check.
- All the provided field mappings (as we did in the previous steps regarding TEMPLATE and INPUT) are used to retrieve the information we want. In this case, it will fetch the 'general ledger' fields from the file contents and will fetch the 'taxpayer ID' from the filename.
- Performs fields contents validations (e.g.: check if dates are actual dates, numbers are actual numbers, etc.).
- Projects the data of interest into the programmed template structure (i.e. the 'template fields).
- Stores the parsed data and includes additional information gathered from other parts of the system (e.g.: the taxpayer name related to the taxpayer ID).
- Make this data available for use at reports and dashboards.

You may check the progress of the entire operation by refreshing the 'All Uploads' screen from time to time. This is how it goes:

- RECEIVED – This is the first file status and it just tells us that the file was fully transferred to the CACAO server but it did not start to verify its contents.
- ACCEPTED – The validation phase has just begun.
- INVALID – The validation phase has finished and unfortunately the file did not pass the validation criteria. This means that this file's contents cannot be used by any means (you can at least 'download' it if you want).
- VALID – The validation phase has finished, and the file was considered 'valid' (or at least 'partially valid' if you did turn on this option at template configuration). But the operation did not finish yet. It's still performing other important steps.
- PROCESSED – All the procedures have been completed and the data is available for reports and dashboards at CACAO.

### Step 4 – Create a simple Dashboard

CACAO has many built-in features related to 'accounting'. But you are free to create your own 'reports' and 'dashboards', including different types of charts, over any combination of data fields and matching criteria.

In this tutorial we will build a simple 'view' considering all the data we may be importing related to the 'General Ledger' template we've created at previous steps.

First you need to access the 'Dashboards area' at CACAO using the 'Dashboards Administration' menu item.

![image](https://user-images.githubusercontent.com/73801588/215881093-48589a8a-e31a-460c-b5f8-66442d9b44cf.png)

Give it some time to load all the user interface's resources into your browser and then press the 'Create dashboard' button.

![image](https://user-images.githubusercontent.com/73801588/215881108-0d8b931c-566f-48ff-829d-96defe4099f7.png)

One 'Dashboard' consists of a set of 'Visualizations' (one or more of them). And each 'Visualization' corresponds to 'one chart' or 'one table' (so one Dashboard may be filled with multiple charts and multiple tables).

Press the 'Create visualization' button to start creating the first visualization panel.

![image](https://user-images.githubusercontent.com/73801588/215881143-6939c3fb-1121-4fff-aa6a-5936e66373f0.png)

This will open the 'Create/Edit Visualization' screen, just like the following image.

![image](https://user-images.githubusercontent.com/73801588/215881166-17787743-7e0d-4818-b419-d44e05f293cd.png)

The work of 'creating a Dashboard' may look intimidating at first for new users. But as more as you use it, the easier it gets.

CACAO is empowered with an open-source platform for building, managing and executing dashboards – one called "KIBANA" (a trademark for 'Elastic Co'). It's well known in severall other open-source projects worldwide. If you have already used it before, you will feel at home.

As a 'dashboard artist', there are four major steps you will be doing for every visualization you build for your dashboards:

- Select your 'database' (internally it's referred as 'index pattern')
- Select your 'time range'.
- Select your 'chart type' (or present it as a 'table' if you want).
- Drag-and-drop fields to 'paint' your visualization.

For this tutorial, we will build a visualization that resembles a 'Balance Sheet'. This is what it will look like after we are done:

![image](https://user-images.githubusercontent.com/73801588/215881202-d3fbc064-838e-45e6-9704-a69fb74739bf.png)

In ' **fast-forward**' mode, these are all the configuration steps we need to accomplish to build this report:

- Selected the index pattern related to your template's name. All CACAO published index patterns starts with the prefix 'cacao\_pub\_'. The names that follows are the names provided at the templates. So, for example, if you created the template 'Gustavo General Ledger', the index pattern you must choose will be called 'cacao\_pub\_gustavo\_general\_ledger'.

- Selected a time range of a couple of years (it's enough for the purpose of covering all the data we have).

- Selected the 'chart type' to be 'TABLE' (i.e.: it will be presented as a table, not as chart).

- Using drag-and-drop and changing additional settings, configured the following as 'rows':

  - account\_code.keyword (top values, for a total of 20)
  - account\_name.keyword (top values)

- Using drag-and-drop and changing additional settings, configured the following as 'metrics':
  - debit (function: SUM)
  - credit (function: SUM)
  - balance\_usd (function: LAST VALUE, sorted by 'line\_sort')
  - Records (function: COUNT)

Once you are done configuring your visualization, you may 'SAVE' it by a click on the 'Save and return' button.

![image](https://user-images.githubusercontent.com/73801588/215881279-b9cd6a08-5ec3-4e69-8903-e7dd8f597457.png)

After this, you may 'save' the entire Dashboard (currently containing just one visualization) clicking the 'Save' button.

Now, since you have saved your 'Dashboard', you may 'reuse' it any time you want, if you ever come to update with more data.