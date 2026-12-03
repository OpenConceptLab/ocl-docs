# Collection Expansions

## Overview

The API exposes an expansion subresource, as part of collections, which represents an evaluated set of concepts and, optionally, associations. OCL uses a collection’s references and a set of parameters to determine how an expansion is evaluated. References can point directly to resources (e.g. “/orgs/WHO/sources/ICD-10-WHO/concepts/K14.0/”), or they can provide logic to find one or more resources (e.g. “/orgs/WHO/sources/ICD-10-WHO/concepts/?q=Glossitis”). A collection version, which consists of a set of references, can then be evaluated as an expansion. Expansions contain the results of the evaluated reference(s) at that point in time, based on a set of optional parameters (e.g. “published since date:2020-03-31”). Any number of expansions can be created for a given value set definition, each of which is based on user-provided parameters.

Expansions can be generated manually, both in the API and in the TermBrowser, or collections can be “auto-expanded”. An auto-expanded collection will be reactive to references that are added to the collection’s HEAD version, and it will update the automatically generated expansion with every change in references. No parameters are specified in this auto-expansion.

For the full end-to-end evaluation pipeline — how references are resolved and processed into expansion contents — see [Collection Reference Evaluation Logic](collectionReferenceEvaluation.md).

### Version locking

An expansion keeps every unversioned reference to the same source or value set on one version: the first unversioned reference sets the version, and later ones use the same one, even after that version is retired or a newer release comes out. References that name a source version, and the `system-version` parameter, take precedence. Version Locking in [Collection Reference Evaluation Logic](collectionReferenceEvaluation.md) has the full rules, including what a rebuild does, when a lock carries over to references added later, how a new collection version is built, and how to check expansions built before version locking.

The list of supported expansion parameters are listed below, along with their current development status in OCL.

## Generate an expansion for a collection version

```
POST /orgs/:org/collections/:collection/:collectionVersion/expansions/
POST /users/:user/collections/:collection/:collectionVersion/expansions/
POST /user/collections/:collection/:collectionVersion/expansions/
```
* Input
    * `mnemonic` (required) string - used to identify the expansion in the URL (usually an acronym e.g. Community-MCH)
    * `parameters` (required) dict - specifies which parameters will be used to evaluate the expansion. See below for parameter list, and see table below for more descriptions.
        * `filter` (optional) string 
        * `exclude-system` (optional) string
        * `system-version` (optional) string
        * `date` (optional) string
        * `count` (optional) numeric
        * `offset` (optional) numeric
        * `activeOnly` (optional) boolean
        * `includeDesignations` (optional) boolean
        * `includeDefinition` (optional) boolean
        * `excludeNested` (optional) boolean
        * `excludeNotForUI` (optional) boolean
        * `excludePostCoordinated` (optional) boolean
        * `check-system-version` (optional) string
        * `force-system-version` (optional) string

### Request Payload example
```
{
    "mnemonic": "test",
    "parameters": {
        "filter": "a",
        "exclude-system": "as",
        "system-version": "asd",
        "date": "2020",
        "count": 0,
        "offset": 0,
        "activeOnly": true,
        "includeDesignations": true,
        "includeDefinition": false,
        "excludeNested": false,
        "excludeNotForUI": true,
        "excludePostCoordinated": true,
        "check-system-version": "",
        "force-system-version": ""
    }
}
```
### Response
```
Status: 201 Created
```
```
{
    "mnemonic": "test",
    "id": 2457,
    "parameters": {
        "filter": "a",
        "exclude-system": "as",
        "system-version": "asd",
        "date": "2020",
        "count": 0,
        "offset": 0,
        "activeOnly": true,
        "includeDesignations": true,
        "includeDefinition": false,
        "excludeNested": false,
        "excludeNotForUI": true,
        "excludePostCoordinated": true,
        "check-system-version": "",
        "force-system-version": ""
    },
    "canonical_url": null,
    "url": "/users/ocladmin/collections/testjoe14Apr22/HEAD/expansions/test/",
    "is_processing": false
}
```

If `system-version` names two different versions of one source (for example `http://loinc.org|2.56,http://loinc.org|2.57`), the request fails and no expansion is created:
```
Status: 400 Bad Request
```
```
{
    "parameters": {
        "system-version": [
            "Names more than one version of /orgs/Regenstrief/sources/LOINC/: http://loinc.org|2.56, http://loinc.org|2.57. Use only one version of a source in system-version."
        ]
    }
}
```

A `system-version` of `null` or `""` is the same as leaving it out. Any other value that isn't a string (such as a list, a number or `false`) also fails with `400 Bad Request`.

