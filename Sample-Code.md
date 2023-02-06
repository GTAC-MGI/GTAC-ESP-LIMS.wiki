# analysis.py

```
from esp.models.analysis import LimsAnalysis
from esp.models import WorkflowChain, ExperimentChain

def main():
 parser = argparse.ArgumentParser()
 parser.add_argument("--protocol", required=True)
 parser.add_argument("--sample_col", required=True)
 target_chain = "Some Chain"

 # LimsAnalysis is a special class that can grab the current
 # worksheet from which the pipeline was called.
 worksheet = LimsAnalysis.current().sample_sheet

 # Protocols are represented as dataframes that we can manipulate
 protocol = worksheet.protocol(args.protocol)

 # Grab our results file and parse it into a dataframe
 data = json.loads(protocol[args.sample_col][0])
 
 # Or one could just look at the samples.  This creates a list of Sample objects.
 samples = protocol.samples 

 # The samples would then be added to a new experiment in that required workflow chain
 chain_def = WorkflowChain(target_chain)
if not chain_def.exists():
    raise ValueError("Exact match for chain lookup required.  Searched for '{}', and did not find a match.".format(target_chain))

 # At this point you need to decide if you want to start with a non-default starting node
     # This works with ExperimentChain.create()
    # payload = {
    #     "name": wci_name,
    #     "chain": chain_def.uuid,
    #     "project": project_uuid,
    #     "start_member_uuid": target_member.uuid,
    #     "samples": samples,
    #     "workflow_instance": {"name": wfi_name}
    # }
    # this works for esp.base.SESSION.post("/api/workflow_chain_instances", json=chain_instance_payload)
    payload = {
        "name": wci_name,
        "workflow_chain_uuid": chain_def.uuid,
        "project_uuid": project_uuid,
        "start_member_uuid": target_member.uuid,
        "workflow_instance": {"name": wfi_name, "sample_uuids": samples}
    }
```

---

# applet.vue

