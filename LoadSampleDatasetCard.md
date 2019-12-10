The `LoadSampleDatasetCard` asynchronously downloads all sample datasets that are present in the Unipept database and provides the user with the option to select any one of these.

# Events emitted
## create-assay
Fired after creation of a new assay by the user.

**Arguments**:
* `assay: Assay` &rarr; The assay that was created by the user.

## store-assay
Fired after creation of a new assay by the user, in the event that he also chose to persistently store the assay.

**Arguments**:
* `assay: Assay` &rarr; The assay that was created by the user and that should be persistently stored.