# Dev Environment Notes

- `docker-compose up`
- `docker-compose exec server bash`
- `conda activate` / `conda deactivate` or `source ~/data/extensions/client/bin/activate` for bringing up ESP client env, if not brought up by default
- `l7 console` to bring up ipython with the lab7 module enabled - the esp module is not available, however. you must pip install it from within the console!

---

## Running VS Code in Docker Container

1. Start Docker container outside of VS Code as normal
2. Log in to the container and run `make install`
3. Activate the ESP Python environment `source ~/data/extensions/client/bin/activate`
4. Open VS Code
5. From the blue icon in the bottom left or from the command palette, run 'open in container'
6. If VS Code can't find the workspace, choose `opt/l7esp/data/project`
7. (Re-)install the Python VS Code extension inside the container
8. Run the debugger!

- https://code.visualstudio.com/docs/remote/containers
- https://code.visualstudio.com/docs/editor/debugging#_launch-configurations
- install bpython in container: `pip install bpython` - run bpython: `python -m bpython`

---

## Git Branching

Work off of stage-gtac branch

Always branch from stage. Stage will get merged in to master for deploying builds to production.

Branch naming: 
- gtac/feat-###
- gtac/bug-###

---

## GTAC IDs

GTAC IDs are generated in record service request protocols.

Unique sample identifier for ESP/Bartender labeling – RNAseq workflow = GTAC ID & Pool ID

In order to generate a 2D barcode for the labels, the identifier must be 13 characters long. We have designed the Bartender template to hide the first 6 characters and only print the last 7 characters for the human readable ID. The ID should have 6 integers and a single letter suffix to identify the entity type. The actual IDs would be 000000000123R, 000000000124R, etc. But for the label and all locations this appears in ESP, it should appear as 000123 or 000123R etc. In every location that ESP displays the sample name, there should also be this identifier displayed as well. ESP should assign these integers sequentially as new samples/specimens are accessioned. For Bartender, the suffix should be assigned based on which entity we are making labels per list below.

This identifier should stick with the sample through all steps of the process, just changing suffix but not the integers. It cannot be the same as the ESP assigned entity number, since that may change through the different steps of the process.

Suffixes to be used:
* T = Tissue
* E = Cells
* Y = Lysate
* R = total RNA/RNA
* C = cDNA
* M = mRNA
* L = Illumina Library

For additional workflows:
* D = gDNA/DNA

When combining multiple libraries for sequencing, we would need to create a new "Pool ID" since all samples within the pool had their own GTAC ID. So, the Pool ID would be a new 6 digit integer followed by the letter S to indicate sequencing readiness and would stick with the “pool” for the remainder of the workflow. We would also need to be able to show a list of all samples/GTAC IDs included.
S = Illumina Library Pool

---

## Sample Protocols

- There are 3 types of sampling - 1:1 (1 parent -> 1 child sample), fan-out (1 parent -> arbitrary number of children), fan-in (many parents -> 1 child for each group).  
- You can only create one entity type per sample protocol!
- Sample protocols must be at the end of a workflow! Will cause an error if they are not.
- Sample protocols cannot be repeated, if something needs to be changed, the workflow needs to be re-started.
- The actual fan-in/fan-out and child sample creation happens in the sample protocol itself - that is why it can't be the 1st protocol in a workflow.  It needs some setup data from a standard protocol to transform parent samples -> child samples.
- For fan-out you will need to specify how many child samples to make.  Most often, you will have a Standard protocol just before a Sample protocol.  You will link a column specifying the number of children from the Standard protocol to the Sample protocol in a Number Of Children column
- For a fan-in protocol, you will need to specify how to group parents to fan-in to a child sample.
- Counter-intuitively, you can restrict what type of samples are processed in a workflow (that contains a sample protocol) at the workflow level.
- You can access entity / sample values with something like: {{ sample_value('Volume') }}
- You can access generational data on parent or grandparent samples with something like: {{ sample_value('Collection Site', generation=-2) }}

## Entities

- Process Data under Samples / Entities, view the history of an entity and relationships
- container types are versioned - so it's often better to keep the 'contains' field as the least restricted as possible

## Workflow Chains

- what is a 'virtual transition'? just moving 'backwards' in the wf chain.
- transitions: 
    - createsample: allows you to create a sample as part of the transition. supports a 1-to-n sample creation. does not support n-to-n transitions. normally don't use this, use a sample protocol instead.
    - identity: same sample that ends a workflow will start the next workflow
    - resubmit: send a sample back, with the relevant entity type by looking back up to the previous generation of entity.
