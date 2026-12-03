# OCL FHIR Core (beta)

## Make your first request
OCL's hosted FHIR service is at `https://fhir.openconceptlab.org/fhir`. Every request needs your OCL API token, except the one for the service's capability statement, `/fhir/metadata`.

1. Copy your API token from your profile in the [OCL TermBrowser](https://app.openconceptlab.org): sign in, select the profile icon at the top right, then **My Profile**, then **Copy API token**. If you don't have an account yet, see [Copy your API token](https://docs.openconceptlab.org/en/latest/oclapi/overview.html#copy-your-api-token).
2. Paste your token into this request in place of `YOUR_API_TOKEN`, and run it in a terminal. It looks up the LOINC code `2823-3`:

```
curl -H 'Authorization: Token YOUR_API_TOKEN' \
'https://fhir.openconceptlab.org/fhir/CodeSystem/$lookup?system=http://loinc.org&code=2823-3'
```

You'll see a `Parameters` resource with the code's name in LOINC. It starts with these values, and goes on to list the code's other names and its properties:

```json
{
    "resourceType": "Parameters",
    "parameter": [
        {"name": "name", "valueString": "LOINC"},
        {"name": "version", "valueString": "2.82"},
        {"name": "display", "valueString": "Potassium [Moles/volume] in Serum or Plasma"},
        {"name": "code", "valueCode": "2823-3"},
        {"name": "system", "valueUri": "http://loinc.org"}
    ]
}
```

If the token is missing or wrong, the service refuses the request with `403 Forbidden`, and you'll see an `OperationOutcome` that says "Authentication required".

To see what the service supports, open its [capability statement](https://fhir.openconceptlab.org/fhir/metadata). The [Swagger page](https://fhir.openconceptlab.org/swagger/) lists each request and its parameters.

## What OCL supports
OCL supports a subset of the [FHIR R4 Terminology Services specification](https://hl7.org/fhir/R4/terminology-service.html). OCL FHIR Core (beta) implementation supports the FHIR `CodeSystem`, `ValueSet` and `ConceptMap` terminology resources and their operations (`$validate-code`, `$lookup`, `$expand`, and `$translate`) in alignment with the [IHE Sharing Valuesets and Concept Maps (SVCM) Profile](https://profiles.ihe.net/ITI/SVCM/). Users may interchangeably interact with terminology resources loaded into OCL using the OCL FHIR Core API or the OCL API.

## XML support
OCL FHIR accepts and returns `application/fhir+xml` and `application/xml` as well as JSON, selected with the `Accept` header or `_format`. Conversion happens inside the API.

Example requests:
```
curl 'https://fhir.openconceptlab.org/fhir/CodeSystem' \
  --header 'Authorization: Token YOUR_API_TOKEN' \
  --header 'Accept: application/xml'

curl 'https://fhir.openconceptlab.org/fhir/CodeSystem' \
  --header 'Authorization: Token YOUR_API_TOKEN' \
  --header 'Accept: application/fhir+xml'

curl 'https://fhir.openconceptlab.org/fhir/ValueSet' \
  --header 'Authorization: Token YOUR_API_TOKEN' \
  --header 'Accept: application/xml'
```

## FHIR NPM Package Import
This feature provides an API method to import [FHIR NPM Packages](https://hl7.org/fhir/packages.html) directly from the [HL7 FHIR NPM Package Registry](https://registry.fhir.org/). It also enhances the bulk import tool in OCL to support FHIR resources and Does 44.

The integral part of the work is to make large imports memory efficient by implementing streamed file read as opposed to loading the entire file in memory.

The implementation so far includes:
1. Endpoint for fetching a package from NPM registry and importing for authenticated users under a selected namespace (org or user) (API only) (must for MVP)
2. Overwrite existing resources if id and version matches in the same namespace (must for MVP)
3. Create new versions of resources if only id matches (must for MVP)
4. Import all currently supported resources i.e. CodeSystem, ValueSet, ConceptMap (must for MVP)

Remaining work:
1. Endpoint for uploading and importing a package for authenticated users under a selected namespace (org or user) (API only) (must for MVP)
2. UI for uploading or fetching a package and importing (UI only) (must for MVP)
3. Fetching dependent packages (must for MVP)
4. A summary of imported packages and created/updated resources (nice to have for MVP)
5. A dialog presented before importing for the user to confirm which lists all package dependencies that needs to be imported (nice to have for MVP)
