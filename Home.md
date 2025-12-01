# Welcome to the KittenPatcher wiki!

KittenPatcher is an analog of ModuleManager for KSP, made to patch .xml files effectively. This wiki will provide detailed information on how KittenPatcher works and what it does.

## How to create a KittenPatcher patch:
The base patch must be located in a Patch.xml file inside your mod folder. The mod must be included in the manifest.toml file in order to be loaded by KSA and KittenPatcher.

## KittenPatcher patch example:
Example: <br>
`<Patch>` <br>
`  <PatchItem Order="FIRST" NeedsFolder="Core">` <br>
`    <PatchFile File="Core/Astronomicals.xml">` <br>
`      <PatchDelete Name="KittenEva" All="true"/>` <br>
`    </PatchFile>` <br>
`  </PatchItem>` <br>
`</Patch>` <br> <br>
This example would replace all kittens in EVA mode at the start of the game. Below is a detailed description of every KittenPatcher patch component.

## KittenPatcher patch components:
The `<Patch>...</Patch>` root tag must exist for KittenPatcher to read the file. If the tag is not present, the patch will not be loaded or executed. 

<br>

Inside, every `<PatchItem>` tag will be first loaded and then executed based on the `Order`, `NeedsFolder`, and `NeedsFile` values:
<ul>
<li>If <code>Order</code> is not present, it will be run in the <code>DEFAULT</code> patching pass, otherwise it will be run in the pass specified.</li>
<li>If <code>NeedsFolder</code> is not present, the patch will run no matter what, otherwise it will only run if the folder specified in <code>NeedsFolder</code> exists.</li>
<li>If <code>NeedsFile</code> is not present, the patch will run no matter what, otherwise it will only run if the file specified in <code>NeedsFile</code> exists.</li>
</ul>

Both <code>NeedsFolder</code> and <code>NeedsFile</code> can exist at the same time. <br> <br>


Inside the <code>&lt;PatchItem&gt;</code> tag, all <code>&lt;PatchFile&gt;</code> are executed. <code>&lt;PatchFile&gt;</code> selects the file to patch using the <code>File</code> value which will specify the path from <code>Content</code>. (for example, if you want to access <code>Kitten Space Agency/Content/Core/Astronomicals.xml</code>, you will use <code>Core/Astronomicals.xml</code>) The file is checked to exist first, if it does not the <code>&lt;PatchFile&gt;</code> will be skipped and this will be logged.<br> <br>


Every <code>&lt;PatchFile&gt;</code> contains the patch needed to be executed for that specific file. The tags inside can be:
<ul>
<li><code>&lt;PatchDelete Name [All]/&gt;</code>: This will delete the tag "Name". "All" specifies if all matching tags should be deleted instead of only the first one, by default it is "false".</li>
<li><code>&lt;PatchCopy Name [NewName]/&gt;</code>: This will copy the tag "Name" and rename it to "NewName". If "NewName" is not specified or is the same as "Name", the tag will be copied without changing the name. If there are multiple tags named "Name", the first one will be used.</li>
<li><code>&lt;PatchEdit Name ValueName Value [All]/&gt;</code>: This will edit the value "ValueName" of tag "Name" to be "Value". If "ValueName" does not exist on the specified tag, the patch will be ignored and this will be logged. "All" specifies if all matching tags should be edited instead of only the first one, by default it is "false".</li>
<li><code>&lt;PatchRename Name NewName [All]/&gt;</code>: This will rename the tag "Name" to be named "NewName". "All" specifies if all matching tags should be renamed instead of only the first one, by default it is "false".</li>
</ul>

If the tag specified in "Name" does not exist, the patch will be ignored and this will be logged.

## KittenPatcher patching passes
KittenPatcher, similarly to ModuleManager, will execute patches in order. If multiple patches have the same order, they will be executed in lexicographically ascending order. (0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz) <br>
Here are all of the default patching passes:
<ul>
<li>FIRST</li>
<li>SECOND</li>
<li>DEFAULT</li>
<li>LAST</li>
<li>FINAL</li>
</ul>