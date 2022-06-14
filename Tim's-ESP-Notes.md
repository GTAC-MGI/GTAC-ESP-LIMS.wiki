## Legacy LIMS

Legacy MGI LIMS 
https://imp-lims.ris.wustl.edu/

Legacy GTAC LIMS
http://gtac-lims-prod.us-east-1.elasticbeanstalk.com

Toni looks up by customer, MGI looks up by Work Order

Accessioning, library prep, and sequencing are all steps usually done by different groups of people.

Accessioning done by Jen Doias, Liz, Mike.

---

## 3.0 Dev Environment Info

- `docker-compose up`
- `docker-compose exec server bash`
- `conda activate` / `conda deactivate` for bringing up ESP client env, if not brought up by default
- `l7 console` to bring up ipython/ptpython with the lab7 module enabled

---

## ESP Definitions & Overview

GTAC ID is generated in the first protocol of the Accessioning workflow.

project > experiment > workflow chains > workflow > protocol (pipeline (computational) protocol > task || standard (human processed) protocol || sample (transformational) protocol) > workflowable entities (library pools || libraries || samples)

protocol relationships - used to transform entities:
    1-1 - one child per entity
    fan-in - combines entities to create child entity
    fan-out - splits an entity to separate child entity

pipeline - computational workflows - ordererd collection / sequence of tasks (serial | parallel), can be used in applets & pipeline protocols. 
    made up of computational steps (aka tasks). used for connectors, data analysis, LIMS task execution. 

task - computational step in a pipeline, a pipeline building block, smallest unit of work (shell script, Python one-liners). built in admin section.

data link - feeds data from one protocol to another automatically. set up in workflows.

item - physical, consumable material used in a lab such as buffers, syringes, etc

entity - any kind of usable, processable asset. sample | asset

sample - type of entity, a subset of entity

asset - type of entity, a subset of entity

lineage - following a sample that is processed and transformed over multiple steps

worksheet - collection of entities processed together in a lab. can be from multiple experiments but must have same workflow.

provenance engine - builds provenance graphs that track entities, workflows, protocols, pipelines & files. used to show data on entities page re: 
relationships for that entity.

all provenance and audit trails are kept automatically, as with versioning

provenance and audit trails are managed and kept in the background

entity lineage - esp allows you to create parent / child relationships between entities

data link - feeds data from one protocol to another automatically - used to pass data between protocols in a workflow

