# Dev Environment Notes

- `docker-compose up`
- `docker-compose exec server bash`
- `conda activate` / `conda deactivate` or `source ~/data/extensions/client/bin/activate` for bringing up ESP client env, if not brought up by default
- `l7 console` to bring up ipython with the lab7 module enabled - the esp module is not available, however. you must pip install it from within the console!
- install bpython in container: `pip install bpython` - run bpython: `python -m bpython`
- bpython and esp client outside of container: `/usr/local/bin/python3.9 -m bpython`
- ansible playbook: `roles/container.yml`

---

## Running VS Code in Docker Container

1. Start Docker container outside of VS Code as normal
2. Log in to the container and run `make install`
3. Activate the ESP Python environment `source ~/data/extensions/client/bin/activate`
4. Open VS Code
5. From the blue icon in the bottom left or from the command palette, run 'open in container'
6. If VS Code can't find the workspace, choose `opt/l7esp/data/project`
7. (Re-)install the Python VS Code extension inside the container
8. Run the debugger

- https://code.visualstudio.com/docs/remote/containers
- https://code.visualstudio.com/docs/editor/debugging#_launch-configurations

---

## Exporting Content as YAML files

- need to export pipelines, workflows, entities, etc (things built in the Builder UI) as YAML and added to the repo - as well as *custom configurations (JSON)*!
- activate esp environment first: `source ~/data/extensions/client/bin/activate`
- use `esp export --shallow content-type "Content Name"`
- after exporting a new yaml file, need to add a new entry to content.yaml that references the new file.
- if you are exporting on the Prod server, the server has a different password for your `admin@localhost` account, you need to specify it like so: `esp -p MySuperSecretPassword export YourModelType YourModelName`.
- When you are able to reuse a protocol, `esp --port <port> export --shallow` comes in handy for workflows. (Protocols referenced by name only in the workflow. Protocol defined in its own YML.  Will need remember to add a seed for the referenced protocol though otherwise the reference will throw an error if it doesn't exist in your database.)
- `esp dump --help` - can create a file structure for you based on a config file, produces a seed file. good when starting out a new ESP build. example: `esp dump --model protocol` dumps out all protocols.
- Export only with `—shallow` option, except for pipelines - to attach corresponding tasks to
- Be mindful of spacing and indentation when copying and pasting YAML content!
- The export only provides one tab, two spaces, but it requires two tabs, four spaces, when using a '-' to start the name. If you were to just export the item, copy it into a new file, then import that file, it will work as-is.  
- If you add a dash for the name so that it matches other items into a .yml file, you will need to add the extra spaces.

### Models Available for Export

- config
- container_type
- container
- item_type
- item
- vendor
- sample_type
- sample
- task
- pipeline
- protocol
- workflow
- workflow_chain
- applet
- report
- workflowable_class
- user
- role
- workgroup

---

## Importing Individual YAML files

`esp import protocol content/protocols/seq_receive_library_pools_protocol.yml`

---

## Architecture

- Sample Name is the name given to a sample by a collaborator, and is not unique - a dilution or sample can have the same name as their parents.
- Use 'group' column in a sample protocol to do many-to-few (fan in to multiple groups / pools) sample creation, with data-links
- Group samples to run different pipelines (or at least different pipline paramters) in one worksheet - ie for DNA, automated vs manual workflows
- should generally break up worksheets per tech - not a good idea to have multiple techs work in the same worksheet. you can use the project view to see a summary / collection of all samples together in a project

---

## Sample Protocols

- You can only create one entity type per sample protocol!
- Sample protocols must be at the end of a workflow! Will cause an error if they are not.
- Sample protocols cannot be repeated, if something needs to be changed, the workflow needs to be re-started.
- The actual fan-in/fan-out and child sample creation happens in the sample protocol itself - that is why it can't be the 1st protocol in a workflow.  It needs some setup data from a standard protocol to transform parent samples -> child samples.
- For fan-out you will need to specify how many childsamples to make.  Most often, you will have a Standard protocol just before a Sample protocol.  You will link a column specifying the number of children from the Standard protocol to the Sample protocol in a Number Of Children column
- For a fan-in protocol, you will need to specify how to group parents to fan-in to a child sample.
- You can restrict what type of samples are processed in a workflow (that contains a sample protocol) at the workflow level.
- You can access entity / sample values with something like: `{{ entity_value('Volume') }}`
- You can access generational data on parent or grandparent samples with something like: `{{ entity_value('Molarity', generation=-2) }}`

---

## Workflow Chains

- workflow chains are *not* versioned.
- a 'virtual transition' is just moving 'backwards' in the wf chain.
- transitions: 
    - createsample: allows you to create a sample as part of the transition. supports a 1-to-n sample creation. does not support n-to-n transitions. normally don't use this, use a sample protocol instead.
    - identity: same sample that ends a workflow will start the next workflow
    - resubmit: send a sample back, with the relevant entity type by looking back up to the previous generation of entity.
- `{{ is_node_selected() }}` added automatically? no. used when there are more than 1 nodes to move to in the chain. these are part of the expressions api (see LIMS section). you can paste an expression in the worksheet to test it.

## Workflow Chain Transition Strategies

transition:
`{{ is_node_selected() }}`

## 3 standard transition strategies:

- identity: Workflow chain sample transition strategy that directly transitions the passing samples to the next workflow 
- resubmit: Workflow chain sample transition strategy that resubmits the original Samples that are ancestors of the current passing Samples. May be several WorkflowInstances upstream in the WorkflowChainInstance. 
- createsample: Workflow chain sample transition strategy that creates new Samples that are 1-to-1 children of the passing Samples. 

GTAC also has custom 'create_kit_child_samples' strategy

The other transition strategies are custom transitions for your project and are Server extensions (`/extensions/server/transition_strategies.py`) and are decorated with the `@transition_strategy` decorator. There are doc strings for these custom strategies, but there are no additional UI elements for them currently.

You can also do additional actions beyond just filtering the original list of uuids.
For example - this custom transition used for an agriculture lab:

```
@transition_strategy
def tag_sampling_and_stop(uuids, context):
 '''
    Applies esp:sampling tag for lookup in Sampling applet which
    functions as a flexible transition between planting (Flat workflows)
    and Sampling workflows.  No samples will be pushed to backlog
    with this transition, instead the user will be directed to use
    the Sampling applet to automatically plate & create the next Experiment
    as needed.  Sampling can be performed on the same plant multiple times
    and the timing is dependent on plant growth, so a normal identity
    transition is not suitable.
    '''
 import lab7.sample.api as sapi
 import lab7.resource.api as rapi
 ADDED_TAGS = ['esp:sampling']

 samples = sapi.query_samples({'uuids':uuids}, session=context.session, agent=context.agent)
 current_tag_map = {sample["uuid"]:sample["tags"] for sample in samples}
 for uuid in uuids:
 current_tag_map[uuid].extend(ADDED_TAGS)
 current_tag_map[uuid] = list(set(current_tag_map[uuid]))
 rapi.set_resource_tags(uuid, current_tag_map[uuid], context.session, context.agent)
 return []
```

This strategy adds a new tag to the transitioning samples, but then ends the current chain (no samples passed to next node). This was done because sampling of plants is typically done ad hoc (we could sample plants many times, or sample them at different times... it's not the default ESP behavior in which all samples in an experiment chain transition in lockstep).  Samples with the tag "esp:sampling" will appear in a custom "Sampling" applet (JavaScript + HTML + CSS custom frontend). The applet manages how samples get pushed to resume the experiment chain.

---

## Moving Samples to Next Workflow

'Next' column in protocol for `is_node_selected()` transition to automatically see next step can be named:
- next step
- next workflow
- next action

Add picklist column with the default expression:
```
{{ next_node_choices_ht() }}
```

---

## Data & Process Modeling

expressions are evaluated in a worksheet from left to right.

samples / entities require a sample id sequence - a defined id format - to be used. id sequences are defined in the configuration json.

entity class --> entity type --> entity (instance) with a sequence type
example - sample --> nucliec acid --> rna (rna00123)
you could model one entity type to one sequence type, or one entity type to multiple sequence types, like in the example above.
we don't appear to have the option to create new entity classes in our build however. we only have samples. 

a sample protocol can only create one entity type!

---

## Workflows

- in general, split a workflow if there is a handoff of samples between two different users.
- if a process takes more than one day, it's a good idea to split the workflow.
- if you need to repeat a step, it should be its own workflow.
- data link values will override values at the protocol level.
- you cannot start a workflow with a sample protocol.
- workflow - workflow object / concept in ESP that *points* to a workflow definition (this is how versioning works)
- workflow definition - the data behind the workflow, protocols, metadata, etc
- workflow_instance - the actual running workflow with real data
- Pass / fail rules apply before transition strategies in a workflow chain.
- sample set [a, b, c] or [1, 2, 3] in the workflow view is a label, not an indicator of number of samples. be sure to check that it is not reset when editing a protocol via the workflow view.
- sample set 1: parent, 2: children
- in YAML: `sample_group_indices` correspond to the number shown in the UI when viewing the protocols from the Workflow builder.

---

## Workgroups

Referred to as 'labs' in the API
https://l7informatics.zendesk.com/hc/en-us/requests/1372

---

## esp watch

During development, it's useful to have real-time updates of changes you make to content config files. This is possible with the `watch` entrypoint. To use the `watch` entrypoint, include `watch` before your `seed` or `import` command:

```
  ~$ # with seed
  ~$ python -m esp watch seed /path/to/content.yml

  ~$ # with import
  ~$ python -m esp watch import workflow /path/to/workflow.yml
```

This will monitor the directory containing that seed file for changes and will run the command any time a change occurs. Notably, this helps shorten the develop/test cycle for content in the SDK, where `make import` isn't necessary to re-seed an instance with content. With this the `watch` entrypoint will watch for changes made by developers and update their esp instance in real-time.

You can also include additional directories into the search path for the `watch` entrypoint. For example, to watch a content directory in the SDK and run `seed` each time a change is made in that directory, you can use:

  `~$ python -m esp watch --include=./content seed ./roles/content.yml`

This makes the process of iterating on multi-part configuration for an instance more manageable (especially since you can comment out items in the seed file to cut down on imports during development/testing).

---

## General Python Development Notes

Python development can generally be broken in to two use cases:
1. ESP client (ESP module) for running pipeline scripts - manipulating data directly with esp module or via rest apis. 
2. Lab7 module - creating custom api endpoints for js or 3rd parties to interact with. custom api endpoints only use POST, and can only return JSON.

- add secrets to configuration app to use with third party apis.
- new objects can be created / configured with json or imported yaml files
- updating objects with the esp module makes use of obj.push(), obj.drop(), obj.create()
- worksheet objects are based on pandas df

---

# ESP client (pipeline scripts)

Pipeline scripts are only updated in ESP when you run `make install` which is a hassle. It's easier just to copy the script to where it needs to go.

You can edit a pipeline script directorly in the container, or if you update it outside of the container, you must copy it to the appropriate location like so:

```
cp ~/data/project/content/pipelines/scripts/script1.py ~/data/content/pipelines/scripts/script1.py
```

- pass values to pipelines scripts arguments from a worksheet like so: `{{column_name}}`
- tasks themselves do not know about LIMS expressions, you *must* pass values via column names
- by default sits on same server as esp, talks directly to it 
- uses pandas to read csv files, parse data
- can ingest data from 3rd parties
- custom objects can be created via create() or custom yml files
- can put, post, delete, etc via class esp.base.Session
- the python client abstracts a lot of complexity associated with interacting with the ESP backend, but there are REST-based endpoints available for interacting with the backend directly as well (uses requests library)

When the pipeline runs from the UI, it creates a new folder in: 
```
~/data/pipeline/pipeline-name-<name+datetime>
```

---

## Pandas Resources

- https://www.makeuseof.com/sort-python-dataframes/
- https://datagy.io/pandas-iterate-over-rows/
- https://datagy.io/pandas-dataframe-to-list/
- https://datagy.io/pandas-replace-nan-with-zeroes/


## Pandas Settings

```
pd.set_option('display.max_columns', 500)
pd.set_option('display.width', None)
```


---


## Working with ESP models

```
import esp
from esp.models import SampleSheet
import pandas as pd

pd.set_option('max_columns', None)
pd.set_option('display.width', None)

worksheet = SampleSheet(args.worksheet) 
worksheet.summary()
# queries are performed lazily when a property is accessed
# worksheet.uuid
# worksheet.name 
# worksheet.created_at
# worksheet.samples
# worksheet.project
# worksheet.workflow
# ss.workflow.protocols
# worksheet.tags

# get the protocols
p1 = worksheet.protocol('Protocol One')
p2 = worksheet.protocol('Protocol Two')

# access all the values in the worksheet as a df
print(p1.df)
print(p1.samples) # returns a list
print(p1.samples[0].variables) # returns a dict of entity props
# iterate through the df and alter it
p1.df.at[i, colName] = "new value"
# optional save params: evaluate=False, refresh=False
p1.save()
```

---

```
import esp
from esp.models import Sample

s = Sample(sample_uuid)
# queries are performed lazily when a property is accessed
print(s.uuid)
print(s.name)
print(s.variables)
print(s.experiments)
print(s.parents)
print(s.children)
print(s.locations)
print(s.tags)
print(s.summary())
s.variables['Pool Name'] = 'Custom Pool Name'
s.push() # saves sample
s.push(dry=True) # returns the obj as dict, but does not save

```

---

```
>>> from esp.models import Project
>>> p = Project('39e2b85d-1d06-4d30-9b87-7eb991c3523c')
>>> p.data
>>> p.experiments
>>> p.summary()
```

---


## Making direct API calls and saving in batches

```
import esp
import esp.base as ebase
payload = { ... } 
ebase.SESSION.put('/api/samples', json={'samples': payload})
```


---

## Evaluate LIMS expressions server-side

```
>>> from esp import utils
utils.eval_expression("ds('instruments')")
```

---

## Query resources with the REST API

query items like: 

- /api/sample_sheets?name="Blood Banking 1"
- /api/sample_sheets?name.like="Blood"
- /api/sample_sheets?name.like="Blood"&params=["uuid"] #returns only uuid    
- /api/sample_sheets?name.like="Blood"&ingore_deleted=true
- /api/sample_sheets?tag="manual"


---


## General Debugging Tips

- start working in the L7 console / bpython
- then move on to custom APIs for easy debugging and development
- use experiment yaml to load dummy data quickly
- you can see files generated by pipeline scripts in ESP under the 'Data' app
- each pipeline run gets its own folder in ESP, which you can inspect like so:

```
l7esp@4c75dc255d2f:~/data/pipeline$ cd generate-illumina-runsheet-20230604184929376/
l7esp@4c75dc255d2f:~/data/pipeline/generate-illumina-runsheet-20230604184929376$ ls -la
total 20
drwxr-xr-x 2 l7esp l7esp 4096 Jun  4 18:49 .
drwxr-xr-x 4 l7esp l7esp 4096 Jun  4 18:49 ..
-rwxr--r-- 1 l7esp l7esp 1209 Jun  4 18:49 generate-illumina-runsheet-1.sh
-rw-r--r-- 1 l7esp l7esp 1767 Jun  4 18:49 generate-illumina-runsheet-1.sh.err
-rw-r--r-- 1 l7esp l7esp    0 Jun  4 18:49 generate-illumina-runsheet-1.sh.out
-rw-r--r-- 1 l7esp l7esp   37 Jun  4 18:49 lab7-pi-uuid.txt
```


---

## API Objects

A Workflow Instance is the parent of a Protocol Instance.  Both WorkflowInstance and ProtocolInstance have what are called "StepInstanceSamples", otherwise known as rows.  

A SampleSheet is an alternative grouping of 'StepInstanceSamples'. Furthermore, a WorkflowInstance is known in the code at times as an Experiment. A SampleSheet as a Batch.  We also refer to WorkflowChainInstances as Experiments sometimes, but the Chain Instance is really a tree of Workflow Instances.

WorkflowInstances are equivalent to experiment submissions: a combination of a locked-in version of a Workflow definition with Samples to process with that Workflow definition.

Workflow definitions determine which Protocols are in a Workflow, how data flows between the Protocols, and which Sample Types are allowed to enter a Workflow.

Querying Workflows is similar to querying Workflow Definitions, but Workflows point to the latest definitions.

---

## Calling REST API Endpoints

```
import requests
url = "https://gtac-mgi-lims.wustl.edu/api/samples/1314592b-d6b7-4936-ac45-ef4ab2795f80"
headers = {
    "Content-Type": "application/json",
    "Accept": "application/json",
    "Authorization": "Bearer API_KEY_HERE"
}
response = requests.request("GET", url, headers=headers)
print(response.text)
```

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

---

## Writing to File System

```
from esp.models import File, SampleSheet
from esp.utils import format_attachment_value
fi = File.create({ 'uri': '/opt/l7esp/data/project/test_file.txt', 'name': 'myfile', 'upload': 'true'})
ss = SampleSheet('your_uuid')
prot = SampleSheet.protocol('your_protocol_name')
prot[{int_for_row_desired}]['your_attachment_column_name'] = format_attachment_value(fi)
prot.save()
```


---


## Worksheet vs SampleSheet

- SampleSheet - instance of workflow, contains protocols
- Worksheet - instance of protocol, one sheet in a collection of sheets in a workflow

You can export individual instances of items like so:

```
esp export Sample PL000003
```

workflow_instance == experiment

Most development with ESP module will use Experiment and Sample sheet models

sample_sheet == all ‘sub sheets’ in a protocol


---


## SampleSheet vs Worksheet vs LimsAnalysis

- It’s recommended that you interact with LIMS Worksheets via Experiment.protocols or *SampleSheet.protocols* which return a list of Worksheet objects.
- esp.models.SampleSheet (/api/sample_sheets)
- esp.models.Worksheet (/api/protocol_instance)
- Workflow instance is a request for work, and a sample sheet is a batch record of the work performed. they are similar, but different items overall.
- You can run sheets with multiple data from multiple experiments (and possibly projects)!

LimsAnalysis is a special class that can grab the current worksheet from which the pipeline was called.

```
from esp.models.analysis import LimsAnalysis
worksheet = LimsAnalysis.current().sample_sheet
```

---


# Lab7 Module (server-side extensions, custom transition strategies)

after updating invokables.py, expressions.py, etc, you need to run:

`make serverext`

To update both server and client-side code, you can run:

`make ext`

- use `l7 console` to launch ipython with l7 module imported to debug l7 modules scripts from within the container
- common lab7 module for sample interaction: 
    - `import lab7.main.api as mapi`
    - `import lab7.sample.api as sapi`
    - `import lab7.lims.api as lapi`
    - `lab7.sample.api.lookup_generation`
    - `from lab7.utils import send_notification`

- for making api calls with the lab7 module, use the built-in `admin` and `session` variables:
    - `gen = sapi.lookup_generation(["d01b770f-1299-4a52-8bc8-63d18babd904"], -1, session=session, agent=admin)`
    - `sample = sample_api.get_sample('4e26cf0e-1f59-42c4-806e-dac10cee40cf', session=session, agent=admin, return_dict=False)`
    - `sample_api.hid_for_uuid("4e26cf0e-1f59-42c4-806e-dac10cee40cf", session=session, agent=admin, sequence="gtac_seq")`

- use: `return_dict=False` for performance reasons, and it may return additional data not found in regular dict!
- run `help(esp.obj)` in python console to access docstrings

---


## Sample Lab7 Module Code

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

---

## Custom endpoints

In expressions.py:
```
@invokable(name='addnums')
def custom_api(agent, a, b):
    return {'result': int(a)+int(b)}
```
http://localhost:11702/api/invoke/addnums via POST
a = 2
b = 2

---

## Debugging with the lab7 module

- use `l7 console` to test back-end APIs
- Check Extensions Applet
- invokables.py - Test via postman/API utility
- expressions.py - Use REST API /api/extensions/eval_expression or esp.utils.eval_expression

---

## Custom Protocol Actions

- in `invokables.py`

---

## Sample API Request

```
import requests
#url = "https://gtac-mgi-lims.wustl.edu/api/version"
url = "https://gtac-mgi-lims.wustl.edu/api/samples/0832004b-e591-4005-8f3b-a94ba264b760"

headers = {
  "Content-Type": "application/json",
  "Connection": "keep-alive",
  "Accept": "application/json",
  "Authorization": "Bearer YOUR_API_KEY_HERE"
}

response = requests.request("GET", url, headers=headers)
print(response.text)    
```

---


# DevOps Notes

The data folder is part of a volume that persists between container stop/starts.  The content folder here represents the "installed/runtime" files. The data/project folder is a bind mount from your host system project that represents the source files.
 
By default, only `make install` will copy the source files over to the runtime files. An alternative solution is to `cp ~/data/project/content/pipelines/scripts/script1.py ~/data/content/pipelines/scripts/script1.py`
A more extensible solution is to use a custom Ansible task (link content or sometimes called "copy" content) to symlink from `~/data/project/content` inside the container to `~/data/content`.  `make copy_content`
 
Production releases will always get `make install`'ed to reseed yamls, copy client extensions into the static files directory, copy the python extensions into the l7ext folder.  Because these folders will be part of a volume, you can blow away the container after the make install and still have the static/extension files that aren't stored in the database.

The Data/conf directory contains the configuration files for the L7 Informatics System Services. The Data/conf/lab7.conf file contains configuration information for the L7 Informatics web server and system services. The Data/conf/postgresql.conf file contains configuration information used by the PostgreSQL database server.