```
<style>
    html, body {
      height: auto;
      width: auto;
    }
    .button {
        height: 30px;
        max-height: 30px;
        color: #ffffff;
        border-color: #0e76ba;
        background-color: #0e76ba;
        border-radius: 2px;
        margin-top: 20px;
        margin-right: 5px;
    }
    .controls {
        /* display: flex;
        flex-direction: row; */
        margin-top: 20px;
        margin-bottom: 20px;
      }
    input {
        height: 28px;
        padding: 0 8px;
        font-size: 13px;
    }
    table,td {
        border: none !important;
    }
    #counter {
        display: none;
        padding-top: 25px;
        margin-right: 15px;
    }
    .flex-container {
        display: flex;
    }
    .spacer{
        flex-grow: 2;
    }

</style>

<div class="controls">
    <div class="flex-container">
        <div>
            <table>
                <tbody>
                    <tr>
                        <td>
                            <label for="vm_bar">VisionMate Tube Barcode (bottom)</label>
                        </td>
                        <td>
                            <input class="to_disable" type="text" id="vm_bar" autocomplete="off">
                        </td>  <!--- qr barcode icon-->
                    </tr>
                    <tr>
                        <td>
                            <label for="ext_bar">External Barcode (side)</label>
                        </td>
                        <td>
                            <input class="to_disable" type="text" id="ext_bar" autocomplete="off">
                        </td> <!-- - 1d barcode icon -->
                    </tr>
                </tbody>
            </table>
        </div>
        <div class="spacer"></div><div class="spacer"></div>
        <div>
            <table>
                <tbody>
                    <tr>
                        <td>
                            <label for="exp_name">Rack ID</label>
                        </td>
                        <td>
                            <input class="to_disable" id="exp_name" type="text">
                        </td>
                    </tr>
                </tbody>
            </table>
        </div>
    </div>
    
    
    <div class="flex-container">
        <!-- <div class="left-buttons"> -->
            <button id="delete-btn" class="button" onclick="deleteSelectedTubes()">Delete Selected Tubes</button>
            <button id="rescan-btn" class="button" onclick="rescanSelectedTube()">Re-scan Selected Tube</button>
            <div class="spacer"></div>
        <!-- </div> -->
        <!-- <div class="right-buttons"> -->
            <a id="lims-link" href="/#/lims" style="display: none; margin-top: 6px; padding-top: 20px; margin-right: 10px;">Review in LIMS</a>
            <div id="counter"></div>
            <button id="add-to-workflow" class="button to_disable" onclick="submitTubes()">Add To Workflow</button>
        <!-- </div> -->
    </div>
    
</div>

<div class="washu-table ag-theme-balham" style="height: 300px;"></div>
<script src="/static/js/ag-grid-enterprise.min.js"></script>
<script>

    var DEBUG = true;
    // var UUID = window.top.location.href.match(/details\/(.+)\/view/)[1];
    var GRID_OPTIONS = {
        defaultColDef: {
            sortable: true,
            width: 200,
            // filter: 'agTextColumnFilter',
        },
        // enableSorting: true,
        enableColResize: true,
        enableFilter: true,
        rowDragManaged: true,
        // statusBar: {
        //     statusPanels: [
        //         { statusPanel: 'agTotalRowCountComponent', align: 'left' },
        //     ],
        // },
        // enableStatusBar: true
    };

    var cache = {};
    var callbacks = {};
    var constants = {}
    // constants

    constants["MAX_TUBES"] = 48
    constants["bad_icon"] = "❌  "
    constants["good_icon"] = "✅  "
    constants["warn_icon"] = "⚠️  "
    constants["invalid_color"] = "#f9083a7a"
    constants["warning_color"] = "#ffbf00bd"
    constants["possible"] = 'ABCDEFGHJKMNPQRSTUVWXYZ0123456789';
    constants["maxIdLength"] = 12;
    constants["minIdLength"] = 12;
    //     constants["idPrefix"] = ['NA', 'WUC','WUR'];
    constants["idPrefix"] = ['NA'];
    // constants["idPrefixLen"] = 3;
    constants["idPrefixLen"] = 2;
    constants["leadingZerosUpToThisLength"] = 9;
    constants["startingId"] = 1;
    constants["incrementBy"] = 7;
    constants["VALIDATION_STATUS_MAP"] = {
        'ok': `${constants.good_icon}`,
        'checkLetter': `${constants.bad_icon}  Check Letter mismatch! Possible malformed barcode. Rescan.`,
        'length': `${constants.bad_icon}  Barcode must be ${constants.maxIdLength} characters long.`,
        'prefix': `${constants.bad_icon}  Barcode must begin with ${constants.idPrefix.join(' or ')}.`,
        'chars': `${constants.bad_icon}  Barcode must have only numeric characters after the prefix!`
    }

    const reportAppRequest = async (method, endpoint, body = {}) => {
        return new Promise((resolve, reject) => {
            ReportApp.utils[method](
                endpoint,
                body,
                response => resolve(response),
                error => {
                    ReportApp.utils.stopSpinner();
                    window.reportInteractionApi.toast({
                        status: "error",
                        title: "Error getting data from ESP ",
                        description: "Error getting Entity data. Please contact your administrator.",
                    });
                    reject(error);
                }
            );
        });
    };

    /* 
        Cross-component helper functions
     */

    function debounce(func, delay) {
        var debounceTimer;
        return function () {
            var context = this;
            var args = arguments;
            clearTimeout(debounceTimer);
            debounceTimer = setTimeout(function () { func.apply(context, args) }, delay);
        }
    }

    function renderEntityTable(selector, data) {

        function formatField(field) {
            return field.toLowerCase().replace(/[^0-9a-zA-Z]+/g, '');
        }

        // column definitions
        var columnDefs = [
            // {
            //     headerName: 'ID',
            //     field: 'id',
            //     // filter: false,
            //     sort: false,
            //     cellRenderer: function (params) {
            //         return '<a href="/#/entities/details/' + params.value.uuid + '/view" target="_blank" rel="noopener">' + params.value.name + '</a>';
            //     },
            //     filterValueGetter: function(params) {
            //         return params.data.id.name
            //     },
            // },
            {
                headerName: 'Checked in?',
                field: 'checked_in',
                headerCheckboxSelection: true,
                checkboxSelection: true,
                width: 142,
                rowDrag: true,
                // filter: false,
            },
            {
                headerName: 'ESP UUID',
                field: 'uuid',
                hide: true
                // filter: false,
            },
            {
                headerName: 'ESP ID',
                field: 'esp_id',
                // hide: true
                // filter: false,
            },
            {
                headerName: 'VisionMate Barcode',
                field: 'vm_bar',
                cellStyle: function (params){
                    let vm_vals = []
                    if (params.data.validation_status.includes(constants.bad_icon)){
                        return { "backgroundColor": constants.invalid_color }
                    }
                    if (cache.rows) {
                        vm_vals = cache.rows.filter(x=>x.vm_bar==params.value)
                    }
                    if (params.data['vm_bar'] == params.data['ext_bar'] || vm_vals.length > 1){
                        return {"backgroundColor": constants.warning_color}
                        // return {"backgroundColor":"#f9083a7a"}
                    }
                }
                // filter: false,
            },
            {
                headerName: 'External Barcode',
                hide: false,
                field: 'ext_bar',
                cellStyle: function (params) {
                    let ext_vals = []
                    if (params.data.validation_status.includes(constants.bad_icon)) {
                        return { "backgroundColor": constants.invalid_color }
                    }
                    if (cache.rows) {
                        ext_vals = cache.rows.filter(x => x.ext_bar == params.value)
                    }
                    if (params.data['vm_bar'] == params.data['ext_bar'] || ext_vals.length > 1) {
                        return { "backgroundColor": constants.warning_color }
                        // return { "backgroundColor": "#f9083a7a" }
                    }
                }
                // filter: false,
            },
            {
                headerName: "Barcode Valid?",
                field: 'validation_status',
                width: 400,
                cellStyle: function (params) {
                    let vm_vals = []
                    if (params.value.includes(constants.bad_icon)) {
                        return { "backgroundColor": constants.invalid_color }
                    }
                }
                // valueGetter: function(params){
                //     return validation(params.data)
                // }
            },
            //  TODO check if sample has been reported on already
            // {
            //     headerName: "Reported?",
            //     field: 'report_status',
            //     width: 120,
                
            // }

        ];

        // columnDefs.unshift({
        //     headerName: "",
            
        //     editable: false,
        //     width: 40,
        // },
        // )
        // row definitions;
        var rowData = [];
        
        // set up grid options
        gridOptions = Object.assign({
            columnDefs: columnDefs,
            rowData: rowData,
            rowSelection: "multiple"
        }, GRID_OPTIONS);

        // create the grid passing in the div to use together with the columns & data we want to use
        ReportApp.utils.makeGrid(selector, gridOptions)
    }

    async function updateTable(barcodes){
        let rows = cache.rows || []
        // let vm_bar = $("#vm_bar").val()
        // let ext_bar = $("#ext_bar").val()
        
        if (barcodes) {
            const seen_vm_bars = rows.map(x=>x.vm_bar)
            if (seen_vm_bars.includes(barcodes.vm_bar)){
                window.reportInteractionApi.router.$toast({
                    status: "info",
                    title: "Duplicate Sample",
                    description: "This sample has already been scanned and will not be added to the table.",
                });
                return 
            }
            const sam_data = await reportAppRequest("get", `api/samples?barcode="${barcodes.vm_bar}"`)
            barcodes["validation_status"] = validation(barcodes)
            // debugger
            if (sam_data.length){
                barcodes['uuid'] = sam_data[0].uuid
                barcodes['checked_in'] = constants.good_icon
                barcodes['esp_id'] = sam_data[0].name
            } else {
                barcodes['checked_in'] = constants.bad_icon
            }
            rows.unshift(barcodes)
        }
        gridOptions.api.setRowData(rows)
        gridOptions.rowData = rows
        cache.rows = rows

        // update counter
        $("#counter").show()
        if (rows.length > constants.MAX_TUBES){
            $("#counter").text(`${constants.warn_icon}   ${rows.length} Tube${rows.length == 1 ? '' : 's'}`)
            // $("#counter").css("background-color",constants.warning_color)  // looks bad
        } else {
            $("#counter").text(`${rows.length} Tube${rows.length == 1 ? '' : 's'}`)
            $('.to_disable').prop('disabled', false);
        }
    }

    function changeBarcodes(ev) {
        let vm_bar = ev.data.barcode=="vm_bar" ? this.value : $("#vm_bar").val()
        let ext_bar = ev.data.barcode!="vm_bar" ? this.value : $("#ext_bar").val()
        if (vm_bar && ext_bar){
            // update the table and clear the fields, then reset the focus

            updateTable({vm_bar: vm_bar, ext_bar: ext_bar})
            $("#vm_bar").val("")
            $("#vm_bar").focus()
            $("#ext_bar").val("")
            // if (vm_bar == ext_bar) {
            //     window.reportInteractionApi.router.$toast({
            //         status: "info",
            //         title: "Barcode scanned twice!",
            //         description: "The same barcode has been scanned for the 'VisionMate Barcode' and 'External Barcode' fields!",
            //     });
            // }

        } else if (vm_bar && !ext_bar){
            $("#ext_bar").focus()
        } else if (ext_bar && !vm_bar){
            $("#vm_bar").focus()
        }

    }

    // debounce()

    function pipeSuccess(){
        $("#lims-link").show()
        $("#worksheet").val("")
        $("#project").val("")
        $('.to_disable').prop('disabled', false);
        cache.rows = []
        updateTable()
    }

    function poll_pipeline(uuid) {
        $.ajax({
            url: "/api/pipeline_instances/" + uuid,
            dataType: "json",
        }).done(function (data) {
            if (data.state == "failed") {
                window.reportInteractionApi.router.$toast({
                    status: "error",
                    title: "Error",
                    description: "Pipeline Failed",
                });
                ReportApp.utils.stopSpinner();
            } else if (data.state == "done") {
                ReportApp.utils.stopSpinner();
                window.reportInteractionApi.router.$toast({
                    status: "success",
                    title: "Success",
                    description: "Tube(s) Submitted",
                });
                pipeSuccess()
            } else {
                setTimeout(function () {
                    poll_pipeline(uuid);
                }, 1000);
            }
        });
    }

    function deleteSelectedTubes(){
        let toDelete = gridOptions.api.getSelectedNodes().map(x=>parseInt(x.id))
        let cur_rows = cache.rows

        new_rows = cur_rows.filter((x, i) => !toDelete.includes(i))
        cache.rows = new_rows

        updateTable()

    }

    function rescanSelectedTube(){
        let selected = gridOptions.api.getSelectedNodes()
        let toDelete = selected.map(x=>parseInt(x.id))
        if (toDelete.length > 1){
            window.reportInteractionApi.router.$toast({
                status: "info",
                title: "Single Selection only",
                description: "Only one tube can be re-scanned at a time. Select one tube and try again",
            });
            return 
        }
        $("#vm_bar").val(selected[0].data.vm_bar)
        $("#ext_bar").val(selected[0].data.ext_bar)
        // debugger  //just need to get the data from that row and re-set it in the fields
        let cur_rows = cache.rows

        new_rows = cur_rows.filter((x, i) => !toDelete.includes(i))
        cache.rows = new_rows
        updateTable()

    }

    // Victor Brodsky's function
    function generateCheckCharacter(input) {
        var possible = constants.possible;
        var factor = 2;
        var sum = 0;
        var n = possible.length;
 
        // Starting from the right and working leftwards is easier since 
        // the initial "factor" will always be "2" 
        for (var i = input.length - 1; i >= 0; i--) {
                var codePoint = possible.indexOf(input.charAt(i));
                var addend = factor * codePoint;
 
                // Alternate the "factor" that each "codePoint" is multiplied by
                factor = (factor == 2) ? 1 : 2;
 
                // Sum the digits of the "addend" as expressed in base "n"
                addend = Math.floor(addend / n) + (addend % n);
                sum += addend;
        }
 
        // Calculate the number that must be added to the "sum" 
        // to make it divisible by "n"
        var remainder = sum % n;
        var checkCodePoint = (n - remainder) % n;
 
        return possible.charAt(checkCodePoint);
    }    

    // Victor Brodsky's validation criteria
    function validation(data) {
        // don't need to slice, becase vm_bar doesn't have all of Victor's validation requests
        // const barcode = data['vm_bar'].slice(0,-1)
        const barcode = data['vm_bar']
        const blen = barcode.length
        // let scannedCheckLetter = data['vm_bar'].charAt(blen)
        // let calculatedCheckLetter = generateCheckCharacter(barcode)
        let validatedStatus = []
        // primary check - checkLetter
        // debugger
        // if (scannedCheckLetter != calculatedCheckLetter){
        //     validatedStatus.push('checkLetter')
        // }
            // length
        if (blen < constants.minIdLength || blen > constants.maxIdLength){
            validatedStatus.push('length')
        }
        if (!constants.idPrefix.includes(barcode.substr(0,constants.idPrefixLen)) ){
            validatedStatus.push('prefix')
        }
        if (isNaN(barcode.substr(constants.idPrefixLen))){  // cheap but quick
            validatedStatus.push('chars')
        }
        if (validatedStatus){
            return validatedStatus ? validatedStatus.map(x=>constants.VALIDATION_STATUS_MAP[x]).join(", ") : constants.VALIDATION_STATUS_MAP['ok']
        }

    }

    function submitTubes() {

        // check for MAX TUBES
        // clear table after
        // exp_name with timestamp
        $('.to_disable').prop('disabled', true);
        let exp_name = $("#exp_name").val() || "None"
        let barcode_data = gridOptions.rowData
        if (barcode_data.length == 0){
            window.reportInteractionApi.router.$toast({
                status: "error",
                title: "No barcodes have been scanned!",
                description: "Please scan barcodes to proceed.",
            });
            $('.to_disable').prop('disabled', false);
            return
        } else if (barcode_data.length > constants.MAX_TUBES){
            window.reportInteractionApi.router.$toast({
                status: "error",
                title: "Too many barcodes scanned!",
                description: `Only ${constants.MAX_TUBES} barcodes can be submitted at a time. Please remove some scans.`,
            });
            $('.to_disable').prop('disabled', false);
            return
        }
        // debugger
        let uuids = []
        let seen_vm_barcodes = []
        let unlinked_samples = []
        for (bd of barcode_data){
            let vm_bar = bd.vm_bar
            let ext_bar = bd.ext_bar
            // relax duplicate vm and ext bar check
            // if (vm_bar == ext_bar) {
            //     window.reportInteractionApi.router.$toast({
            //         status: "warning",
            //         title: "Duplicate barcodes!",
            //         description: `Certain samples specify the same barcode for the VisionMate and External Barcodes. Please revise so each sample has two unique barcodes.`,
            //     });
            //     $('#add-to-workflow').prop('disabled', false);
            //     return 
            // }
            if (seen_vm_barcodes.includes(bd.vm_bar)){
                window.reportInteractionApi.router.$toast({
                    status: "error",
                    title: "Duplicate samples!",
                    description: `Multiple samples with barcode ${bd.vm_bar} appear in this table. Please revise so each sample appears once.`,
                });
                $('.to_disable').prop('disabled', false);
                return 
            }
            seen_vm_barcodes.push(bd.vm_bar)
            if (bd.uuid) {
                uuids.push(bd.uuid)
            } else {
                unlinked_samples.push(bd.vm_bar)
            }
        }
        if (unlinked_samples.length) {
            window.reportInteractionApi.router.$toast({
                status: "error",
                title: "Sample(s) not found!",
                description: `Sample(s) "${unlinked_samples.join('", "')}" have not been imported into ESP. Please double check that the sample barcodes have been imported from CoPath.`,
            });
            $('.to_disable').prop('disabled', false);
            return
        }
        
        ReportApp.utils.startSpinner();
        ReportApp.utils.get(
            '/api/pipelines?tags=["esp:barcodes_submit"]',
            {},
            function (pipeline) {
                var reqData = new FormData();
                var pipeline_uuid = pipeline[0].uuid;
                ReportApp.utils.post(
                    "/api/pipeline_instances",
                    {
                        pipeline: pipeline_uuid,
                        instances: true,
                        // env: { barcode_data: JSON.stringify(barcode_data) },
                        env: { rack_id: exp_name, barcode_data: JSON.stringify(uuids) },
                    },
                    function (response) {
                        poll_pipeline(response[0].uuid);
                    },
                    function (error) {
                        ReportApp.utils.stopSpinner();
                        window.reportInteractionApi.router.$toast({
                            status: "error",
                            title: "Error Submitting Request",
                            description: "Error Submitting Request",
                        });
                        $('#add-to-workflow').prop('disabled', false);
                    }
                );
            },
            function (err) {
                console.error(err);
                ReportApp.utils.stopSpinner();
                window.reportInteractionApi.router.$toast({
                    status: "error",
                    title: "Error",
                    description: "Could not fetch Submission pipeline",
                });
                $('.to_disable').prop('disabled', false);
            }
        );
    }

    async function renderTypeTable(selector) {
        // console.log(type);
        renderEntityTable(selector, []);
    }

    $(document).ready(function () {
        // How long to wait (ms) after the scanner's last char input before submitting the read
        // too long -> user might scan twice on the same input
        // too short -> scanner hiccups will truncate scan values (very unlikely)
        const SCAN_DELAY = 250;  
        renderTypeTable(".washu-table");
        $("#vm_bar").on("input", {barcode: "vm_bar"}, debounce(changeBarcodes, SCAN_DELAY))
        $("#ext_bar").on("input", { barcode: "ext_bar" }, debounce(changeBarcodes, SCAN_DELAY))
        $("#vm_bar").focus()
        //ReportApp.utils.startSpinner()
    });

</script>
```