### Expansion Parameters
Adapted from [FHIR’s value set expansion specification](https://www.hl7.org/fhir/valueset-operation-expand.html):

|     Input Parameter    | Development Timeline |                                                                                                                                                                                                                                                                                                                                                                                                                                 Description                                                                                                                                                                                                                                                                                                                                                                                                                                |
|:----------------------:|:--------------------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| url                    | Done                 | A canonical reference to a value set. The server must know the value  set (e.g. it is defined explicitly in the server's value sets, or it is  defined implicitly by some code system known to the server                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| valueSet               | TBD                  | The value set is provided directly as part of the request. Servers may choose not to accept value sets in this fashion                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| valueSetVersion        | Done                 | The identifier that is used to identify a specific version of the  value set to be used when generating the expansion. This is an arbitrary  value managed by the value set author and is not expected to be  globally unique. For example, it might be a timestamp (e.g. yyyymmdd) if  a managed version is not available.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| context                | TBD                  | The context of the value set, so that the server can resolve this to  a value set to expand. The recommended format for this URI is  [Structure Definition URL]#[name or path into structure definition] e.g.   http://hl7.org/fhir/StructureDefinition/observation-hspc-height-hspcheight#Observation.interpretation.  Other forms may be used but are not defined. This form is only usable  if the terminology server also has access to the conformance registry  that the server is using, but can be used to delegate the mapping from  an application context to a binding at run-time                                                                                                                                                                                                                                                                              |
| contextDirection       | TBD                  | If a context is provided, a context direction may also be provided.  Valid values are: - 'incoming': the codes a client can use for PUT/POST  operations, and - 'outgoing', the codes a client might receive from the  server. The purpose is to inform the server whether to use the value set  associated with the context for reading or writing purposes (note: for  most elements, this is the same value set, but there are a few elements  where the reading and writing value sets are different)                                                                                                                                                                                                                                                                                                                                                                  |
| filter                 | Deployed             | A text filter that is applied to restrict the codes that are  returned (this is useful in a UI context). The interpretation of this is  delegated to the server in order to allow to determine the most optimal  search approach for the context. The server can document the way this  parameter works in TerminologyCapabilities.expansion.textFilter. Typical  usage of this parameter includes functionality like: * using left  matching e.g. "acut ast" * allowing for wild cards such as %, &, ? *  searching on definition as well as display(s) * allowing for search  conditions (and / or / exclusions) Text Search engines such as Lucene or  Solr, long with their considerable functionality, might also be used.  The optional text search might also be code system specific, and servers  might have different implementations for different code systems |
| date                   | Deployed             | The date for which the expansion should be generated. if a date is  provided, it means that the server should use the value set / code  system definitions as they were on the given date, or return an error if  this is not possible. Normally, the date is the current conditions  (which is the default value) but under some circumstances, systems need  to generate an expansion as it would have been in the past. A typical  example of this would be where code selection is constrained to the set  of codes that were available when the patient was treated, not when the  record is being edited. Note that which date is appropriate is a matter  for implementation policy.                                                                                                                                                                                |
| offset                 | Upcoming             | Paging support - where to start if a subset is desired (default = 0). Offset is number of records (not number of pages)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| count                  | Upcoming             | Paging support - how many codes should be provided in a partial page  view. Paging only applies to flat expansions - servers ignore paging if  the expansion is not flat. If count = 0, the client is asking how large  the expansion is. Servers SHOULD honor this request for hierarchical  expansions as well, and simply return the overall count                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| includeDesignations    | Upcoming             | Controls whether concept designations are to be included or excluded in value set expansions                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| designation            |                      | A token that specifies a system+code that is either a use or a  language. Designations that match by language or use are included in the  expansion. If no designation is specified, it is at the server  discretion which designations to return                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| includeDefinition      | Upcoming             | Controls whether the value set definition is included or excluded in value set expansions                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| activeOnly             | Deployed             | Controls whether inactive concepts are included or excluded in value  set expansions. Note that if the value set explicitly specifies that  inactive codes are included, this parameter can still remove them from a  specific expansion, but this parameter cannot include them if the value  set excludes them                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| excludeNested          | TBD                  | Controls whether or not the value set expansion nests codes or not (i.e. ValueSet.expansion.contains.contains)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| excludeNotForUI        | TBD                  | Controls whether or not the value set expansion is assembled for a  user interface use or not. Value sets intended for User Interface might  include 'abstract' codes or have nested contains with items with no code  or abstract = true, with the sole purpose of helping a user navigate  through the list efficiently, where as a value set not generated for UI  use might be flat, and only contain the selectable codes in the value  set. The exact implications of 'for UI' depend on the code system, and  what properties it exposes for a terminology server to use. In the FHIR  Specification itself, the value set expansions are generated with  excludeNotForUI = false, and the expansions used when generated schema /  code etc, or performing validation, are all excludeNotForUI = true.                                                             |
| excludePostCoordinated | TBD                  | Controls whether or not the value set expansion includes post coordinated codes                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| displayLanguage        | Deployed             | Specifies the language to be used for description in the expansions  i.e. the language to be used for ValueSet.expansion.contains.display                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| exclude-system         | Deployed             | Code system, or a particular version of a code system to be excluded  from the value set expansion. The format is the same as a canonical  URL: [system]\|[version] - e.g. http://loinc.org\|2.56                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| system-version         | Deployed             | Specifies a version to use for a system, if the value set does not  specify which one to use. The format is the same as a canonical URL:  [system]\|[version] - e.g. http://loinc.org\|2.56. In OCL, a version named here takes precedence over the expansion's version lock for references that don't name a version.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| check-system-version   | Upcoming             | Edge Case: Specifies a version to use for a system. If a value set  specifies a different version, an error is returned instead of the  expansion. The format is the same as a canonical URL: [system]\|[version]  - e.g. http://loinc.org\|2.56                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| force-system-version   | Upcoming             | Edge Case: Specifies a version to use for a system. This parameter  overrides any specified version in the value set (and any it depends  on). The format is the same as a canonical URL: [system]\|[version] -  e.g. http://loinc.org\|2.56. Note that this has obvious safety issues, in  that it may result in a value set expansion giving a different list of  codes that is both wrong and unsafe, and implementers should only use  this capability reluctantly. It primarily exists to deal with situations  where specifications have fallen into decay as time passes. If the  value is override, the version used SHALL explicitly be represented in  the expansion parameters                                                                                                                                                                                  |


## Get all expansions for a collection
Returns all expansions across all versions of a collection.
```
GET /orgs/:org/collections/:collection/expansions/
GET /users/:user/collections/:collection/expansions/
GET /user/collections/:collection/expansions/
```

* Input
    * `includeSummary` (optional) boolean - default is false; set to true to return summary counts of active concepts and mappings
    * `verbose` (optional) boolean - default is false; set to true to return full concept details instead of the summary

### Response
Status: 200 OK

Returns a list of all expansions from all versions of the collection. The response format is the same as "Get a list of expansions for a collection version" below.

## Get a list of expansions for a collection version
```
GET /orgs/:org/collections/:collection/:collectionVersion/expansions/
GET /users/:user/collections/:collection/:collectionVersion/expansions/
GET /user/collections/:collection/:collectionVersion/expansions/
```

* Input
    * `includeSummary` (optional) boolean - default is false; set to true to return summary counts of active concepts and mappings
    * `verbose` (optional) boolean - default is false; set to true to return full concept details instead of the summary

### Response
Status: 200 OK

```
[
    {
      "mnemonic": "test",
      "id": 2457,
      "parameters": {
        "date": "2020",
        "count": 0,
        "filter": "a",
        "offset": 0,
        "activeOnly": true,
        "excludeNested": false,
        "exclude-system": "as",
        "system-version": "asd",
        "excludeNotForUI": true,
        "includeDefinition": false,
        "includeDesignations": true,
        "check-system-version": "",
        "force-system-version": "",
        "excludePostCoordinated": true
      },
      "canonical_url": null,
      "url": "/users/ocladmin/collections/testjoe14Apr22/HEAD/expansions/test/",
      "summary": {
        "active_concepts": 10,
        "active_mappings": 10
      },
      "created_on": "2022-04-29T14:34:44.284572Z",
      "created_by": "ocladmin",
      "is_processing": false
    },
    {
      "mnemonic": "v4-once-more",
      "id": 2456,
      "parameters": {
        "date": "",
        "count": 0,
        "filter": "",
        "offset": 0,
        "activeOnly": false,
        "excludeNested": false,
        "exclude-system": "",
        "system-version": "http://test.com/fakeurl|v4",
        "excludeNotForUI": true,
        "includeDefinition": false,
        "includeDesignations": true,
        "check-system-version": "",
        "force-system-version": "",
        "excludePostCoordinated": true
      },
      "canonical_url": null,
      "url": "/users/ocladmin/collections/testjoe14Apr22/HEAD/expansions/v4-once-more/",
      "summary": {
        "active_concepts": 4,
        "active_mappings": 3
      },
      "created_on": "2022-04-28T15:23:19.439663Z",
      "created_by": "ocladmin",
      "is_processing": false
    }
]
```

## Get an expansion for a collection version
```
GET /orgs/:org/collections/:collection/:collectionVersion/expansions/:expansionID
GET /users/:user/collections/:collection/:collectionVersion/expansions/:expansionID
GET /user/collections/:collection/:collectionVersion/expansions/:expansionID
```
* Input
    * `includeSummary` (optional) boolean - default is false; set to true to return summary counts of active concepts and mappings
    * `verbose` (optional) boolean - default is false; set to true to return full concept details instead of the summary

### Response
Status: 200 OK
```
{
  "mnemonic": "test",
  "id": 2457,
  "parameters": {
    "date": "2020",
    "count": 0,
    "filter": "a",
    "offset": 0,
    "activeOnly": true,
    "excludeNested": false,
    "exclude-system": "as",
    "system-version": "asd",
    "excludeNotForUI": true,
    "includeDefinition": false,
    "includeDesignations": true,
    "check-system-version": "",
    "force-system-version": "",
    "excludePostCoordinated": true
  },
  "canonical_url": null,
  "url": "/users/ocladmin/collections/testjoe14Apr22/HEAD/expansions/test/",
  "summary": {
    "active_concepts": 10,
    "active_mappings": 10
  },
  "is_processing": false,
  "unresolved_repo_versions": [],
  "explicit_source_versions": [],
  "evaluated_source_versions": [
    {
      "type": "Source Version",
      "short_code": "MySource",
      "id": "v2",
      "version": "v2",
      "url": "/orgs/MyOrg/sources/MySource/",
      "version_url": "/orgs/MyOrg/sources/MySource/v2/",
      "released": true,
      "retired": false
    }
  ],
  "explicit_collection_versions": [],
  "evaluated_collection_versions": []
}
```

The repository version lists show the source and collection versions the expansion used: `explicit_*` for references that name a version, `evaluated_*` for unversioned references. Each entry is a source or collection version summary (shortened above). `unresolved_repo_versions` lists repositories OCL couldn't resolve, and references pinned to a concept or mapping version that the source version they resolved to doesn't hold. See [Version Locking](collectionReferenceEvaluation.md) for how OCL fills these lists.

## Rebuild an expansion
```
POST /orgs/:org/collections/:collection/:collectionVersion/expansions/:expansionID/re-evaluate/
POST /users/:user/collections/:collection/:collectionVersion/expansions/:expansionID/re-evaluate/
POST /user/collections/:collection/:collectionVersion/expansions/:expansionID/re-evaluate/
```
Clears the expansion's members, its repository version lists and `unresolved_repo_versions`, then evaluates every reference again with the expansion's parameters. The version lock starts over, so references that don't name a version move to the latest release of their source or value set, or to the version the `system-version` parameter names. This is how an expansion moves off a lock on HEAD or on a retired release. References pinned to a concept or mapping version keep that version. Only the collection's owner, members of its owning organization and staff can rebuild an expansion. TBv3 calls this *Rebuild*.

The expansion of a collection version created with `expansion: lock` is the exception: a rebuild keeps the value-set versions it was created with, and its source versions are kept through its `system-version` parameter, so it keeps resolving to the versions HEAD's expansion used. If a version that parameter names has since been deleted, the entry is listed in `unresolved_repo_versions` and references to that source resolve to its latest release.

A released collection version's expansion can be rebuilt too, and its members can change. The API rebuilds it without a warning; TBv3 shows a notice first.

A rebuild saves each reference's new result back to the reference when the expansion is its collection version's default. To see what a rebuild would change, create a similar expansion with the same parameters and compare the two first; TBv3 offers this before *Rebuild*.

### Response
* `204 No Content` - the rebuild finished within the request
* `202 Accepted` - the rebuild is still running; the response describes the task
* `409 Conflict` - the expansion is already being processed

## Check an expansion for newer repository versions
```
GET /orgs/:org/collections/:collection/:collectionVersion/expansions/:expansionID/resolved-repo-updates/
GET /users/:user/collections/:collection/:collectionVersion/expansions/:expansionID/resolved-repo-updates/
GET /user/collections/:collection/:collectionVersion/expansions/:expansionID/resolved-repo-updates/
```
For each repository version in the expansion's four lists, OCL resolves the repository again with `$resolveReference`, ignoring any version. The response maps each listed version for which that gives a different version, normally a newer release, to the version it gives now. An empty object means every listed version is current.

### Response
Status: 200 OK
```
{
    "/orgs/MyOrg/sources/MySource/v1/": "/orgs/MyOrg/sources/MySource/v2/"
}
```

## Delete an expansion for a collection version
```
DELETE /orgs/:org/collections/:collection/:collectionVersion/expansions/:expansionID
DELETE /users/:user/collections/:collection/:collectionVersion/expansions/:expansionID
DELETE /user/collections/:collection/:collectionVersion/expansions/:expansionID
```

### Response
Status: 204 No Content

