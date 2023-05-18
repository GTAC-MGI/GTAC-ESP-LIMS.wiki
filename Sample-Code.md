# Helpful Links

https://cdn.jsdelivr.net/gh/GTAC-MGI/css-layout-utils@main/layout.css

https://learnvue.co/tutorials/vue-lifecycle-hooks-guide

https://firebase.blog/posts/2019/06/understanding-collection-group-queries

https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises

---

# Lab7 Module

```
@invokable(session="session")
def my_custom_invokable(agent: str, session: Session):
    import lab7.lims.api as lims_api
    # Calculate delta for resoure_vals
    # ...
    # Iterate through every row in every sheet
    sample_sheets = lims_api.query_sample_sheets(
        filters={"name": "My SampleSheet Name"}, return_dict=False, session=session, agent=agent
    ) # Function returns a list of results - return_dict ensures we get a model which is usually more performant
    for sheet_uuid, rows in sample_sheets.items():
        resource_vals = {}
        for sample_uuid, columns in rows.items():
            resource_vals[columns["Error Message"]["uuid"]] = "" # resource_vals = {rval_uuid: rval_value, ...}
         # Update sheet with new values
         lims_api.set_resource_vals_and_update_sheet(
            sheet_uuid, resource_vals, session=session, agent=agent
         )
    return {"status": "Sheet was updated!"}
```

```
@resource_op(("sample_sheet", "update", SampleSheet, _update_sheet_fetch2))
def set_resource_vals_and_update_sheet(sample_sheet, resource_vals, not_applicables=None,
                                       protocol_instance_uuids=None, write_output=False,
                                       evaluate=True, evaluate_incomplete=False,
                                       edit_changes='{}', edit_reason='', session=None, agent=None):
    """
    Set ResourceVal values within the context of a SampleSheet.

    Args:
        sample_sheet : SampleSheet or UUID
        resource_vals : dict
            {resource_val UUID: new value, ...}; ResourceVal values to be set
        not_applicables : dict
            {resource_val UUID: bool, ...}; whether or not ResourceVals have
            been set to "N/A"
        protocol_instance_uuids : list
            DEPRECATED
        write_output : bool
        evaluate : bool (True)
        evaluate_incomplete : bool (False)
        session : SQLAlchemy session
        agent : User
    """
```

---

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

