The `LoadLocalDatasetCard` displays a list of all assays that are persistently stored on the user's local computer. The component provides him with the option to select one of these assays for analysis.

# Props
* `storedDatasets: Assay[]` &rarr; All datasets that are stored in persistent storage (and have already been loaded into memory). The user is able to chose each any one of these items and start an analysis.

# Events emitted
## create-assay
Fired after the user chose to load a specific assay from persistent storage.

**Arguments:**
* `assay: Assay` &rarr; The assay, chosen by the user, that was loaded from persistent storage.

## destroy-assay
Fired after the user chose to delete a specific assay from persistent storage.

**Arguments:**
* `assay: Assay` &rarr; The assay that should be removed from persistent storage (and all other locations were it's being used).