The `LoadPrideDatasetCard` allows the user to load any dataset from the PRIDE-archive. The user enters a valid PRIDE id after which the required information is downloaded and transformed into an `Assay`.

# Events emitted
## create-assay
Fired after the user chose to create a new PRIDE assay.

**Arguments:**
* `assay: Assay` &rarr; The assay that's based on a PRIDE assay, and that was modified to suit the user's needs.

## store-assay
Fired after creation of a new assay by the user, in the event that he also chose to persistently store the assay.

**Arguments:**
* `assay: Assay` &rarr; The assay that was created by the user and that should be persistently stored.