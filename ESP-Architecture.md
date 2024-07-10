## Architecture

- Sample Name is the name given to a sample by a collaborator, and is not unique - a dilution or sample can have the same name as their parents.
- Use 'group' column in a sample protocol to do many-to-few (fan in to multiple groups / pools) sample creation, with data-links
- Group samples to run different pipelines (or at least different pipline paramters) in one worksheet - ie for DNA, automated vs manual workflows
- should generally break up worksheets per tech - not a good idea to have multiple techs work in the same worksheet. you can use the project view to see a summary / collection of all samples together in a project

---

## Versioning


Currently in ESP, experiments working against different workflow versions (workflow definitions) are incompatible in the same SampleSheet.  This is because there are no guarantees that the # of columns, the names of the columns, or any other features of the workflow version will align in a sensible way.  There is also no way to migrate an existing workflow experiment to a different workflow definition version, which is why resubmission (creation of a new experiment) is recommended.   This is due to the complexity of the state of an existing experiment (what do we do with sample sheet data that has been filled out, but the column has been removed - for example) and reconciling it with a different workflow definition version.
 
Unpinned workflow chains allow flexibility in the workflow versions, as the unpinned chain will always use the most recent workflow definition at time of workflow transition (creation of the downstream workflow instance experiment).  The tradeoff of using an unpinned workflow chain is that the versions of each workflow can vary, which can lead to many versions of the same workflow in the backlog (particularly when changes are being introduced quickly).  

Pinned workflow chains lock in the workflow versions at time of pinning.  This allows the workflow chain experiments (workflow chain instances) to execute consistent versions of their constituent workflows.  The tradeoff is that it is difficult to introduce changes / fixes to running experiments. (A new pin can be created for new workflow chain experiments to use, but existing workflow chain experiments will have to complete with the original released content)

At time of Experiment creation, the workflow definition version is locked in.  Experiment creation happens when the samples for that experiment hit the backlog.  This generally occurs when you submit samples from the Project app (or any custom content such as Applets that set up experiments).  This also occurs at transition time (transition of the 1st sample of any experiment processed in a sample sheet).  Note that multiple experiments can be processed in a sample sheet, and each experiment retains its identity (creates a new downstream experiment) after transition.
 
An unpinned workflow chain will always use the "Head" definition at transition time for each of its constituent workflows (nodes in a directed graph, transition members in a transition plan).

Workflow experiments and their constituent samples have a fixed workflow definition version.  Only workflow experiments using the same workflow definition version can have their samples combined in a common sample sheet.  If you are not working in a workflow chain, you could simply archive and resubmit the samples to the latest workflow version.  If you are working in a workflow chain, it can be difficult to move the samples to a new workflow version once they have been transitioned.  Transitions to a downstream node can only be executed once per workflow chain instance.  You could resubmit the samples directly to a non-default starting node (starting a new workflow chain instance) in the unpinned chain to take on the latest workflow version for that node.

Working off a known good pinned workflow chain (submitting all new experiments to the pinned version) can give you more consistent execution.  When a new version needs to be rolled out, you can make install all the latest definitions and create a new pin on the chain for all future experiments.  Processing groups in SampleSheets will need to be adjusted so they align with common workflow versions.

---

## Sample Protocols

- You can only create one entity type per sample protocol!
- Sample protocols must be at the end of a workflow! Will cause an error if they are not.
- Sample protocols cannot be repeated, if something needs to be changed, the workflow needs to be re-started.
- The actual fan-in/fan-out and child sample creation happens in the sample protocol itself - that is why it can't be the 1st protocol in a workflow.  It needs some setup data from a standard protocol to transform parent samples -> child samples.
- For fan-out you will need to specify how many childsamples to make.  Most often, you will have a Standard protocol just before a Sample protocol.  You will link a column specifying the number of children from the Standard protocol to the Sample protocol in a Number Of Children column
- For a fan-in protocol, you will need to specify how to group parents to fan-in to a child sample.
- You can restrict what type of samples are processed in a workflow (that contains a sample protocol) at the workflow level.
- Access sample values: `{{ entity_value('Volume') }}`
- Access generational data on parent or grandparent samples: `{{ entity_value('Molarity', generation=-2) }}`
- Autopopulate Sample Protocol fields using Datalinks in the Workflow view: you can use entity expressions to pull in parent data: `{{ entity_value('Sample Name', generation=-1) }}`
- ESP Expressions are evaluted when the *entire* workflow loads, *not* on each sheet / page load.

---

## Workflow Chains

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