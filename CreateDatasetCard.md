The `CreateDatasetCard` provides the user with a form for creating a new `Assay`, based on a list of peptides. The user can indicate it's preference to storing this card in persistent storage. Note that this component does not stores or selects assays by itself, it only emits an event with it's intended action.

# Events emitted
## create-assay
Fired after creation of a new assay by the user.

**Arguments**:
* `assay: Assay` &rarr; The assay that was created by the user.

## store-assay
Fired after creation of a new assay by the user, in the event that he also chose to persistently store the assay.

**Arguments**:
* `assay: Assay` &rarr; The assay that was created by the user and that should be persistently stored.