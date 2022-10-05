## Javascript Development

The user interface supports the following extensions: invokables.js, renderers.js, and fas-overrides.js, in descending order of usage likelihood.

invokable.js - use to add functions for onRender() and onChange() event handlers. prefer this to inline.
Loaded in LIMS, Reports, and Applet apps. Therefore, any functions, objects, or variables placed in this file are available to protocol event handlers (onrender, onchange) as well as to reports and applets. Other than loading symbols from this file, ESP does not do anything special with this file.

renderers.js - adds custom column renders
Loaded by the LIMS app. Unlike invokables.js, ESP will examine renderers.js for specific symbols and process them if found.

fas-overrides.js is a file loaded in global scope on every page. As with api_callback on the server-side, this file should only be used in circumstances where other techniques fail to adequately address user-needs and the functionality required is so specific to a single use-case that others would not benefit from the functionality as a more general feature.

js api obj/wrapper to make calls to python api (put, post, get, etc see online docs), run pipelines, manipulate sheet data

Reports are very similar to Applets, just in a different part of the UI (intent is read-only reports vs user-action driven applets). Both have access to base.css and general-reports.css. base.css has utility classes! See curation_utility.html for reference.

---

After updating invokables.js, you need to run:
```
make clientext
```
and do a hard refresh in your browser.

---

#### Passing worksheet values to JS

Use hidden fields populated with default values using the LIMS expression API to pass values along to onChange / onRender js functions. use something like:

`{{ chain_info() }}`

See: https://l7informatics.zendesk.com/hc/en-us/requests/1367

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

## Misc

invokables.js has access to:
- lodash
- flatpicker (for date manipulation)
- fabric.js - canvas library
- tippy.js

interesting api methods not documented:
- getSelectedSamples()
- getSelectedCells()
- setEmailNotification()
- getProtocolName()
- getWorkflowName()
- checkRequiredFields()

Spin library:
https://spin.js.org/
ReportApp.utils.startSpinner and stopSpinner
```
let spinner = new Spinner({"top": "25%"}).spin(clearBtn);
spinner.el.classList.add("btn-spinner");
```

Toast examples:

`appsApi.$toast({title: 'Error', description:'An error occured!', status: 'error'})`

`appsApi.$toast({title: 'Success', description: 'Successful execution!', status: 'success'})`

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

