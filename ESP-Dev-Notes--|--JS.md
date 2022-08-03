## Javascript Development

The user interface supports the following extensions: invokables.js, renderers.js, and fas-overrides.js, in descending order of usage likelihood.

ESP/Lab7_ESP/current/lib/www/static/js/invokable.js - use to add functions for onRender() and onChange() event handlers. prefer this to inline.
Loaded in LIMS, Reports, and Applet apps. Therefore, any functions, objects, or variables placed in this file are available to protocol event handlers (onrender, onchange) as well as to reports and applets. Other than loading symbols from this file, ESP does not do anything special with this file.

ESP/Lab7_ESP/current/lib/www/static/js/renderers.js - adds custom column renders
Loaded by the LIMS app. Unlike invokables.js, ESP will examine renderers.js for specific symbols and process them if found.

fas-overrides.js is a file loaded in global scope on every page. As with api_callback on the server-side, this file should only be used in circumstances where other techniques fail to adequately address user-needs and the functionality required is so specific to a single use-case that others would not benefit from the functionality as a more general feature.

js api obj/wrapper to make calls to python api (put, post, get, etc see online docs), run pipelines, manipulate sheet data

Reports are very similar to Applets, just in a different part of the UI (intent is read-only reports vs user-action driven applets). Both have access to base.css and general-reports.css. base.css has utility classes! See curation_utility.html for reference.

--

After updating invokables.js, you need to run:
```
make clientext
```
and do a hard refresh in your browser.

--

#### Passing worksheet values to JS

Use hidden fields populated with default values using the LIMS expression API to pass values along to onChange / onRender js functions. use something like:

`{{ chain_info() }}`

See: https://l7informatics.zendesk.com/hc/en-us/requests/1367

#### Javascript Libraries

`src=/static/js/lib.js`

- ReportApp
- vue 2.6.10 (implicitly included)
- ag-grid-enterprise.min.js
- d3.v2.js
- Sortable.min.js
- popper.min.js
- moment.min.js
- moment-timezone-data.js
- moment-timezone.min.js
- pikaday-1.3.2.js
- dragula-3-7-2.js
- dragula.min.js
- papaparse-4.1.2.min.js
- pdfjsWorker.ad4dcdd9.js
- underscore-1.6.min.js
- vuejs-datepicker.min.js
- vue-multiselect.min.js
- vue-treeselect.umd.min.js
- v-calendar.umd.min.js

Spin library:
https://spin.js.org/
ReportApp.utils.startSpinner and stopSpinner
```
let spinner = new Spinner({"top": "25%"}).spin(clearBtn)
spinner.el.classList.add("btn-spinner")
```

```
~/Lab7_ESP/current/lib/www/static/css/blueprint$ ll
total 36
drwxr-xr-x 4 vagrant vagrant  4096 Sep 27 17:10 ./
drwxr-xr-x 6 vagrant vagrant  4096 Sep 27 17:24 ../
-rw-r--r-- 1 vagrant vagrant  1936 Sep 27 17:10 ie.css
drwxr-xr-x 6 vagrant vagrant  4096 Sep 27 17:10 plugins/
-rw-r--r-- 1 vagrant vagrant  1284 Sep 27 17:10 print.css
-rw-r--r-- 1 vagrant vagrant 12225 Sep 27 17:10 screen.css
drwxr-xr-x 2 vagrant vagrant  4096 Sep 27 17:10 src/
```

font-family: Open Sans,sans-serif; font-size: 14px;

---

#### Client-side JS API methods / properties

- activeModal()
- addChainButton(e, t)
- addPrintGridButton(e, t, n, r, a, s, o)
- addProtocolButton(e)
- addProtocolLink(e)
- alias(e)
- allSamplesComplete()
- anySamplesComplete()
- checkRequiredFields()
- checkResponseStatus(e)
- destroyModal()
- evalExpression(e, t, n)
- experimentUuidAt(e)
- experimentUuids()
- getColumn(e)
- getColumnDef(e)
- getColumnIndex(e)
- getColumnName(e)
- getDataAt(e, t, n)
- getDropdownSource(e, t)
- getFromESP(e, t, n)
- getProtocolName()
- getRowCount()
- getRowData(e)
- getSampleCount()
- getSampleSheetName()
- getSampleSheetUuid()
- getSampleUuidAt(e)
- getSampleUuids()
- getSelectedSamples()
- getWorkflowName()
- gridOptions: {…}
- hideColumns(e)
- hideColumnsTransposed(e)
- isProtocolDirty()
- isProtocolFirst()
- isProtocolGrouped()
- isProtocolLast()
- isProtocolTransposed()
- makeForm(e)
- modal: null
- pollPipelineInstances(e, t, n)
- postToESP(e, t, n, r)
- putToESP(e, t, n, r)
- redraw()
- refetchTab()
- responseToJson(e)
- runPipeline(e, t, n)
- sampleSheetName: "RNA QC WS testing DEC 17"
- sampleSheetUuid: "3478ae46-da4a-4e4b-94e6-1c95cfd65945"
- saveSheet(e)
- setCellStyle(e, t, n)
- setDataAt(e, t, n)
- setDropdownSource(e, t, n)
- setFocus(e, t)
- showColumns(e)
- showColumnsTransposed(e)
- showModal(e, t, n)
- showNotification(e, t, n)
- switchTab(e)
- test()

invokables.js has access to Underscore.js

---

## Applets

L7: You can also add your own static files inside extensions/client.
Just know that any static files won't be accessible for editing for anyone using Builders -> Applets (since you are linking/loading CSS/JS rather than doing it in the main file)
I usually keep all my custom applet code html/cs/js in the same file unless it is a public library I want to load.

Normally we will create an applets (and/or reports folder) under content.
In there we can add the Applet and/or Report yml.

applets.yml
```
- Scanning:
    desc: |+
        Scanning interface
    contents: ${CWD}/scanning_applet.html
    report_type: applet
    tags:
        - esp:applet
- Sampling:
    desc: |+
        Applet used to periodically sample plants for analysis
        by creating an experiment & sample sheet for processing
        a cherry-picked group of samples into plates.
    contents: ${CWD}/sampling_app.html
    report_type: applet
    tags:
        - esp:applet
```
contents:
key defines where to find the html file that houses your HTML/CSS/JS
Then you add a seed in roles/seed/content.yaml

---

## Training Notes

- you can use custom cell renderers in ag-grid - addCustomRender in Builder UI, or use api.gridOptions in onRender or onChange
- applets and reports are functionally the same, the only difference is their location
- applets can be shown / hidden in menus in IAM
- applets use ReportApp.utils model
- can get API key from user settings to use with a REST client, or use user/pwd in auth settings
- applet dev - /content/applets/my-applet.yml -> points to html file, store js files in /static/js/

### Customizing protocols with JS
- you can use api.runPipeline() to run a pipeline script without having a button and have the user run it manually
- ESP uses web workers
