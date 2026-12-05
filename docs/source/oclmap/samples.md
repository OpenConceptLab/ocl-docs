# Mapper Sample Spreadsheets

Try the [OCL Mapper](overview.md) with a small spreadsheet of made-up terms. Each sample below is a CSV file with three to eight rows, and a suggested repository to map it to.

- **Guided** samples use clear, common names, so most rows find their code at the top of the list.
- **Real-world** samples use the abbreviations, brand names and misspellings that real data has. Expect to compare candidates and search more often.

## Set up a project with a sample

The [Quick Start](overview.html#quick-start) walks through every step. For a sample:

1. Download the sample, then upload it to a new mapping project.
2. Under **Target Repository**, choose the repository the sample names, and leave **Version** as the Mapper fills it in.
3. Under **Matching Algorithm**, make sure **OCL Semantic Algorithm** is selected. All the suggested repositories support it.
4. Under **Field Configuration**, map **Name** to **Name**. Leave **Code** unmapped: it holds the spreadsheet's own made-up codes, not codes from the repository.
5. Save the project and run **AutoMatch**.

Each sample says what we saw when we matched its rows, and which codes to look for. See [How these samples were checked](#how-these-samples-were-checked) for what that covers.

## Diagnoses

Map these samples to **ICD-11-WHO**, from **WHO**. We checked them against ICD-11-WHO 2026-01.

In ICD-11, an entry whose ID starts with `Block` groups other codes. Map to a code under it, not to the block. Many conditions also have an "unspecified" code beside the broader one: choose the one that fits your data.

### Guided diagnoses

[mapper_sample_diagnoses.csv](../mapper_sample_diagnoses.csv): eight common conditions.

| Row | Code to look for | What we saw |
|---|---|---|
| Malaria | `1F4Z` Malaria, unspecified | Third, after the block for malaria and `1F42` |
| Hypertension | `BA00.Z` Essential hypertension, unspecified | Tied first with `BA00` |
| Pneumonia | `CA40.Z` Pneumonia, organism unspecified | Tied first with `CA40` |
| Asthma | `CA23.32` Unspecified asthma, uncomplicated | Third |
| Epilepsy | `8A6Z` Epilepsy or seizures, unspecified | First |
| Anaemia | `3A9Z` Anaemias or other erythrocyte disorders, unspecified | Not among the first three, which name particular kinds of anaemia. Search for it in the **Search** tab |
| Tuberculosis | `1B1Z` Tuberculosis, unspecified | Second, after the block for tuberculosis |
| Diarrhoea | `ME05.1` Diarrhoea | First |

### Real-world diagnoses

[mapper_sample_diagnoses_real_world.csv](../mapper_sample_diagnoses_real_world.csv): eight diagnoses as a clinician might write them. One row is misspelled on purpose ("neopleasm").

| Row | What we saw |
|---|---|
| Lumbosacral radiculopathy | `8B93.Y` Other specified radiculopathy, first, then `8B93` Radiculopathy |
| Chronic fatigue | `8E49` Postviral fatigue syndrome, first, then `MG22` Fatigue. Choose by what the clinician meant |
| Congestive heart failure | `BD10` Congestive heart failure, first |
| Intussusception | Three candidates, one for each site: `DA91.0` Intussusception of small intestine first, then the appendix and the large intestine |
| Crohn's disease | `DD70` Crohn disease, tied first with `DD70.Z` Crohn disease, unspecified site |
| Primary malignant neopleasm of lower outer quadrant of breast | `2C6Z` Malignant neoplasms of breast, unspecified, first. The misspelling didn't matter, but the code is broader than the row |
| Family history of breast cancer | `QC61` Family history of malignant neoplasm, tied first with `QC61.Z`, its unspecified code. Neither names the breast: search for `QC61.3` Family history of malignant neoplasm of breast. The third candidate is a *personal* history code, so read each name before you choose |
| Right upper quadrant pain | Only `MD81.10` Pain localised to upper abdomen, a medium match |

## Procedures

Map these samples to **SNOMED-GPS**, from **SNOMED-International**: the SNOMED CT Global Patient Set. We checked them against its January 2026 release, `SnomedINTL_GPSRelease_PRODUCTION_20260101T120000Z`.

### Guided procedures

[mapper_sample_procedures.csv](../mapper_sample_procedures.csv): eight common procedures.

| Row | What we saw |
|---|---|
| Appendectomy | `80146002` Appendectomy, first |
| Cesarean section | `11466000` Cesarean section, first |
| Blood transfusion | Three close candidates: `5447007` Transfusion, `54790000` Transfusion of blood component and `116859006` Transfusion of blood product. Choose the one that fits your data |
| Hysterectomy | `236886002` Hysterectomy, first |
| Circumcision | `72310004` Circumcision, first |
| Insertion of pleural tube drain | `1381505000` Insertion of drainage tube into pleural cavity, first |
| Extraction of cataract | `54885007` Extraction of cataract, first |
| Nasogastric tube placement | `87750000` Insertion of nasogastric tube, first |

### Real-world procedures

[mapper_sample_procedures_real_world.csv](../mapper_sample_procedures_real_world.csv): eight procedures and imaging studies, with the abbreviations a hospital system might use.

| Row | What we saw |
|---|---|
| Colonoscopy with biopsy | `446745002` Colonoscopy and biopsy of colon, first |
| Abdominal CT with contrast | `32962002` CT of abdomen with contrast, first |
| Brain MRI | `816077007` MRI of brain, first |
| Gastric lavage | The first candidate is a device, `470433005` Gastric lavage system. The next two add what the row doesn't say: with instillation of a therapeutic substance, and with water. Search for `173830003` Irrigation of stomach, which SNOMED also names Gastric lavage |
| PA & Lat cxr | No candidates. Search for the full name, *chest X-ray, posteroanterior and lateral*, and look for `1290963007` Plain X-ray of chest, combined posteroanterior and lateral |
| ORIF femur | Only `119190009` Femur part, which is a body part, not a procedure. Search for *open reduction and internal fixation of femur* |
| Pelvis with frog leg view | `406451000119107` Plain X-ray of pelvis, frog leg view, second, after `715959009` Imaging of pelvis |
| Right humerus x-ray | `3671000087106` Plain X-ray of right humerus, the only candidate |

## Lab tests and imaging

Map these samples to **LOINC**, from **Regenstrief**. We checked them against LOINC 2.82. Under **Target Repository**, leave **Default Filter** selected: it keeps the search to LOINC's codes for tests and other observations.

### Guided lab tests

[mapper_sample_lab_tests.csv](../mapper_sample_lab_tests.csv): three lab tests, with a **Specimen** column. [Your First Mapping Project](first-project.md) follows this sample step by step.

For **Specimen**, the Mapper suggests **Property: SYSTEM**, LOINC's own field for the specimen. Leave that as it is.

LOINC has a code for each way a test can be measured: on which specimen, and as a mass, an amount or a presence. So lab tests take the most comparing of these samples. Look at the property and the specimen in each candidate's name.

| Row | Code to look for | What we saw |
|---|---|---|
| Glucose | `2345-7` Glucose [Mass/volume] in Serum or Plasma | Not among the first five |
| Hemoglobin | `718-7` Hemoglobin [Mass/volume] in Blood | Not among the first four, which included `110885-1` Hemoglobin [Measurement] in Blood and `717-9` Hemoglobin [Presence] in Blood |
| Potassium | `2823-3` Potassium [Moles/volume] in Serum or Plasma | Not among the first five, which included `108797-2` Potassium [Measurement] in Serum or Plasma and `22760-3` Potassium [Mass/volume] in Serum or Plasma |

### Guided imaging

[mapper_sample_imaging.csv](../mapper_sample_imaging.csv): three imaging studies.

| Row | What we saw |
|---|---|
| Chest X-ray, PA and lateral | `42272-5` XR Chest PA and Lateral, first |
| CT scan, head | `24725-4` CT Head, first |
| Ultrasound, abdomen | The first candidate is wrong: `19809-3` Diagnosis Abdomen. Search for `24558-9` US Abdomen |

## Medications

### Real-world medications

[mapper_sample_medications_real_world.csv](../mapper_sample_medications_real_world.csv): eight medicines, by generic and brand names. Map it to **CIEL**, from **CIEL**. We checked it against CIEL v2026-11-25.

| Row | What we saw |
|---|---|
| Anastrozole | `71244` Anastrozole, first |
| Orforglipron | `170799` Orforglipron, first |
| Prednisolone/sulfacetamide | `105218` Prednisolone / sulfacetamide, first |
| Baxfendy | `170819` Baxdrostat, first: the brand name found its generic |
| Albuterol | The first two candidates are combinations, and the third is `70461` Albuterol sulfate, a salt the row doesn't name. Search for `798` Salbutamol, albuterol's other name |
| Carbagen | Two wrong candidates with similar spellings, `72872` Carbomer and `72825` Carbarson. Carbagen is a brand of carbamazepine: search for that |
| Rinvoq, Coartem | No candidates, though CIEL lists both brand names. Search for either name in the **Search** tab to find `166115` Upadacitinib and `1447` Artemether / lumefantrine |

## Mixed

### Guided mixed sample

[mapper_sample_mixed.csv](../mapper_sample_mixed.csv): diagnoses, lab tests, imaging and procedures together. Map it to **CIEL**, from **CIEL**, which covers all of these. We checked it against CIEL v2026-11-25.

Seven of the eight rows found their code first: Malaria `116128`, Hypertension `117399`, Serum glucose `887`, Haemoglobin `21`, Thyroid stimulating hormone test `161505`, Cesarean section `1171` and Blood transfusion `1063`.

For **Chest X-ray, PA and lateral**, `161251` Diagnostic radiography of chest, combined PA and lateral came second, just behind `170778` X-ray of chest, single posteroanterior view. The row names both views, so choose `161251`.

## How these samples were checked

On December 5, 2026, we matched each row's name on OCL Online, with the OCL Semantic Algorithm and the reranker, against the release each sample names. That's how AutoMatch finds its candidates. We looked at the first three to five candidates for each row, and the Mapper lists more. Two things weren't part of that check:

- **The OCL AI Assistant.** It wasn't run, so its recommendations may differ from the candidates listed here.
- **Other columns and filters.** Only names were matched. For LOINC, the check didn't use the Mapper's **Default Filter** or the lab sample's **Specimen**, so your list may differ there.

Results also change as repositories publish new releases. If what you see differs from this page, compare the candidates and choose the code that fits your data.
