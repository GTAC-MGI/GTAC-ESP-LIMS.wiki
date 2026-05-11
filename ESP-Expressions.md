<!-- obsidian --><h1 data-heading="A Practical Guide to Built-in ESP Expressions">A Practical Guide to Built-in ESP Expressions</h1>
<p>This guide covers the <strong>L7|ESP Expression Language</strong>: what it is, where it runs, and — mostly — <em>how to actually use</em> the built-in expressions that ship with the platform. Every section below leads with the shape of the call and follows with worked examples drawn from real LIMS/Worksheet use.</p>
<hr>
<h2 data-heading="1. What Expressions Are">1. What Expressions Are</h2>
<p>Expressions are single-line Python snippets wrapped in <code>{{ ... }}</code> that ESP evaluates at runtime. They are the glue between a Worksheet cell and the rest of the system — sample metadata, Param Groups, Workflow Chains, the file registry, Illumina kit data, and the current user.</p>
<pre><code class="language-python">{{ 1 + 1 }}                             # --> 2
{{ list(range(10)) }}                   # --> [0, 1, 2, ..., 9]
{{ ['%s%d' % (r, c) for r in 'ABCDEFGH' for c in range(1, 13)] }}
# --> ['A1', 'A2', ..., 'H12']   (useful as a dropdown for a 96-well plate)
</code></pre>
<p>Expressions can return either a <strong>scalar</strong> (string, number, bool) or a <strong>list</strong> (used to drive dropdowns and multi-selects).</p>
<h3 data-heading="Where Expressions Run">Where Expressions Run</h3>

Context | Typical Use
-- | --
Worksheet cell value | Compute default / derived values
Worksheet cell dropdown | Generate selection lists
Workflow Chain transition if: | Decide whether samples move to the next node
Protocol Default Values / Grouping | Seed column values, group rows
Pipeline Task cmd, filename_template | Parameterize tasks
Workflow data-link links: | Pipe values between Workflows in a Chain


<hr>
<p><strong>Rule of thumb:</strong> start from the simplest expression that works (<code>cell</code>, <code>entity_value</code>, <code>param</code>), reach for tag-based or chain-based versions only when you actually need the extra semantics, and push anything requiring imports, loops, or DB joins into a custom <code>@expression</code> or an Invokable.</p>