- {{ is_node_selected() }} added automatically? no. used when there are more than 1 nodes to move to in the chain. these are part of the expressions api (see LIMS section). you can paste an expression in the worksheet to test it.
- workflow chains are *not* versioned.

## Workflow Chain Transition Strategies

transition:
`{{ is_node_selected() }}`

### 3 standard transition strategies:

- identity: Workflow chain sample transition strategy that directly transitions the passing samples to the next workflow 
- resubmit: Workflow chain sample transition strategy that resubmits the original Samples that are ancestors of the current passing Samples. May be several WorkflowInstances upstream in the WorkflowChainInstance. 
- createsample: Workflow chain sample transition strategy that creates new Samples that are 1-to-1 children of the passing Samples. 

GTAC also has custom 'create_kit_child_samples' strategy

The other transition strategies are custom transitions for your project and are Server extensions (./extensions/server/transition_strategies.py) and are decorated with the `@transition_strategy` decorator.
There are doc strings for these custom strategies, but there are no additional UI elements for them currently.

The basic premise is you will be given a list of UUIDs from the transitioning Workflow Instance experiment node (in a workflow chain instance experiment graph).  In the transition strategy, you will have the backend functionality (lab7 modules) and Python to filter out uuids that shouldn't transition. This is effectively what the Rule does in the UI - it's a Python-based esp expression the evaluates for each sample. means all samples pass the Rule filter.

You could also take the set of transition sample uuids, and look up a separate set of different sample uuids (parent samples, grandparent samples, something completely different if you want...) and push those in to the receiving Workflow Instance experiment node.  Whatever is returned should be a list of sample uuids which will appear in the receiving workflow.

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

This strategy adds a new tag to the transitioning samples, but then ends the current chain (no samples passed to next node).
This was done because sampling of plants is typically done ad hoc (we could sample plants many times, or sample them at different times... it's not the default ESP behavior in which all samples in an experiment chain transition in lockstep).  Samples with the tag "esp:sampling" will appear in a custom "Sampling" applet (JavaScript + HTML + CSS custom frontend).  The applet manages how samples get pushed to resume the experiment chain.

---

## Moving Samples to Next Workflow

'Next' column in protocol for `is_node_selected()` transition to automatically see next step can be named:
- next step
- next workflow
- next action

Add picklist column with the default expression:
```
{{ next_node_choices() }}
```

'Send to Next Workflow' button is now added automatically in 3.0.

---

## Data & Process Modeling

samples / entities require a sample id sequence - a defined id format - to be used. id sequences are defined in the configuration json.

entity class --> entity type --> entity (instance) with a sequence type
example - sample --> nucliec acid --> rna (rna00123)
you could model one entity type to one sequence type, or one entity type to multiple sequence types, like in the example above.
we don't appear to have the option to create new entity classes in our build however. we only have samples. 
for GTAC, entities = samples

a sample protocol can only create one entity type!

## Workflows

- in general, split a workflow if there is a handoff of samples between two different users.
- if a process takes more than one day, it's a good idea to split the workflow.
- if you need to repeat a step, it should be it's own workflow.
- data link values will override values at the protocol level.
- you cannot start a workflow with a sample protocol.
- workflow - workflow object / concept in ESP that *points* to a workflow definition (this is how versioning works)
- workflow definition - the data behind the workflow, protocols, metadata, etc
- workflow_instance - the actual running workflow with real data
- Experiment chain - test data in YAML to populate a workflow chain
- You can't (shouldn't) repeat workflows on themselves in a workflow chain. The samples themselves will not be-reprocessed (maybe)? You need to start a new experiment chain if you need to start over.
- Pass / fail rules apply before transition strategies in a workflow chain.
- sample set [a, b, c] or [1, 2, 3] in the workflow view is a label, not an indicator of number of samples. be sure to check that it is not reset when editing a protocol via the workflow view.
- use expressions for default values for values contained within a protocol, use data links for getting values from across protocols. expressions are evaluated in a worksheet from left to right.
- sometimes the broker esp service will stop working if you run `make serverext` so be sure to check if your server extensions don't seem to be updating. use the Extension Check applet for error messages and debugging!
- sample set 1: parent, 2: children
- in YAML: `sample_group_indices` correspond to the number shown in the UI when viewing the protocols from the Workflow builder.

