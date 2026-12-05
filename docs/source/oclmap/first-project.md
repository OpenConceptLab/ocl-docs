# Your First Mapping Project

This guide takes a small spreadsheet of lab tests from upload to a first mapped row in the [OCL Mapper](overview.md). You'll match the tests to LOINC, a standard terminology for lab tests, read what the OCL AI Assistant recommends for one of them, and approve its code.

You need a computer with a web browser and an account on OCL Online. If you install the Mapper yourself, the steps are the same once your OCL has LOINC with semantic search, but the OCL AI Assistant is [available on OCL Online](matching-algorithms.html#available-on-ocl-online) only.

## 1. Download the sample

Download [mapper_sample_lab_tests.csv](../mapper_sample_lab_tests.csv).

**You should see** a small file in your downloads. It has one row for each lab test, and three columns: **Code**, the lab's own code for the test, **Name** and **Specimen**. This guide follows the row for Hemoglobin.

The other [sample files](samples.md) cover diagnoses, procedures and medications.

<!-- Check before merging: the download and the samples page come with OpenConceptLab/ocl-docs#80, and the sample must keep its Hemoglobin row (OpenConceptLab/ocl_issues#2955). -->

## 2. Open a new project

1. Open [a new mapping project](https://map.openconceptlab.org/map-projects/new).
2. If the Mapper asks you to, sign in. If you create an account first, open the link again once you're signed in.

**You should see** a page headed **Configure Mapping Project**. You're going to work down this page, from top to bottom. **Project Owner** already shows your username.

<!-- Screenshot 1: the new project page, before anything is filled in -->

## 3. Upload the sample

1. Under **Input Data**, click **Upload file** and choose the file you downloaded.
2. In **Name**, replace the file's name with one you'll recognize, such as `My first lab tests`.
3. In **Context**, say in a few words where the data comes from, such as `Routine lab tests at a general hospital`. The OCL AI Assistant reads this.

**You should see** the sample's rows in a table on the left, and the project's settings on the right. Scroll down the settings to reach the next steps. Every row is **Unmapped** for now. **Input Language** says English, which is right for this sample.

<!-- Screenshot 2: the sample's rows on the left, the settings on the right -->

## 4. Choose what to map to

1. Under **Target Repository**, click **Repository** and choose **LOINC** from **Regenstrief**, the organization that publishes it. If it isn't in the list, type `LOINC`. Other organizations have repositories called LOINC too, so check that the owner is Regenstrief.
2. Leave **Version** as the Mapper fills it in.

**You should see** a release number in **Version** after a moment. It's the latest LOINC release that supports semantic search, which the next step uses. Below it, **Default Filter** is selected. Leave it that way: it keeps the search to LOINC's codes for tests and other observations.

<!-- Screenshot 3: the Repository list, with Regenstrief's LOINC -->
<!-- Screenshot 4: LOINC chosen, with its Version and Default Filter -->

## 5. Check the matching algorithm

Look under **Matching Algorithm**. There's nothing to choose: the Mapper selects the algorithm for you when the release supports semantic search.

**You should see** a box labeled **OCL Semantic Algorithm**. It searches LOINC by meaning, so it can find a test whose name uses different words from yours. [Matching Algorithms](matching-algorithms.md) explains the others.

Leave **Score Configuration** as it is.

<!-- Check before merging: steps 5 to 7 describe the Mapper with OpenConceptLab/ocl_online#841 (decided on Dec 5). -->
<!-- Screenshot 5: OCL Semantic Algorithm under Matching Algorithm -->

## 6. Check the columns

**Field Configuration** lists the sample's columns under **Input Column**, and what each one holds under **Mapped Field**.

1. Check that the **Name** column is mapped to **Name**. Every project needs this one: AutoMatch compares it with the names in LOINC.
2. Leave the other two columns as they are. **Code** is the lab's own code, so it isn't mapped to anything. For **Specimen**, the Mapper suggests **Property: SYSTEM**, which is LOINC's own field for the specimen.

**You should see** a check mark next to **Name**. If you have the OCL AI Assistant, **Send to OCL AI Assistant** is on for all three columns, so it can use the specimen too.

<!-- Screenshot 6: Field Configuration with the sample's three columns, and Save & Close -->

## 7. Save the project

Click **Save & Close**, at the bottom of the settings.

**You should see** the message **Successfully Saved.** If something is missing, the message says what it is, and the settings stay open. Once the project is saved, the settings close, and the table fills the page. To open the settings again, click the gear above the table.

<!-- Screenshot 7: the saved project -->

## 8. Run AutoMatch

1. Click **AutoMatch**, above the table.
2. Check that **Retrieve candidates** and **Recommend matches with the OCL AI Assistant** are both selected. If the second one isn't there, you don't have the OCL AI Assistant. Carry on without it, and skip step 9.
3. Click **Submit**.

**You should see** **Stop Processing** near the project's name, and the **AutoMatch** button counting the time. Keep the page open while it runs. The Mapper first finds the LOINC codes that could fit each row, its candidates. Then the OCL AI Assistant, if you selected it, goes through the rows.

AutoMatch is done when **Stop Processing** goes away.

<!-- Screenshot 8: the AutoMatch window, with both boxes selected -->
<!-- Screenshot 9: a run in progress -->

## 9. Read the result for one row

1. Click the **Hemoglobin** row.
2. On the right, find the box headed **OCL AI Assistant**.
3. Read its answer. Click **More** if the text is cut off.

**You should see**:

- **Assessment**: how well the assistant thinks its choice fits.
- **Primary**: the code it recommends. For Hemoglobin, expect `718-7`, the code for *Hemoglobin [Mass/volume] in Blood*. An AI's answer can vary, so read its reasons if you get another one.
- **Alternates**: other codes it considered close.
- Its reasons, in a few sentences.

The candidates are listed below that box, in groups from best to worst score. The score says how well a candidate's name matches yours. A blue icon marks the code the assistant recommends, and an orange icon marks its alternates.

<!-- Screenshot 10: the Hemoglobin row, with the OCL AI Assistant's answer and the candidates -->

## 10. Map the row

Before you approve a code, check that it's for the same test, on the same specimen, as your row.

1. Look at **Target Code**, at the top right. AutoMatch fills it in when a candidate fits well enough to propose. If it's missing, or isn't the code you want, click **Map** next to the one you want in the list of candidates.
2. If the code you want isn't in that list, open the **Search** tab, search for it by name or code, and click **Map** there. For Hemoglobin, that's `718-7`.
3. Click **Approve**.

**You should see** the label next to **Mapping Decisions** change to **Approved**, and the count under **Approved**, above the table, go up to 1. The Mapper saves your decision within a few seconds.

That's your first mapped row: your lab's code for hemoglobin now has a LOINC code.

<!-- Check before merging: AutoMatch proposes the candidate with the highest score today, and the assistant's recommendation after OpenConceptLab/ocl_issues#2908. The step reads right either way. -->
<!-- Screenshot 11: the Hemoglobin row, approved -->

## Map the other rows

Open each of the other rows and do the same. A row that's still **Unmapped** needs you to choose: click **Map** next to the candidate you want. **Approve and Next** approves a row and opens the next one for you.

- **If the assistant recommends another code than the one in Target Code,** compare the two. To keep the one in **Target Code**, approve it. To use the other, click **Map** next to it first.
- **If a row doesn't belong in your map,** choose **Exclude**, then approve.

To take your work with you, close the row, click the download icon above the table and choose **Download CSV**. You get your spreadsheet back with new columns. The three to look at first are `__row_map_status__`, which says whether you've approved the row, `__map_concept_id__`, its LOINC code, and `__map_concept_name__`.

Your project is in the **Mapping Projects** tab of your profile whenever you want to come back to it.

## If something looks different

| What you see | What to do |
|---|---|
| *Missing required field:* and the name of a field | Upload the file and give the project a name (step 3). |
| *Missing required column mapping: Name.* | Map the column with your terms to **Name** (step 6). |
| *Select a target repository version before saving.* | Choose a repository and its version (step 4). |
| There's no **AutoMatch** button | In a narrow window it's an icon with an A, or in the menu under the three dots. |
| There's nothing under **Matching Algorithm**, or *No matching algorithm is configured for this project* | Click **Select an algorithm** in the project's settings, and choose **OCL Semantic Algorithm** (step 5). |
| A row has no answer from the OCL AI Assistant | Open the row and click **OCL AI Assistant**, above its candidates. If it has no candidates, use the **Search** tab (step 10). |

## Use your own spreadsheet

Your file can be a CSV or Excel file. Give it one row for each term and put the column names in the first row. Only the names of your terms are required. A column that says more about each term, such as its specimen or its unit, helps the OCL AI Assistant choose.

Then follow the same steps, with the repository that suits your data. The [sample files](samples.md) page suggests one for each kind of data. If its version doesn't support semantic search, choose **OCL Search Algorithm** in step 5.

The [overview](overview.md) explains every field in the project's settings.
