# Welcome to the KittenPatcher wiki!

KittenPatcher is an analog of ModuleManager for KSP, made to patch .xml files effectively. This wiki will provide detailed information on how KittenPatcher works and what it does.

Below is the current version of KittenPatcher's patching syntax. To see the planned syntax and features, go [here](https://github.com/Chitak985/KittenPatcher/wiki/Planned-Features).

## How to create a KittenPatcher patch:
The base patch must be located in a Patching.xml file somewhere inside your mod folder. The mod must be included in the manifest.toml file in order to be loaded by KSA and KittenPatcher.

## KittenPatcher patch example:
Example: <br>
`<Patch>` <br>
`  <PatchItem>` <br>
`    <PatchFile File="Core/Astronomicals.xml">` <br>
`      <PatchDelete Name="KittenEva" All="true"/>` <br>
`    </PatchFile>` <br>
`  </PatchItem>` <br>
`</Patch>` <br> <br>
This example would replace all kittens in EVA mode at the start of the game. Below is a detailed description of every KittenPatcher patch component.

## KittenPatcher patch components:
The `<Patch>...</Patch>` root tag must exist for KittenPatcher to read the file. If the tag is not present, the patch will not be loaded or executed. 

Inside, every `<PatchItem>` and `<PatchFileDisable>` tag will be loaded and executed starting from the first tag.

Inside a `<PatchFileOperations>`, all `<PatchDelete>` are executed. Each one defines an attribute `File`, which specifies a path to any file. That file will be deleted for the duration of the game session when the patch executes. If the file doesn’t exist or it is a folder, this will be logged and skipped.

Inside the <code>&lt;PatchItem&gt;</code> tag, all <code>&lt;PatchFile&gt;</code> are executed. <code>&lt;PatchFile&gt;</code> selects the file to patch using the <code>File</code> value which will specify the path from <code>Content</code>. (for example, if you want to access <code>Kitten Space Agency/Content/Core/Astronomicals.xml</code>, you will use <code>Core/Astronomicals.xml</code>) The file is checked to exist first, if it does not the <code>&lt;PatchFile&gt;</code> will be skipped and this will be logged.<br> <br>


Every <code>&lt;PatchFile&gt;</code> contains the patch needed to be executed for that specific file. The tags inside can be:
<ul>
<li><code>&lt;PatchDelete Name [All]/&gt;</code>: This will delete the tag "Name". "All" specifies if all matching tags should be deleted instead of only the first one, by default it is "false".</li>
</ul>

If the tag specified in "Name" does not exist, the patch will be ignored and this will be logged.