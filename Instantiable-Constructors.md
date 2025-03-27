<h3>Description</h3>
<b>Instantiable Constructors</b> are <a href="https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm">Script Assets</a>, with code configuring <a href="https://github.com/Mtax-Development/GML-Instantiable-Constructors/wiki/Blueprint-Objects"><i>Blueprint Objects</i></a>, managing their <a href="https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Instances/Instances.htm">Instances</a> and containing <a href="https://github.com/Mtax-Development/GML-Instantiable-Constructors/wiki/Event-Methods"><i>Event Methods</i></a> they are supplied with. Each <b>Instantiable Constructor</b> either is or <a href="https://manual.gamemaker.io/monthly/en/index.htm?#t=GameMaker_Language%2FGML_Overview%2FStructs.htm&rhsearch=Inheritance&rhhlterm=Inheritance">inherits</a> the <code>Instance</code> constructor, which contains primary properties and <a href="https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm">methods</a> used in their operations, each described below.
<br>
<br>
Each <b>Instantiable Constructor</b> can only have one <a href="https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Instances/Instances.htm">Instance</a> instantiated at a time. To operate multiple <a href="https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Instances/Instances.htm">Instances</a>, it needs to be constructed and instantiated again.
<hr>

<h3>Specification</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Destruction</b></div></td>
        <td><div align="center"><b>Elements</b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code>destroyInstance()</code></div></td>
        <td><div align="center">None</div></td>
    </tr>
</table>
<hr>

<h3>Properties</h3>
<table>
    <tr>
        <td><div align="center"><b>Name</b></div></td>
        <td><div align="center"><b>Type</b></div></td>
        <td><div align="center"><b>Default</b></div></td>
        <td><div align="center"><b>Modifiable</b></div></td>
        <td><div align="center"><b>Description</b></div></td>
    </tr>
    <tr>
        <td><div align="center">object</div></td>
        <td><div align="center"><code>{<a href="https://github.com/Mtax-Development/GML-OOP/wiki/Overview#data-type-listing">handle:asset_object</a>}</code></div></td>
        <td><div align="center"><code>Object</code></div></td>
        <td><div align="center">Yes</div></td>
        <td><div align="center">An <a href="https://manual.gamemaker.io/monthly/en/Quick_Start_Guide/Objects_And_Instances.htm">Object Asset</a>, the <a href="https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Instances/Instances.htm">Instance</a> of which will be created and operated by this constructor.</div></td>
    </tr>
    <tr>
        <td><div align="center">instance</div></td>
        <td><div align="center"><code>{<a href="https://github.com/Mtax-Development/GML-OOP/wiki/Overview#data-type-listing">handle:instance</a>|<a href="https://github.com/Mtax-Development/GML-OOP/wiki/Overview#data-type-listing">undefined</a>}</code></div></td>
        <td><div align="center"><code>undefined</code></div></td>
        <td><div align="center">No</div></td>
        <td><div align="center">Reference to the <a href="https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Instances/Instances.htm">Instance</a> operated by this constructor after it is created.</div></td>
    </tr>
    <tr>
        <td><div align="center">priority</div></td>
        <td><div align="center"><code>{<a href="https://github.com/Mtax-Development/GML-OOP/wiki/Overview#data-type-listing">int</a>}</code></div></td>
        <td><div align="center"><code>10</code></div></td>
        <td><div align="center">Yes</div></td>
        <td><div align="center">The order in which repeatable events are executed by the <a href="https://github.com/Mtax-Development/GML-Instantiable-Constructors/wiki/Event-Queue"><i>Event Queue</i></a>. The lower the number, the earlier it is executed during appropriate <a href="https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Object_Events.htm">Event</a>. The number <code>0</code> is implied to be the lowest value applicable and hence, the highest priority.</div></td>
    </tr>
    <tr>
        <td><div align="center">stepEventQueue</div></td>
        <td><div align="center"><code>{<a href="https://github.com/Mtax-Development/GML-OOP/wiki/PriorityQueue">Priority Queue</a>}</code></div></td>
        <td><div align="center"><code><a href="https://github.com/Mtax-Development/GML-Instantiable-Constructors/wiki/Event-Queue">Event Queue</a>.<a href="https://github.com/Mtax-Development/GML-Instantiable-Constructors/wiki/Event-Queue#Variables">step</a></code></div></td>
        <td><div align="center">Yes</div></td>
        <td><div align="center">The <a href="https://github.com/Mtax-Development/GML-OOP/wiki/PriorityQueue">Priority Queue</a> of the <a href="https://github.com/Mtax-Development/GML-Instantiable-Constructors/wiki/Event-Queue"><i>Event Queue</i></a> into which the <a href="https://github.com/Mtax-Development/GML-Instantiable-Constructors/wiki/Event-Methods"><i>Event Method</i></a> of the <code>Step</code> <a href="https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Object_Events.htm">Event</a> will be submitted, causing it to execute either only after a <a href="https://github.com/Mtax-Development/GML-Instantiable-Constructors/wiki/Event-Queue">frame cycle</a> is finished or every frame.</div></td>
    </tr>