param groups - namespaced key value stores; provide a single place to store values, as a predefined collection of key-value pairs, that can be used elsewhere in L7|ESP. (exists outside of workflow chains and protocols, don't worry about it now, possibly bad ui implemenation)

analysis app - create pipelines here. designed primarily for bioinformaticians and software developers and includes a number of tools and views catered for working with compute resources and command lines.

use param groups for const vars!

workflow instance is a request for work, and a sample sheet is a batch record of the work performed. they are similar, but different items overall.

can run sheets with multiple data from multiple experiments (and possibly projects)!

---

## API Objects

A Workflow Instance is the parent of a Protocol Instance.  Both WorkflowInstance and ProtocolInstance have what are called "StepInstanceSamples", otherwise known as rows.  

A SampleSheet is an alternative grouping of 'StepInstanceSamples'. Furthermore, a WorkflowInstance is known in the code at times as an Experiment. A SampleSheet as a Batch.  We also refer to WorkflowChainInstances as Experiments sometimes, but the Chain Instance is really a tree of Workflow Instances.

WorkflowInstances are equivalent to experiment submissions: a combination of a locked-in version of a Workflow definition with Samples to process with that Workflow definition.

Workflow definitions determine which Protocols are in a Workflow, how data flows between the Protocols, and which Sample Types are allowed to enter a Workflow.

Querying Workflows is similar to querying Workflow Definitions, but Workflows point to the latest definitions.

---

## Data Modeling

samples / entities require a sample id sequence - a defined id format - to be used. id sequences are defined in the configuration json.

entity class -> entity type -> entity (instance) with a sequence type
example - sample -> nucliec acid -> rna (rna00123)
you could model one entity type to one sequence type, or one entity type to multiple sequence types, like in the example above.
we don't appear to have the option to create new entity classes in our build however. we only have samples. for GTAC, entities = samples

a sample protocol can only create one entity type!

---

## Misc Notes

The Data/conf directory contains the configuration files for the L7 Informatics System Services. The Data/conf/lab7.conf file contains configuration information for the L7 Informatics web server and system services. The Data/conf/postgresql.conf file contains configuration information used by the PostgreSQL database server.

An individual with the Admin Role may edit these files to customize the L7 Informatics ESP installation. After editing, ESP should be restarted by running ./bin/l7 stop then ./bin/l7 start from the current version directory (refer to the cd command in the Quick Start Guide).

The Data/database directory is reserved for the PostgreSQL database tables and files. Please do not modify these files.
The Data/log directory contains various log files generated by ESP services.

New projects: customers will fill out a Service Request Form (outside of LIMS/ESP) in the the Dynamics Customer Portal and these Requests will not always turn into a WorkOrder/Experiment/Project for a variety of reasons. These are distinctly different things (Request vs Work). The latter is initiated when we actually receive physical samples.

Projects - collection of experiments and a very loose coupling of samples. Samples can be shared across projects,

Pipelines are versioned, but whenever you start a pipeline from LIMS, it runs the latest version of that pipeline. Reports are not versioned explicitly, but every pipeline has its own report template. So you should see changes to the report reflected when re-running the pipeline.

---

## Sample Protocols

There are 3 types of sampling - 1:1 (1 parent -> 1 child sample), fan-out (1 parent -> arbitrary number of children), fan-in (many parents -> 1 child for each group).  

Can only create one entity type!

Sample protocols cannot be repeated, if something needs to be changed, the workflow needs to be re-started.

The actual fan-in/fan-out and child sample creation happens in the sample protocol itself - that is why it can't be the 1st protocol in a workflow.  It needs some setup data from a standard protocol to transform parent samples -> child samples.

For fan-out you will need to specify how many child samples to make.  Most often, you will have a Standard protocol just before a Sample protocol.  You will link a column specifying the number of children from the Standard protocol to the Sample protocol in a Number Of Children column

For a fan-in protocol, you will need to specify how to group parents to fan-in to a child sample.

Counter-intuitively, you can restrict what type of samples are processed in a workflow (that contains a sample protocol) at the workflow level.

You can access entity / sample values with something like: {{ sample_value('Volume') }}

You can access generational data on parent or grandparent samples with something like: {{ sample_value('Collection Site', generation=-2) }}

---

## Workflow Chain Transition Strategies

transition:
{{ is_node_selected() }}

next step protocol;
{{ next_node_choices() }}


By default, ESP 2.4 offers 3 standard transition strategies:

- identity: Workflow chain sample transition strategy that directly transitions the passing samples to the next workflow 

- resubmit: Workflow chain sample transition strategy that resubmits the original Samples that are ancestors of the current passing Samples. May be several WorkflowInstances upstream in the WorkflowChainInstance. 

- createsample: Workflow chain sample transition strategy that creates new Samples that are 1-to-1 children of the passing Samples. 

MGI also has custom 'create_kit_child_samples' strategy

The other transition strategies are custom transitions for your project and are Server extensions (./extensions/server/transition_strategies.py) and are decorated with the @transition_strategy decorator.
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
This was done because sampling of plants is typically done ad hoc (we could sample plants many times, or sample them at different times... it's not the default ESP behavior in which all samples in an experiment chain transition in lockstep).  Samples with the tag "esp:sampling" will appear in a custom "Sampling" applet (JavaScript+Html+CSS custom frontend).  The applet manages how samples get pushed to resume the experiment chain.

---

## Workgroups

Referred to as 'labs' in the API
https://l7informatics.zendesk.com/hc/en-us/requests/1372

---

## Flexview

how to set flexview the default - you can use api.worksheetVue.activeView=‘flex’ in the onrender to set it when you enter the protocol

---

## Git Branching

Always branch from stage. Stage will get merged in to master for deploying builds to production.
Branch naming: 
- gtac/feat-###
- gtac/bug-###

---

## Javascript Development

The user interface supports the following extensions: invokables.js, renderers.js, and fas-overrides.js, in descending order of usage likelihood.

ESP/Lab7_ESP/current/lib/www/static/js/invokable.js - use to add functions for onRender() and onChange() event handlers. prefer this to inline.
Loaded in LIMS, Reports, and Applet apps. Therefore, any functions, objects, or variables placed in this file are available to protocol event handlers (onrender, onchange) as well as to reports and applets. Other than loading symbols from this file, ESP does not do anything special with this file.

ESP/Lab7_ESP/current/lib/www/static/js/renderers.js - adds custom column renders
Loaded by the LIMS app. Unlike invokables.js, ESP will examine renderers.js for specific symbols and process them if found.

fas-overrides.js is a file loaded in global scope on every page. As with api_callback on the server-side, this file should only be used in circumstances where other techniques fail to adequately address user-needs and the functionality required is so specific to a single use-case that others would not benefit from the functionality as a more general feature.

js api obj/wrapper to make calls to python api (put, post, get, etc see online docs), run pipelines, manipulate sheet data

Reports are very similar to Applets, just in a different part of the UI (intent is read-only reports vs user-action driven applets). Both have access to base.css and general-reports.css. base.css has utility classes! See curation_utility.html for reference.

#### Passing worksheet values to JS

Use hidden fields populated with default values using the LIMS expression API to pass values along to onChange / onRender js functions. use something like:

`{{ chain_info() }}`

See: https://l7informatics.zendesk.com/hc/en-us/requests/1367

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

## Javascript Libraries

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

## Client-side JS API methods / properties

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

## Python Development

Python development can generally be broken in to two use cases:
1. ESP client (ESP module) for running pipeline scripts - manipulating data directly with esp module or via rest apis. 
2. invokables (Lab7 module) - creating custom api endpoints for js or 3rd parties to interact with. custom api endpoints only use POST, and can only return JSON.

- add secrets to configuration app to use with third party apis.
- use l7 console in the vm to try out lab7 apis, api endpoint tester!
- Python scripts in ESP use the 3.5 interpreter.
- new objects can be created / configured with json or imported yaml files
- updating objects with the esp module makes use of obj.push(), obj.drop(), obj.create()
- worksheet objects are based on pandas df

---

## ESP client

https://gtac-mgi-lims.wustl.edu/doc/expressions/expressions.html#server-side-extensions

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

see as good examples:
- janus_pool_runsheet.py
- generate_bioanalyzer_report.py

#### esp.models.Objects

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

---

## Debugging client / ESP client / LIMS python 

- use ipython / bpython outside of the container with the ESP client installed globally
- use the integrated debugger in VS Code

---

## Programmatic Workflow Chains

- obj = Object(obj_name) #obj retrevial
- obj.uuid #property access
- obj.desc = "new desc here" #update obj prop
- obj.push() #push simple changes to server
- obj.drop() #for more complex changes, drop obj, create new 
- obj.create({ params }) #create new obj


```
    import esp
    from esp.models import WorkflowChain, ExperimentChain, SampleSheet
    
    ws = SampleSheet('cfdc20bb-dfe1-43ea-9468-39fed577b25e')
    chain_def = WorkflowChain('PoC WF02')

    payload = {
        "name": "programmatic experiment3",
        "chain": chain_def.uuid,
        "project": "54445a57-b567-4480-9e8a-d208a04fe485",
        "samples": ws.samples,
        "workflow_instance": {"name": "programmatic worksheet2"}
    }

    ex = ExperimentChain.create(payload)
    ex.submit()
```    
    
---

## Development

espclient pdf doc is really for the esp model, not the espclient model.

the espclient class is slowly being deprecated in favor of the esp class. some connectors/integration still rely on the old espclient models (or a mix of esp and espclient models). there are no plans to remove espclient entirely, but esp is newer and the APIs are not the same.

be sure to not run `esp.options(...)` in production!

workflow_instance == experiment

Most development with ESP module will use Experiment and Sample sheet models

sample_sheet == all ‘sub sheets’ in a protocol

When the pipeline runs from the UI, it creates a new folder in /data/ESP/Lab7_ESP/Data/pipeline/<name+datetime for pipeline>
The pipeline is authenticated for the launching user via an API key file that is automatically added/removed when the pipeline is launched.
You can manually generate an API key through the UI through the top-right icon -> User Settings menu.

#### Syncing and updating

after updating the repo, you must run:
```
make reload
make import
```

---

after updating invokables.js, you need to run:
```
make clientext
```
and do a hard refresh in your browser.

---

after updating invokables.py, you need to run:
```
make serverext
```

Exporting YAML from prod sever:

```
esp -H gtac-mgi-lims.wustl.edu -P 443 -u admin@localhost -p PASSWORD export --shallow workflow_chain "GTAC@MGI Sequencing Workflow" > seq-wf.yml
```

---

## Exporting Content as YAML files

- need to export pipelines, workflows, entities, etc (things built in the Builder UI) as YAML and added to the repo - as well as *custom configurations (JSON)*!
- use 'esp export --shallow'
- after exporting a new yaml file, need to add a new entry to content.yaml that references the new file.
- When you are able to reuse a protocol, esp --port <port> export --shallow comes in handy for workflows. (Protocols referenced by name only in the workflow. Protocol defined in its own YML.  Will need remember to add a seed for the referenced protocol though otherwise the reference will throw an error if it doesn't exist in your database.)

#### esp watch

During development, it's useful to have real-time updates of changes you make to content config files. This is possible with the `watch` entrypoint. To use the `watch` entrypoint, include `watch` before your `seed` or `import` command:

  ~$ # with seed
  ~$ python -m esp watch seed /path/to/content.yml

  ~$ # with import
  ~$ python -m esp watch import workflow /path/to/workflow.yml

This will monitor the directory containing that seed file for changes and will run the command any time a change occurs. Notably, this helps shorten the develop/test cycle for content in the SDK, where `make import` isn't necessary to re-seed an instance with content. With this the `watch` entrypoint will watch for changes made by developers and update their esp instance in real-time.

You can also include additional directories into the search path for the `watch` entrypoint. For example, to watch a content directory in the SDK and run `seed` each time a change is made in that directory, you can use:

  ~$ python -m esp watch --include=./content seed ./roles/content.yml

This makes the process of iterating on multi-part configuration for an instance more manageable (especially since you can comment out items in the seed file to cut down on imports during development/testing).

---

## Python Interpreters

ESP server:
/home/vagrant/Lab7_ESP/current/sys/bin/python

ESP client:
/home/vagrant/client/bin/python
{{param('apps', 'python')}} resolves to this interpreter
this has access to esp module

---

## Report UI Element Types

fixed-html
Fixed HTML can be used to embed the HTML contents into the report, such as those produced by the fastqc tool.
  
raw-file
help: Raw file can be used to display the contents of a file "as-is" in the report.
  
file-details
File Details can be used to display details about a file, including its name, updated time, and a download link.
  
html-file
HTML file can be used to embed the contents of an HTML file into the report, such as those produced by the fastqc tool.
  
iframe-file
IIFrame file can be used to embed a file as an iframe, using the mimetype appropriate for that file.
  
image
Image can be used to embed an image in your report.
  
csv-table
CSV table can be used to embed a CSV or tab-delimited file in your report, rendered as an HTML table.

---

## Lab7 Module

- common lab7 module for sample interaction: `import lab7.sample.api as sapi`, `lab7.sample.api.lookup_generation`, `from lab7.utils import send_notification`

- for making api calls with the lab7 module, use the built-in 'admin' and 'session' varialbes: `sapi.lookup_generation(["d01b770f-1299-4a52-8bc8-63d18babd904"], -1, session=session, agent=admin)`

- debugging for the lab7 module is complicated and requires stopping & restarting web workers

- *important* keep your python imports at the function level to avoid circular import problems, that could cause ESP services to boot-loop! will be fixed in version 3.1

- Note: setting 'return_dict=False' may return additional data not found in regular dict!

- Analysis
    The analysis module handles generating pipeline reports.

- Concierge
    The concierge module handles configuration objects and handle some ESP service-related functionality. Note that configuration objects are not resources.

- Container
    The container API handles L7|ESP containers/locations.

- Expression
    The expression API handles L7|ESP expression functionality, notably evaluating expressions.

- Inventory
    The Inventory API handles inventory-related functionality, including:
    - Customers
    - Vendors
    - Services
    - Service Types 
    - Inventory Item Types
    - Inventory Items

- L7FS
    The l7fs module handles ESP’s File registry. Python API for the Lab7 file system.
    create_file() returns file as dict.

- LIMS
    Python functions for manipulating SampleSheets, Workflows, Protocols, and their instances.
    The LIMS module handles the LIMS-related objects, including:
    - SampleSheet (front-end: Worksheet)
    - Workflow
    - WorkflowInstance (front-end: Experiment tied to a workflow) WorkflowChain
    - WorkflowChainInsance (front-end: Experiment tied to a worflow chain) Protocol
    - ProtocolInstance

- Main
    The main module handles common functionality that doesn't fit other places, including executing named queries.

- Notification  
    The notification module handles sending L7|ESP notfications. Note that notifications are not resources.

- Param
    The param API handles param groups.

- Pipeline
    Python functions for manipulating Task, Pipeline, and their instances.
    The pipeline API handles pipeline-related functionality including:
    - Pipeline 
    - PipelineInstance
    - Task
    - TaskInstance

- Projects
    The projects API handles project objects and related functionality. Python functions for manipulating Projects.

- Report
    The report API handles reports and deriviative object types, including Applets and Doclets.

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

- User
    Provides access to ESP’s IAM functionality, including: 
    - User
    - Role
    - Lab (UI: Workgroup)

---

## Debugging Server-side Extensions (lab7 module)

- We can use the standard Python debugger to debug server-side extensions, as long as we attach to the correct running process. To use the debugger, do the following:

- Place a breakpoint in the file you are interested in

```
import pdb
pdb.set_trace()
```

- Ensure your changes are synced properly: make serverext

- Stop the web worker services: l7 stop l7-esp.http:*

- Start a single web worker service: l7 start l7-esp.http:l7-esp.http.0

- Put the webworker into the foreground: /usr/bin/python /usr/local/bin/supervisorctl fg l7-esp.http:l7-esp.http.0

- Trigger your extension (e.g. transition samples, execute expression, etc.)

- When you're finished debugging, you can re-sync your changes with the backend, then run l7 stop l7-esp.http:* and l7 start l7-esp.http:*

---

## GTAC ID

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

## Builders

- All content ends up under the /data/ESP/Lab7_ESP/Data/content/ folder as yaml files.

- Data that uses these yaml files are stored in the DB.

- Updates to config json needs changes to be pushed to the DB.

- Save As... to save some entities as new / clone.

- Consumable item types can not be partially consumed (no decimal values allowed).

- Instruction fields for protocols support markdown. Or you could link to files that include SOP instructions.

- Protocols: entity protocols vs protocol columns (entries for each row, or for the entire protocol).

- SSO will not work with Approval protocol fields - the user needs an ESP password to offer approval, independent of SSO creds.

- Data between workflows in a workflow chain require a transition strategy between them. There can be custom strategies.

- 'Save and Continue' in LIMS will take both you and your sample to the next protocol. 'Save' just forwards the sample.

---

## Custom DB Queries

- custom query yaml files located in: `l7esp/data/queries` (one level up from `data` in the container.

### Most commonly-used tables for implementations

- resource
    - Common joins: resource_val (via resource_val.bound_resource_id ↔︎ resource.resource_id FK relationship)

- workflowable_resource

- resource_var
    - Common joins: resource (via resource_var.resource_var_id ↔︎ resource.resource_id FK relationship)

- resource_val
    - Common joins: resource_var (via resource_val.resource_var_id ↔︎ resource_var.resource_var_id FK relationship)

- step_instance_sample
    - Common joins: resource_val (via step_instance_sample.association_id ↔︎  resource_val.step_instance_sample_id FK relationship)

- resource_dependency
    - Primary use-case for recursive queries

- resource_action
    - Audit log

---

## General Debugging Tips

- start working in the L7 console / bpython
- then move on to custom APIs for easy debugging and development
- use experiment yaml to load dummy data quickly

### Pipelines (ESP Client)
- Create an Experiment YAML (automated test) to execute an experiment up to the pipeline protocol
- ‘Uncomplete’ and ‘Resubmit Pipeline’ after making changes to a pipeline script
- Write to stdout i.e. print() (ok) or stderr i.e. sys.stderr.write (better)
- Execute pipeline script in the client python environment (after supplying the context yourself)
- No LimsAnalysis.current() → Worksheet(<UUID>)
- Look at the stderr and stdout associated with a failing task
- Test ESP Client in a standard Python terminal

### Server-side Extensions
- l7 console to test back-end APIs
- data/logs for server logs (look at web worker-related services http.*)
- VS Code debugger (turn off web workers, start up VS Code with 1)
- Turn off the celery queue (via Config App → feature_flags-> async_calls)
- Check Extensions Applet
- invokables.py - Test via postman/API utility
- expressions.py - Use REST API /api/extensions/eval_expression or esp.utils.eval_expression, Blank free-text field in LIMS will evaluate expressions on save

---

## Misc

Export only with —shallow option, except for pipelines - to attach corresponding tasks to

Be mindful of spacing and indentation when copying and pasting YAML content!
The export only provides one tab, two spaces, but it requires two tabs, four spaces, when using a '-' to start the name. If you were to just export the item, copy it into a new file, then import that file, it will work as-is.  
If you add a dash for the name so that it matches other items into a .yml file, you will need to add the extra spaces.

Data links used for adding default values from another protocol at the workflow level

Make test - populate with dummy data

Need to group things together in containers to get one protocol button per group on a sheet

Group Samples: None, All, Column

Reference tasks out from pipeline protocols!

Each pipeline gets its own temp folder for files

You can unhide columns in the LIMS for debugging

You can enter a LIMS var {{foo}} in a text field in LIMS to test on save

---

## Illumina expression API for indexes

Kits contain:
- i5/i7 adapters - name and index
- i5/i7 names - adapter names
- sequences - adapter indexes (without names)
- primers - kits with only one index per read

---


## Training Notes 1

- tags prefixed with esp: provide some functinality, do no alter them.
- tags can be used to refer samples to experiments.
- parent-child relationships can be set up in the samples app, outside of workflows if needed.
- there is only one entity class currently: sample - there will be more in the future.
- sample positions in instruments / containers (bioanalyzer chip) maps back to individual samples.
- experiments are tracked at the workflow-level. each node in a workflow chain is considered an experiment.
- each workflow is an experiment, so every time you go back a step in a chain, you are creating a new expermient.
- for resubmits, ESP goes back to the relevant sample for that workflow, it doesn't create a new one and passes it through a new experiment - so you're not overwriting exiting data, you're creating a second experiment for the same workflow, with the same sample(s)
- default pw is in dev.yml
- work off of stage-gtac branch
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


## Training Notes 2

### Entities
- Process Data under Samples / Entities, view the history of an entity and relationships
- container types are versioned - so it's often better to keep the 'contains' field as the least restricted as possible

### Workflow Chains
- what is a 'virtual transition'? just moving 'backwards' in the wf chain.
- transitions: 
    - createsample: allows you to create a sample as part of the transition. supports a 1-to-n sample creation. does not support n-to-n transitions. normally don't use this, use a sample protocol instead.
    - identity: same sample that ends a workflow will start the next workflow
    - resubmit: send a sample back, with the relevant entity type by looking back up to the previous generation of entity.
- {{ is_node_selected() }} added automatically? no. used when there are more than 1 nodes to move to in the chain. these are part of the expressions api (see LIMS section). you can paste an expression in the worksheet to test it.
- workflow chains are *not* versioned.

### Workflows
- in general, split a workflow if there is a handoff of samples between two different users.
- if a process takes more than one day, it's a good idea to split the workflow.
- if you need to repeat a step, it should be it's own workflow.
- repeating protocols in workflows?
- data link values will override values at the protocol level.
- you cannot start a workflow with a sample protocol.

### Prod updates
- keeping any changes in prod in sync with dev? enable business practice to have any changes made in prod by lab managers notify dev so that they can make changes locally. Or update roles to restrict functionality.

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

### Applets and JS
- you can use custom cell renderers in ag-grid - addCustomRender in Builder UI, or use api.gridOptions in onRender or onChange
- applets and reports are functionally the same, the only difference is their location
- applets be shown / hidden in menus in IAM
- applets use ReportApp.utils model
- can get API key from user settings to use with a REST client, or use user/pwd in auth settings
- applet dev - /content/applets/my-applet.yml -> points to html file, store js files in /static/js/

### Customizing protocols with JS
- you can use api.runPipeline() to run a pipeline script without having a button and have the user run it manually
- ESP uses web workers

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

### Report Bug Fix
- export the yaml, then import it back in to fix the file download bug

### Custom endpoints
- send login info in auth header
- or send api key generated from user settings


## BarTender

https://www.seagullscientific.com/support/downloads/app/

Mark:

I built an integration with the integration builder in BarTender and deployed it on the BarTender license server.  Theoretically it will read a file from the bucket if there is one there...I doubt it will work first time, but it's wired up enough to test.

The bucket is mounted on the esp app server at /mnt/bartender.  We probably need to drop that path into the configuration somewhere and then do something that would print a barcode.

ESP expects to be able to drop print jobs for BarTender off to a specified location.  I mounted an S3 bucket on the App Server as a storage volume.  We need to point ESP at that and then do whatever you do to get it to want to print a barcode....if it drops the print job off in the right place, the BarTender License Server over in Cortex should see it in the bucket and pick it up and print it on the Zebra barcode printer in Toni's lab.

Just rigged up /etc/fstab so the bucket will get remounted if the app server gets rebooted.  So whenever L7/ESP is ready to print barcodes, we can give it a try.

---

## Masterclass Training

### General Notes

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
- install latest espclient: `pip install http://localhost:8002/pypi/espclient-3.0.0-py2.py3-none-any.whl`
- param groups are being deprecated in favor of config settings
- there is a report element that can display a csv as a table

---

### Exporting Content

- `esp dump --help` - can create a file structure for you based on a config file, produces a seed file. good when starting out a new ESP build. example: `esp dump --model protocol` dumps out all protocols.
- custom configurations: `Configuration.create()` `from esp.models import Configuration` is the ESP client model
- new configurations must be exported as yaml and put in to version control!
- you can create Samples, experiments, and protocols with YAML files.

---

### Workflows

- workflow - workflow object / concept in ESP that *points* to a workflow definition (this is how versioning works)
- workflow definition - the data behind the workflow, protocols, metadata, etc
- workflow_instance - the actual running workflow with real data
- Experiment chain - test data in YAML to populate a workflow chain
- You can't (shouldn't) repeat workflows on themselves in a workflow chain. The samples themselves will not be-reprocessed (maybe)? You need to start a new experiment chain if you need to start over.
- Pass / fail rules apply before transition strategies in a workflow chain.

---

- sample set [a, b, c] or [1, 2, 3] in the workflow view is a label, not an indicator of number of samples. be sure to check that it is not reset when editing a protocol via the workflow view.
- use expressions for default values for values contained within a protocol, use data links for getting values from across protocols
- sometimes the broker esp service will stop working if you run `make serverext` so be sure to check if your server extensions don't seem to be updating. use the Extension Check applet for error messages and debugging!
- sample set 1: parent, 2: children

---

'Next' column in protocol for `is_node_selected()` transition to automatically see next step can be named:
- next step
- next workflow
- next action

---


## Local Training DB Creds

```
{
  "label": "localhost:lab7",
  "host": "localhost",
  "user": "l7esp",
  "port": 1487,
  "ssl": false,
  "database": "lab7",
  "password": ""
}
```