## Workgroups

Referred to as 'labs' in the API
https://l7informatics.zendesk.com/hc/en-us/requests/1372

---

## Exporting Content as YAML files

- need to export pipelines, workflows, entities, etc (things built in the Builder UI) as YAML and added to the repo - as well as *custom configurations (JSON)*!
- activate esp environment first: `source ~/data/extensions/client/bin/activate`
- use `esp export --shallow content-type "Content Name"`
- after exporting a new yaml file, need to add a new entry to content.yaml that references the new file.
- When you are able to reuse a protocol, `esp --port <port> export --shallow` comes in handy for workflows. (Protocols referenced by name only in the workflow. Protocol defined in its own YML.  Will need remember to add a seed for the referenced protocol though otherwise the reference will throw an error if it doesn't exist in your database.)
- `esp dump --help` - can create a file structure for you based on a config file, produces a seed file. good when starting out a new ESP build. example: `esp dump --model protocol` dumps out all protocols.
- custom configurations: `Configuration.create()` `from esp.models import Configuration` is the ESP client model
- new configurations must be exported as yaml and put in to version control!
- you can create Samples, experiments, and protocols with YAML files.

#### esp watch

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

## Python Development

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

After updating a pipeline script, you must copy it to the appropriate location like so:

```
cp ~/data/project/content/pipelines/scripts/script1.py ~/data/content/pipelines/scripts/script1.py
```

- by default sits on same server as esp, talks directly to it 
- uses pandas to read csv files, parse data
- can ingest data from 3rd parties
- custom objects can be created via create() or custom yml files
- can put, post, delete, etc via class esp.base.Session
- the python client abstracts a lot of complexity associated with interacting with the ESP backend, but there are REST-based endpoints available for interacting with the backend directly as well (uses requests library)

LimsAnalysis is a special class that can grab the current worksheet from which the pipeline was called.

```
from esp.models.analysis import LimsAnalysis
worksheet = LimsAnalysis.current().sample_sheet
```

### Debugging with ESP client

- Create an Experiment YAML (automated test) to execute an experiment up to the pipeline protocol
- Write to stdout i.e. print() (ok) or stderr i.e. sys.stderr.write (better)
- Execute pipeline script in the client python environment (after supplying the context yourself, see below)
- ~/data/project$ tail -f ../log/l7-esp.http.*
- ESP services crash often, use 'l7 status' and 'l7 restart'

```
import ipdb
ipdb.set_trace(context=10) 
```

When the pipeline runs from the UI, it creates a new folder in 
```
~/data/pipeline/pipeline-name-<name+datetime>
```

The pipeline is authenticated for the launching user via an API key file that is automatically added/removed when the pipeline is launched.
You can manually generate an API key through the UI through the top-right icon -> User Settings menu.

### ESP client script contexts

For permission issues, you'll need to export the env vars that you'll find listed in the files in the pipeline folder, for example:

```
export LAB7_API_SERVER='http://localhost:8002'
export LAB7_PIPELINE_URL='/api/pipeline_instances/e2ec396c-947c-4030-bc3e-ca7c47a9524a'
export LAB7_PIPELINE_UUID='e2ec396c-947c-4030-bc3e-ca7c47a9524a'
export LAB7_TASK_URL='/api/task_instances/01c4682a-af34-4e12-b521-ddcc94200459'
export LAB7_TASK_UUID='01c4682a-af34-4e12-b521-ddcc94200459'

export PATH="/opt/l7esp/server/bin:$PATH"
```

You do *not* however, need to export `LAB7_API_KEY_FILE`.

### Worksheet vs SampleSheet

- SampleSheet - instance of workflow, contains protocols
- Worksheet - instance of protocol, one sheet in a collection of sheets in a workflow

You can export individual instances of items like so:

```
esp export Sample PL000003
```

### esp.models.Objects

- WorkflowChain - wf chain definitions
- Workflow - wf definition
- Experiment Chain - instance of wf chain
    - ec.samples
    - ec.project
    - ec.experiments
    - ec.chain
    - ec.workflows
    - ec.active # status
    - ec.submit()
    - ec.fill({config})
- Experiment - meta/sample data for experiment, references a wf.
    - hooks: before, actions (data, load, user/password, verify, run, wait), after
    - exp.samples
    - exp.project
    - exp.workflow
    - exp.sheet
    - exp.protocols[n]
    - exp.protocol(name)[col]
    - exp.active # status
    - exp.submit()
    - exp.fill({config})
    - exp.archive()
- SampleSheet - instance of workflow
    - ss.samples
    - ss.protocol
    - ss.protocols
    - ss.experiments
    - ss.project
    - ss.add_experiment
    - ss.archive
    - ss.create
    - ss.export
    - ss.history
- Worksheet - protocol instance

Experiment objects use tabular/Pandas-like data.

the `espclient` class is slowly being deprecated in favor of the `esp` class. some connectors/integration still rely on the old `espclient` models (or a mix of `esp` and `espclient` models). there are no plans to remove `espclient` entirely, but `esp` is newer and the APIs are not the same.

be sure to not run `esp.options(...)` in production!

workflow_instance == experiment

Most development with ESP module will use Experiment and Sample sheet models

sample_sheet == all ‘sub sheets’ in a protocol

---

## API Objects

A Workflow Instance is the parent of a Protocol Instance.  Both WorkflowInstance and ProtocolInstance have what are called "StepInstanceSamples", otherwise known as rows.  

A SampleSheet is an alternative grouping of 'StepInstanceSamples'. Furthermore, a WorkflowInstance is known in the code at times as an Experiment. A SampleSheet as a Batch.  We also refer to WorkflowChainInstances as Experiments sometimes, but the Chain Instance is really a tree of Workflow Instances.

WorkflowInstances are equivalent to experiment submissions: a combination of a locked-in version of a Workflow definition with Samples to process with that Workflow definition.

Workflow definitions determine which Protocols are in a Workflow, how data flows between the Protocols, and which Sample Types are allowed to enter a Workflow.

Querying Workflows is similar to querying Workflow Definitions, but Workflows point to the latest definitions.

---

# Lab7 Module (server-side extensions)

after updating invokables.py, expressions.py, etc, you need to run:
```
make serverext
```

To update both server and client-side code, you can run:
```
make ext
```

- use `l7 console` to launch ipython with l7 module imported to debug l7 modules scripts from within the container

- common lab7 module for sample interaction: `import lab7.sample.api as sapi`, `lab7.sample.api.lookup_generation`, `from lab7.utils import send_notification`

- for making api calls with the lab7 module, use the built-in 'admin' and 'session' varialbes: `sapi.lookup_generation(["d01b770f-1299-4a52-8bc8-63d18babd904"], -1, session=session, agent=admin)`

- debugging for the lab7 module is complicated and requires stopping & restarting web workers

- Note: setting 'return_dict=False' may return additional data not found in regular dict!

### Lab7 Objects

- L7FS
    The l7fs module handles ESP’s File registry. Python API for the Lab7 file system.
    create_file() returns file as dict.

- LIMS
    Python functions for manipulating SampleSheets, Workflows, Protocols, and their instances.
    The LIMS module handles the LIMS-related objects, including:
    - SampleSheet (front-end: Worksheet)
    - Workflow
    - WorkflowInstance (front-end: Experiment tied to a workflow) WorkflowChain
    - WorkflowChainInsance (front-end: Experiment tied to a workflow chain) Protocol
    - ProtocolInstance

- Main
    The main module handles common functionality that doesn't fit other places, including executing named queries.

- Notification  
    The notification module handles sending L7|ESP notifications. Note that notifications are not resources.

- Projects
    The projects API handles project objects and related functionality. Python functions for manipulating Projects.

- Report
    The report API handles reports and derivative object types, including Applets and Doclets.

- Resource
    API for performing "generic" resource manipulations.
    The Resource API handles core resource operations. Note that many (most) other modules rely on functionality provided by the core Resource module. Most, if not all,
    create_x, update_x, and query_x functionalities will call into base Resource-level functions to handle common operations. For instance, filtering by an object's name is normally handled by apply_resource_filters offered by the core resource API.

    With a few possible exceptions, these func!ons are meant to support other functions found in the Resource-subclass API modules and therefore should not be called directly from the web or CLI applications.

- Utils
    In addition to the standard api module, the lab7.resource package provides some generally useful utility functions such as resource_from_uuid and check_user_perm.

- Sample
    Python API for manipulating Samples and SampleTypes.
    Provides entity-related functionality, including:
    - WorkflowableResource (UI: Entity) WorkflowableResourceType (UI: EntityType)
    - WorkflowableResourceClass (UI: EntityClass)
    Historically, WorkflowableResource was called Sample and the APIs have retained the nomenclature for backwards compatibility.

- Search
    Provides access to ESP's global search facility.

#### Debugging with the lab7 module

```
import ipdb
ipdb.set_trace(context=10)
```

- use `l7 console` to test back-end APIs
- data/logs for server logs (look at web worker-related services http.*)
- VS Code debugger (turn off web workers, start up VS Code with 1)
- Turn off the celery queue (via Config App → feature_flags-> async_calls)
- Check Extensions Applet
- invokables.py - Test via postman/API utility
- expressions.py - Use REST API /api/extensions/eval_expression or esp.utils.eval_expression, blank free-text field in LIMS will evaluate expressions on save, and are evaluated from left to right.

---

- use the standard Python debugger in VS Code to debug server-side extensions, as long as we attach to the correct running process. To use the debugger, do the following:

- Place a breakpoint in the file you are interested in
- Ensure your changes are synced properly: `make serverext`
- Stop the web worker services: `l7 stop l7-esp.http:*`
- Start a single web worker service: `l7 start l7-esp.http:l7-esp.http.0`
- Put the webworker into the foreground: `/usr/bin/python /usr/local/bin/supervisorctl fg l7-esp.http:l7-esp.http.0`
- Trigger your extension (e.g. transition samples, execute expression, etc.)
- When you're finished debugging, you can re-sync your changes with the backend, then run `l7 stop l7-esp.http:*` and `l7 start l7-esp.http:*`
    
---

## SampleSheet vs Worksheet vs LimsAnalysis

- It’s recommended that you interact with LIMS Worksheets via Experiment.protocols or *SampleSheet.protocols* which return a list of Worksheet objects.
- esp.models.SampleSheet (/api/sample_sheets)
- esp.models.Worksheet (/api/protocol_instance)
- from esp.models.analysis import LimsAnalysis / la = LimsAnalysis.current() an easy way to get sample data in a sheet
- Workflow instance is a request for work, and a sample sheet is a batch record of the work performed. they are similar, but different items overall.
- You can run sheets with multiple data from multiple experiments (and possibly projects)!

---

## TapeStation Protocol Testing

Toni: The locations on protocol 1 have to match, this tape was run starting in well A8 through H10 laid out in columns. As long as your fake samples are in one of those wells it should work. Screentape type should be RNA, analysis type should be eukaryotic.

---

## General Debugging Tips

- start working in the L7 console / bpython
- then move on to custom APIs for easy debugging and development
- use experiment yaml to load dummy data quickly

---

## Illumina expression API for indexes

Kits contain:
- i5/i7 adapters - name and index
- i5/i7 names - adapter names
- sequences - adapter indexes (without names)
- primers - kits with only one index per read

---

## Training Notes

### Ingest

- need to use 'add_unique_ids' preprocessor to generate new GTAC ids for each ingested entity
- need to define column attributes when setting up the template (by clicking on whitespace in a cell item)

### REST client

- workgroups can be applied to samples, but only one at a time
- test expressions, when ssh'ed in to ESP with: 
    - from lab7.extensions import expression
    - current/bin/l7 console for testing the python 3.7. env
- esp client is a wrapper for the rest api
- use GET /api/resources/UUID - in API sandbox for more info about an entity
- a sample sheet can contain multiple experiments at once
- query items like: 
    - /api/sample_sheets?name="Blood Banking 1"
    - /api/sample_sheets?name.like="Blood"
    - /api/sample_sheets?name.like="Blood"&params=["uuid"] #return only uuid    
    - /api/sample_sheets?name.like="Blood"&ingore_deleted=true
    - /api/sample_sheets?tag="manual"

### ESP client

- check esp.models BaseModel for all basic methods on esp objects
- labs == workgroups
- Workgroup.associate_resources() to restrict items to workgroups
- esp.utils eval_expression() to test expressions with the esp client
- pass params list to simplify what is returned from api, also use return_dict=False

### Custom Expressions

- use 'expression' decorator
- include APIcall if you need to make api calls
- import python modules as needed to avoid circular imports

### Custom endpoints

- send login info in auth header
- or send api key generated from user settings

### DevOps Notes

The data folder is part of a volume that persists between container stop/starts.  The content folder here represents the "installed/runtime" files. The data/project folder is a bind mount from your host system project that represents the source files.
 
By default, only `make install` will copy the source files over to the runtime files. An alternative solution is to `cp ~/data/project/content/pipelines/scripts/script1.py ~/data/content/pipelines/scripts/script1.py`
A more extensible solution is to use a custom Ansible task (link content or sometimes called "copy" content) to symlink from `~/data/project/content` inside the container to `~/data/content`.  `make copy_content`
 
Production releases will always get make install'ed to reseed yamls, copy client extensions into the static files directory, copy the python extensions into the l7ext folder.  Because these folders will be part of a volume, you can blow away the container after the make install and still have the static/extension files that aren't stored in the database.

### Misc

- Export only with —shallow option, except for pipelines - to attach corresponding tasks to
- Be mindful of spacing and indentation when copying and pasting YAML content!
The export only provides one tab, two spaces, but it requires two tabs, four spaces, when using a '-' to start the name. If you were to just export the item, copy it into a new file, then import that file, it will work as-is.  
If you add a dash for the name so that it matches other items into a .yml file, you will need to add the extra spaces.
- Data links used for adding default values from another protocol at the workflow level
- `make test` - populate with dummy data
- Need to group things together in containers to get one protocol button per group on a sheet
- Group Samples: None, All, Column
- You can enter a LIMS var {{foo}} in a text field in LIMS to test on save
- The Data/conf directory contains the configuration files for the L7 Informatics System Services. The Data/conf/lab7.conf file contains configuration information for the L7 Informatics web server and system services. The Data/conf/postgresql.conf file contains configuration information used by the PostgreSQL database server.
- An individual with the Admin Role may edit these files to customize the L7 Informatics ESP installation. After editing, ESP should be restarted by running `l7 stop` then `l7 start` from the current version directory.
- Projects - collection of experiments and a very loose coupling of samples. Samples can be shared across projects,
- Pipelines are versioned, but whenever you start a pipeline from LIMS, it runs the latest version of that pipeline. Reports are not versioned explicitly, but every pipeline has its own report template. So you should see changes to the report reflected when re-running the pipeline.

---

- tags prefixed with esp: provide some functinality, do no alter them.
- tags can be used to refer samples to experiments.
- parent-child relationships can be set up in the samples app, outside of workflows if needed.
- there is only one entity class currently: sample - there will be more in the future.
- sample positions in instruments / containers (bioanalyzer chip) maps back to individual samples.
- experiments are tracked at the workflow-level. each node in a workflow chain is considered an experiment.
- each workflow is an experiment, so every time you go back a step in a chain, you are creating a new expermient.
- for resubmits, ESP goes back to the relevant sample for that workflow, it doesn't create a new one and passes it through a new experiment - so you're not overwriting exiting data, you're creating a second experiment for the same workflow, with the same sample(s)
- default pw is in dev.yml
- each worksheet is 'tranactional' (historical)
- Pipelines originally were for bioinformatics, but now can be applied for other things, thus why they exist in the Analysis app.
- entites => samples (on the backend) for historical reasons.
- workflowable = entity or sample
- almost everything that can be done in the ui can be done in the esp cli.
- entity id and entity name are synonomous in the backend.
- pipeline protocol - output_protocol - what the downstream protocol should be - where the results should go
- there is a *bug* when you update a protocol, the sample set value is reset.
- everything in LIMS can be consider transactional.
- sample is an entity class in the backend. in the backend everything is a sample, for historical reasons.
- Testing with the SDK - uses pytest, can auto-setup experiments and worksheets, passing data through them. do integration tests.

---

- runsheet - any kind of file that provides instructions for an instrument
- connector - python script(s) for generating runsheets and parsing results from an instrument - manages data inputs and outputs for instruments (pipeline script)
- build and test scripts from analysis app first, outside of lims protocol
- fyi group values in a protocol LIMS UI only show unique values, not duplicates
- run help(esp.obj) in python console to access docstrings
- probably best to dig in to docs via help in the CLI for the ESP obj
- use stderr instead of print statements for debugging, sometimes print does not clear out between pipeline script runs?
- a worksheet can be composed of multiple experiments
- use SampleSheet instead of WorkSheet with esp client
- install ipython in client env (container) for debugging purposes. or use esp client installed globally
- would be helpful to export new ESP 3.0 yaml that was generated in 2.4.2 for new features that may have been since added.
- param groups are being deprecated in favor of config settings
- there is a report element that can display a csv as a table