</table>
<hr>

<h3>Methods</h3>
<table>
    <tr>
        <td><div align="center"><b>Name</b></div></td>
        <td><div align="center"><b>Type</b></div></td>
		<td><div align="center"><b>Arguments</b></div></td>
        <td><div align="center"><b>Returns</b></div></td>
        <td><div align="center"><b>Description</b></div></td>
    </tr>
	<tr>
        <td><div align="center">Various <a href="https://github.com/Mtax-Development/GML-Instantiable-Constructors/wiki/Event-Methods"><i>Event Methods</i></a></div></td>
        <td><div align="center"><code>{<a href="https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm">method</a>|<a href="https://github.com/Mtax-Development/GML-Development-Toolbox/blob/master/scripts/null/null.gml">function:null</a>()}</code></div></td>
        <td><div align="center"><code>createEvent</code>: <code>{<a href="https://github.com/Mtax-Development/GML-OOP/wiki/Overview#data-type-listing">any</a>}...</code><br>Other: None.</div></td>
        <td><div align="center">Not applicable.</div></td>
        <td><div align="center">The function to execute by the <a href="https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Instances/Instances.htm">Instance</a> of <code>object</code> during its <a href="https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Object_Events.htm">Event</a>. This execution will be attempted every time that <a href="https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Object_Events.htm">Event</a> executes, so it should refer to an <a= href="https://github.com/Mtax-Development/GML-Development-Toolbox/blob/master/scripts/null/null.gml">empty function</a> when nothing is intended to be executed.</div></td>
    </tr>
	<tr>
        <td><div align="center">getBaseInstanceData()</div></td>
        <td><div align="center"><code>{<a href="https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm">method</a>}</code></div></td>
        <td><div align="center">None.</div></td>
        <td><div align="center"><code>{<a href="https://github.com/Mtax-Development/GML-OOP/wiki/Overview#data-type-listing">struct</a>}</code></td>
        <td><div align="center">Returns a struct containing properties added or <a href="https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Instances/Instance_Variables/Instance_Variables.htm">Built-In Instance Variables</a> configured in the <a href="https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Instances/Instances.htm">Instance</a> created when <code>createInstance()</code> is called. At minimum, this struct must contain the reference to this constructor in its <code>base</code> property.</div></td>
    </tr>
	<tr>
        <td><div align="center">createInstance()</div></td>
        <td><div align="center"><code>{<a href="https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm">method</a>}</code></div></td>
        <td><div align="center"><code>argument? {<a href="https://github.com/Mtax-Development/GML-OOP/wiki/Overview#data-type-listing">any</a>|<a href="https://github.com/Mtax-Development/GML-OOP/wiki/Overview#data-type-listing">any[]</a>}</code><br><code>location? {<a href="https://github.com/Mtax-Development/GML-OOP/wiki/Vector2">Vector2</a>}</code><br><code>added_data?... {<a href="https://github.com/Mtax-Development/GML-OOP/wiki/Overview#data-type-listing">struct</a>}</code></div></td>
        <td><div align="center"><code>{<a href="https://github.com/Mtax-Development/GML-OOP/wiki/Overview#data-type-listing">handle:instance</a>} | On error: {<a href="Overview#data-type-listing">noone</a>}</code></div></td>
        <td><div align="center">Instantiates this constructor by creating an <a href="https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Instances/Instances.htm">Instance</a> of <code>object</code> at specified location with variables added or configured from any number of specified <a href="https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm">structs</a>.</div></td>
    </tr>
	<tr>
        <td><div align="center">destroyInstance()</div></td>
        <td><div align="center"><code>{<a href="https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm">method</a>}</code></div></td>
        <td><div align="center">None.</div></td>
        <td><div align="center"><code>{<a href="https://github.com/Mtax-Development/GML-OOP/wiki/Overview#data-type-listing">undefined</a>}</code></div></td>
        <td><div align="center">Uses <code><a href="https://github.com/Mtax-Development/GML-Instantiable-Constructors/wiki/Event-Queue">Event Queue</a>.<a href="https://github.com/Mtax-Development/GML-Instantiable-Constructors/wiki/Event-Queue#Variables">instanceLayer</a></code> to <a href="https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Instances/instance_destroy.htm">destroy</a> the <a href="https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Instances/Instances.htm">Instance</a> referred to by the <code>instance</code> property and sets it to <code><a href="https://github.com/Mtax-Development/GML-OOP/wiki/Overview#data-type-listing">undefined</a></code>.</div></td>
    </tr>
