# Javascript Development

invokable.js - use to add functions for onRender() and onChange() event handlers. prefer this to inline. Loaded in LIMS, Reports, and Applet apps. Therefore, any functions, objects, or variables placed in this file are available to protocol event handlers (onrender, onchange) as well as to reports and applets. Other than loading symbols from this file, ESP does not do anything special with this file.

Reports are very similar to Applets, just in a different part of the UI (intent is read-only reports vs user-action driven applets). Both have access to base.css and general-reports.css. base.css has utility classes! See curation_utility.html for reference.

---

After updating invokables.js, you need to run:
```
make clientext
```
and do a hard refresh in your browser.

---

## Passing worksheet values to JS

Use hidden fields populated with default values using the LIMS expression API to pass values along to onChange / onRender js functions. use something like:

`{{ chain_info() }}`

See: https://l7informatics.zendesk.com/hc/en-us/requests/1367


---


## Getting Sample, Worksheet, and Workflow Instance data from the API

- use `fetch()` for more control over hitting up the API rather than L7's JS functions
- it's best to use `/api/workflow_intance/uuid` as it has both worksheet (step instances) and resource val (sample) data - rather than querying each sample individually (though you still need to get the workflow instance uuid from `api/sample_sheets/${api.sampleSheetUuid}`)
- query for multiple samples and sheets: 
  - `/api/samples?names=["ESP000001","ESP000002"]`
  - `/api/samples?uuids=["uuid1","uuid2","uuid3"]`
  - `/api/samples?name.like="ESP00"`
  - `/api/sample_sheets?name="Blood Banking 1"`
  - `/api/sample_sheets?name.like="Blood"`
  - `/api/sample_sheets?name.like="Blood"&params=["uuid"]` #returns only uuid
  - `/api/sample_sheets?name.like="Blood"&ingore_deleted=true`
  - `/api/sample_sheets?tag="manual"`
- query no more than ~150 batches at a time!

```
const options = {
  method: 'GET',
  headers: {
    'Content-Type': 'application/json',
    Accept: 'application/json',
    Authorization: 'Bearer API_KEY_HERE'
  },
  body: 'false'
};

fetch('https://gtac-mgi-lims.wustl.edu/api/samples/1314592b-d6b7-4936-ac45-ef4ab2795f80', options)
  .then(response => response.json())
  .then(response => console.log(response))
  .catch(err => console.error(err));  
```


---


## Libraries Available for Dashboard Reports & Applets

- /static/js/modules/ag-grid/ag-grid.min.css
- /static/js/modules/ag-grid/ag-theme-balham.min.css
- /report/static/css/general-reports.css
- /static/js/modules/l7-common/base.css
- /static/js/spin.js
- /static/js/jquery.spin.js
- /static/js/d3.v2.js
- /static/js/fas-content.js
- /static/js/invokables.js
- /static/js/renderers.js
- /static/js/modules/vue/vue.min.js
- /static/js/modules/ag-grid/ag-grid-enterprise.min.js
- /static/js/modules/ag-grid/ag-grid-vue.umd.min.js
- /static/js/modules/l7-common/l7_common_ui.min.js

Spin library:
https://spin.js.org/
ReportApp.utils.startSpinner and stopSpinner
```
const spinner = new Spinner({"top": "25%"}).spin(clearBtn);
spinner.el.classList.add("btn-spinner");
```

---


## Invokables Misc

invokables.js has access to:
- lodash
- flatpicker (for date manipulation)
- tippy.js

interesting api methods not documented:
- getSelectedSamples()
- getSelectedCells()
- setEmailNotification()
- getProtocolName()
- getWorkflowName()
- checkRequiredFields()

Toast examples:

`appsApi.$toast({title: 'Error', description:'An error occured!', status: 'error'})`

`appsApi.$toast({title: 'Success', description: 'Successful execution!', status: 'success'})`

---

### Customizing protocols with JS

- you can use api.runPipeline() to run a pipeline script without having a button and have the user run it manually