---

# custom-entity.html

```
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/GTAC-MGI/css-layout-utils@main/layout.css">
<div id="lib-pool-view" class="mx-8 my-4">
  <section class="cn">
    <h4>{{ entity.name }} Libraries</h4>
    <div id="main-grid" class="ag-theme-balham"></div>
  </section>
</div>
<style>
  #main-grid { height: 70vh; }
</style>

<script>
  const app = new Vue({
    el: '#lib-pool-view',
    data: function() {
      return { entity: entity, gridOptions: {} };
    },
    created: function() {},
    mounted: function() {
      appsApi.$http.get(`/api/samples/${this.entity.uuid}/parents`).then(res => {
        const uuids = [];
        res.data.parents.parents.forEach(p => {
          uuids.push('"' + p[0].uuid + '"');
        });
        appsApi.$http.get(`/api/samples?uuids=[${uuids.join()}]`).then(res => {
          class LinkRenderer {
              init(params) {
                this.eGui = document.createElement('a');
                this.eGui.href = `#/samples/details/${params.value}/data`;
                this.eGui.innerHTML = params.value;
              }
              getGui() {
                return this.eGui;
              }
              refresh(params) {
                return false;
              }
            }
          let column_defs = [
            { field: "Library Name", sortable: true, filter: true },
            { field: "UUID", cellRenderer: LinkRenderer },
            { field: "Assessed Molartiy (nM)", sortable: true, filter: true },
            { field: "Remaining Volume (µl)", sortable: true, filter: true },
            { field: "2D Barcode" },
            { field: "Requested Amount of Flow Cell" },
            { field: "i7 Index Sequence" },
            { field: "i5 Index Sequence" },
            { field: "Average Library Size (bp)" },
            { field: "Drop Off Date", sortable: true, filter: true }
          ];
          let row_data = [];
          res.data.forEach(l => {
          	row_data.push({
                "Library Name": l.name, 
              	"UUID": l.uuid,
                "Assessed Molartiy (nM)": l.resource_vals.find(el => el.name === "Assessed Molarity (nM)").value,
                "Remaining Volume (µl)": l.resource_vals.find(el => el.name === "Remaining Volume (µl)").value,
                "2D Barcode": l.resource_vals.find(el => el.name === "2D Barcode").value,
                "Requested Amount of Flow Cell": l.resource_vals.find(el => el.name === "Requested Amount of Flow Cell").value,
                "i7 Index Sequence": l.resource_vals.find(el => el.name === "i7 Index Sequence").value,
                "i5 Index Sequence": l.resource_vals.find(el => el.name === "i5 Index Sequence").value,
                "Average Library Size (bp)": l.resource_vals.find(el => el.name === "Average Library Size (bp)").value,
                "Drop Off Date": l.resource_vals.find(el => el.name === "Drop Off Date").value,  
            });  
          });
          this.gridOptions.columnDefs = column_defs;
          this.gridOptions.rowData = row_data;
          new agGrid.Grid(document.querySelector('#main-grid'), {...this.gridOptions, debug: true });
        });        
      });       
    }
  })
</script>
```

