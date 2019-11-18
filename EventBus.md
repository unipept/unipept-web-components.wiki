The Unipept Web Components provide an EventBus that can be used to subscribe to application-wide events (e.g. the creation of dataset, switching to analysis-mode, etc). All available events and their arguments are listed here:

* `activate-dataset`: Fired when the user selects a new dataset to be the active one (the one that's currently being summarised by visualisations).
    * `dataset: PeptideContainer`: The dataset that should be activated.
* `delete-dataset`: Fired when the user removes a dataset that's locally stored in the browser.
    * `dataset: PeptideContainer`: The dataset that's removed from local (or session) storage.
* `deselect-dataset`: Fired when the user removes a dataset from his selection.
    * `dataset: PeptideContainer`: The dataset that was deselected.
* `select-dataset`: Fired when the user adds a dataset to his selection.
    * `dataset: PeptideContainer`: The dataset that was selected.
* `start-analysis`: Fired when the user indicates that he wants to analyse all datasets that he selected.
* `store-dataset`: Fired when a dataset was stored in local or session storage.
    * `dataset: PeptideContainer`: The dataset that was stored in local or session storage.
* `toggle-dataset-selection`: Fired when the user switches between dataset selection modes.
    * `status: boolean`: True when the user is currently picking a dataset for selection, false otherwise.
* `update-search-settings`: Fired when the user changes the current MPA search settings.
    * `searchSettings: MPAConfig`: A new configuration object containing the current search settings.
* `update-selected-datasets`: Update all datasets that were selected by the user.
    * `datasets: PeptideContainer[]`: A list of all datasets that are currently selected by the user.

You can listen to these events by importing the global `EventBus` and using the following method: 
```typescript
EventBus.$on('activate-dataset', (dataset: PeptideContainer) => {
    console.log("A dataset has been selected!");
    console.log(dataset);
});
```
