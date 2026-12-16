# Marks on Expansions

**Nothing in your collections has changed.** A mark tells you something OCL noticed about an expansion: where its concepts and mappings came from, or a reference OCL couldn't use. It never changes your collection.

An expansion is made from its parameters and your collection version's references, and it can be made again by evaluating them again. A reference that names a repo version always keeps to that version.

## Where to find marks

Open a collection and choose the **Versions + Expansions** tab. A version's default expansion can carry one mark, under **Status**. Open it to see what it says and, if you can edit the collection, what you can do. For the rest (the numbers behind the mark, when OCL checked, and the expansion's parameters), choose **Details** from the expansion's three-dot menu.

- **Orange** marks are worth a look.
- **Grey** marks are good to know. There's nothing to fix.

## What to do about an orange mark

**On HEAD, follow the mark's action.**

Where the action is **New Expansion…**, make a new expansion beside the one you have. When it's for a newer release, its menu offers **Compare with the default expansion** to see what would change. If you like it, choose **Set as default** in its menu. Nothing changes until you do. Where the action is **Open References**, correct or remove the reference there.

**On a released version, there's nothing to do.** It stays as it is. Fix HEAD, and the next version you create starts clean.

**On a version that isn't released,** a mark that points to a reference or to the expansion's parameters has its action there. For the others, fix HEAD before you create the next version.

## Orange marks

### References not resolved

*"3 references bring in nothing."* OCL couldn't find what these references point to, so they add no concepts or mappings. Correct or remove them in the **References** tab.

### Unsupported filter

*"1 reference uses a filter OCL can't apply."* The reference brings in nothing. Replace the filter or remove the reference in **References**.

### Value set has no expansion

*"1 reference points to a value set with no expansion."* OCL can't use the value set until it has an expansion. Give the value set a default expansion if you can edit it, or replace the reference in your collection's **References**.

### Version parameter not found

*"OCL can't find a version this expansion asks for."* The version is named in the expansion's parameters. Parameters can't be changed on an existing expansion, so make a new expansion with the right version and set it as default.

### Repo version deleted

*"This expansion relies on a deleted version of CIEL."* A new expansion can use the latest released version instead.

### Unreleased content

*"8 concepts come from a version that isn't released."* A new expansion can use the newest release instead. If a reference names the unreleased version, the mark says so: release that version, or change the reference.

## Grey marks

### Uses HEAD

*"This expansion takes CIEL from HEAD, not from a release."* HEAD can still change, so the expansion can differ from one day to the next.

### Resource-versioned references

*"128 resource-versioned references are deprecated."* A reference that names one exact version of a concept or mapping still works. We strongly recommend an unversioned reference instead (most cases), or a repo-versioned one (some cases). Open **References** on HEAD to change them. Released versions stay as they are.

### No members

*"This expansion has no members."*

### Checking health

*"OCL is checking this expansion."* The result will show here.