</table>
<hr>

<h3>Implementing additional Instantiable Constructors</h3>
1. Create a new <a href="https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Scripts.htm">Script Asset</a> and name it using the same name pattern as <a href="https://github.com/Mtax-Development/GML-Instantiable-Constructors/wiki/Blueprint-Objects"><i>Blueprint Object</i></a> that will use it.<br>
2. In the <a href="https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Scripts.htm">Script Asset</a> code, <a href="https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm#constr">declare a constructor</a> that <a href="https://manual.gamemaker.io/monthly/en/index.htm?#t=GameMaker_Language%2FGML_Overview%2FStructs.htm&rhsearch=Inheritance&rhhlterm=Inheritance">inherits</a> <code>Instance</code> constructor.<br>
3. <a href="https://github.com/Mtax-Development/GML-Instantiable-Constructors/wiki/Blueprint-Objects#Implementing-additional-Blueprint- Objects">Implement the <i>Blueprint Object</i></a> and declare a <a href="https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Functions/Static_Variables.htm"><b>static</b></a> <code>object</code> property with a value referring to its <a href="https://manual.gamemaker.io/monthly/en/Quick_Start_Guide/Objects_And_Instances.htm">Object Asset</a>.<br>
4. Add <a href="https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Functions/Static_Variables.htm"><b>static</b></a> <a href="https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm">methods</a> with names of events that its <a href="https://github.com/Mtax-Development/GML-Instantiable-Constructors/wiki/Blueprint-Objects"><i>Blueprint Object</i></a> will operate, that were not <a href="https://manual.gamemaker.io/monthly/en/index.htm?#t=GameMaker_Language%2FGML_Overview%2FStructs.htm&rhsearch=Inheritance&rhhlterm=Inheritance">inherited</a> from <code>Instance</code>, assigning their default value to <code><a href="https://github.com/Mtax-Development/GML-Development-Toolbox/blob/master/scripts/null/null.gml">null</a></code>.
<br>
<br>
After performing above steps, the <b>Instantiable Constructor</b> is functional and can be configured further, such a by declaring <a href="#Properties">modifiable properties</a> with changed values or declaring a <a href="https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Functions/Static_Variables.htm"><b>static</b></a> <code>getBaseInstanceData()</code> <a href="https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm">method</a>, which would add or change the variables of the <a href="https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Instances/Instances.htm">Instance</a>. Then, it can be <a href="https://manual.gamemaker.io/monthly/en/index.htm?#t=GameMaker_Language%2FGML_Overview%2FStructs.htm&rhsearch=Inheritance&rhhlterm=Inheritance">inherited</a> by <a href="https://github.com/Mtax-Development/GML-Instantiable-Constructors/wiki/Constructors-inheriting-Instantiable-Constructors"><i>Constructors inheriting Instantiable Constructors</i></a>.
