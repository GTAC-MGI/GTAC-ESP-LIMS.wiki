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


## Utility Classes in Base.css

```
.required-cell {
    background-color: rgba(212, 64, 60, .15) !important
}

.read-only {
    background-color: #f8f8f8
}

.full-height,
.full-width {
    display: flex;
    flex-direction: column;
    flex: 1;
    height: 100%
}

table.data-table {
    width: 100%;
    background-color: #fff;
    border-collapse: collapse;
    color: #232323
}

table.data-table a {
    color: #1e84c7;
    text-decoration: none;
    font-weight: 600
}

table.data-table thead {
    background-color: #f8f8f8;
    border-bottom: 1px solid #d8d8d8;
    width: 100%
}

table.data-table thead th {
    font-weight: 400;
    text-align: left;
    padding: 4px 8px;
    cursor: default
}

table.data-table tr:hover {
    background-color: rgba(14, 118, 186, .08)
}

table.data-table td {
    padding: 6px;
    cursor: default
}

.tags-wrapper .vue-input-tag-wrapper {
    border: 1px solid #979797;
    border-radius: 2px
}

.tags-wrapper .vue-input-tag-wrapper .input-tag {
    border-radius: 2px;
    background-color: #eee;
    border: 1px solid #c3c3c3;
    margin-bottom: 4px;
    margin-top: 0;
    padding: 4px 8px;
    font-size: 12px;
    font-weight: 600;
    font-style: normal;
    font-stretch: normal;
    line-height: normal;
    letter-spacing: normal;
    text-align: left;
    color: #676767
}

.tags-wrapper .vue-input-tag-wrapper .remove {
    display: none
}

.tags-wrapper .vue-input-tag-wrapper input {
    padding-left: 4px
}

.tag {
    margin-right: 4px;
    border-radius: 2px;
    background-color: #eee;
    border: 1px solid #c3c3c3;
    margin-bottom: 4px;
    margin-top: 0;
    padding: 2px 6px;
    font-size: 12px;
    font-weight: 600;
    font-style: normal;
    font-stretch: normal;
    line-height: normal;
    letter-spacing: normal;
    text-align: left;
    color: #676767
}

.link {
    color: #0e76ba
}

.link:hover {
    text-decoration: underline
}

.row-failed {
    opacity: .5;
    background: repeating-linear-gradient(45deg, #fff, #fff 10px, #ffd0d0 0, #ffd0d0 20px)
}

input.error,
select.error,
textarea.error {
    border: 1px solid #bf231f;
    background-color: rgba(191, 35, 31, .05)
}

input[type=checkbox] {
    display: inline-block;
    width: auto
}

.form-field {
    display: flex;
    align-items: center;
    margin-bottom: 10px
}

.form-field label {
    width: 100px;
    display: block
}

.form-field label.required:before {
    content: "* ";
    color: red
}

.text-bold {
    font-weight: 700 !important
}

.text-normal {
    font-weight: 400 !important
}

.text-primary {
    color: #0e76ba !important
}

.text-error {
    color: #bf231f !important
}

.text-success {
    color: #10a073 !important
}

.align-left {
    text-align: left !important
}

.align-right {
    text-align: right !important
}

.align-center {
    text-align: center !important
}

.background-error {
    background-color: rgba(191, 35, 31, .08) !important
}

.background-success {
    background-color: rgba(16, 160, 115, .08) !important
}

.opacity-50 {
    opacity: .5 !important
}

.ml5 {
    margin-left: 5px
}

.ml10 {
    margin-left: 10px
}

.ml20 {
    margin-left: 20px
}

.mr5 {
    margin-right: 5px
}

.mr10 {
    margin-right: 10px
}

.mr20 {
    margin-right: 20px
}

.mt10 {
    margin-top: 10px
}

.mt30 {
    margin-top: 30px
}

.mb-10 {
    margin-bottom: 10px
}

.p5 {
    padding: 5px
}

.p10 {
    padding: 10px
}

.p20 {
    padding: 20px
}

.noselect {
    -webkit-touch-callout: none;
    -webkit-user-select: none;
    -khtml-user-select: none;
    -moz-user-select: none;
    -ms-user-select: none;
    user-select: none
}

.clickable {
    cursor: pointer
}

.scrollable {
    overflow: scroll
}
```
