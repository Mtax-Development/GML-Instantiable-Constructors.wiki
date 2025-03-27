<h3>Description</h3>
The <b>Event Queue</b> is an <a href="https://manual.gamemaker.io/monthly/en/Quick_Start_Guide/Objects_And_Instances.htm">Object Asset</a> with code operating <a href="https://github.com/Mtax-Development/GML-Instantiable-Constructors/wiki/Event%20Methods"><i>Event Methods</i></a> of repeated <a href="https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Object_Events.htm">Events</a> added by <a href="https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Instances/Instances.htm">Instances</a> of <a href="https://github.com/Mtax-Development/GML-Instantiable-Constructors/wiki/Instantiable%20Constructors"><i>Instantiable Constructors</i></a> to its <a href="https://github.com/Mtax-Development/GML-OOP/wiki/PriorityQueue">Priority Queues</a>, using their <a href="https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Language_Features/with.htm">scope</a>. A single instance of the <b>Event Queue</b> must be created during the runtime before any <a href="https://github.com/Mtax-Development/GML-Instantiable-Constructors/wiki/Instantiable%20Constructors"><i>Instantiable Constructors</i></a> are constructed. The <b>Event Queue</b> itself should execute its own <a href="https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Object_Events.htm">Events</a> after every other <a href="https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Instances/Instances.htm">Instance</a>, so that <a href="https://github.com/Mtax-Development/GML-Instantiable-Constructors/wiki/Event%20Methods"><i>Event Methods</i></a> are executed without a delay in the same frame they were submitted into it. As GameMaker appears to execute <a href="https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Instances/Instances.htm">Instance</a> code based on alphabetical order of names their <a href="https://manual.gamemaker.io/monthly/en/Quick_Start_Guide/Objects_And_Instances.htm">Object Assets</a> have, the actual name of the <b>Event Queue</b> <a href="https://manual.gamemaker.io/monthly/en/Quick_Start_Guide/Objects_And_Instances.htm">Object Asset</a> is <code>zzzzz_EventQueue</code>, prefixed with several symbols that are last in the alphabetical ordering. The code of this <a href="https://manual.gamemaker.io/monthly/en/Quick_Start_Guide/Objects_And_Instances.htm">Object Asset</a> declares a <a href="https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Variables/Constants.htm#h"><b>macro</b></a> allowing referring to it by the name <code>EventQueue</code>. This is the only <a href="https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Variables/Constants.htm#h"><b>macro</b></a> used in <b>GML Instantiable Constructors</b> framework.
<br>
<br>
The execution of <a href="https://github.com/Mtax-Development/GML-Instantiable-Constructors/wiki/Event%20Methods"><i>Event Methods</i></a> added into its <code>step</code> <a href="https://github.com/Mtax-Development/GML-OOP/wiki/PriorityQueue">Priority Queue</a> is divided into cycles based on <a href="https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/General_Game_Control/game_get_speed.htm">target frame rate</a> of the application. If it exceeds <code>60</code>, the content of <code>step</code> <a href="https://github.com/Mtax-Development/GML-OOP/wiki/PriorityQueue">Priority Queue</a> will not be executed every single frame, skipping execution in some frames in favor of a rate mimicking the amount of executions of <a href="https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/General_Game_Control/game_get_speed.htm">target frame rate</a> equaling <code>60</code>. Otherwise, if the <a href="https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/General_Game_Control/game_get_speed.htm">target frame rate</a> is <code>60</code> or less, the content of <code>step</code> <a href="https://github.com/Mtax-Development/GML-OOP/wiki/PriorityQueue">Priority Queue</a> will be executed every frame. The <code>everyStep</code> <a href="https://github.com/Mtax-Development/GML-OOP/wiki/PriorityQueue">Priority Queue</a> is not subjected to this behavior and is operated every frame. The <a href="https://github.com/Mtax-Development/GML-Instantiable-Constructors/wiki/Instantiable%20Constructors"><code>Instance</code></a> constructor and constructors inheriting it specify which of these <a href="https://github.com/Mtax-Development/GML-OOP/wiki/PriorityQueue">Priority Queues</a> they use through their <code><a href="https://github.com/Mtax-Development/GML-Instantiable-Constructors/wiki/Instantiable%20Constructors#Properties">stepEventQueue</a></code> <a href="https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Functions/Static_Variables.htm"><b>static</b></a> property.
<hr>

<h3>Specification</h3>
<table style="text_align:center;">
    <tr>
        <td><div align="center"><b>Destruction</b></div></td>
        <td><div align="center"><b>Elements</b></div></td>
    </tr>
    <tr>
        <td><div align="center"><code><a href="https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Instances/instance_destroy.htm">instance_destroy()</a></code></div></td>
        <td><div align="center">None</div></td>
    </tr>
</table>
<hr>

<h3>Variables</h3>
<table>
    <tr>
        <td><div align="center"><b>Name</b></div></td>
        <td><div align="center"><b>Type</b></div></td>
        <td><div align="center"><b>Default</b></div></td>
        <td><div align="center"><b>Modifiable</b></div></td>
        <td><div align="center"><b>Description</b></div></td>
    </tr>
    <tr>
        <td><div align="center">instanceLayer</div></td>
        <td><div align="center"><code>{<a href="https://github.com/Mtax-Development/GML-OOP/wiki/Layer">Layer</a>}</code></div></td>
        <td><div align="center"><code><a href="https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Instances/Instance_Variables/layer.htm">layer</a></code></div></td>
        <td><div align="center">Yes</div></td>
        <td><div align="center">Used by <a href="https://github.com/Mtax-Development/GML-Instantiable-Constructors/wiki/Instantiable%20Constructors"><code>Instance</code></a>.<code><a href="https://github.com/Mtax-Development/GML-Instantiable-Constructors/wiki/Instantiable%20Constructors">createInstance()</a></code> to instantiate <code><a href="https://github.com/Mtax-Development/GML-Instantiable-Constructors/wiki/Instantiable%20Constructors">Instance</a>.<a href="https://github.com/Mtax-Development/GML-Instantiable-Constructors/wiki/Instantiable%20Constructors#Properties">object</a></code>. By default, uses the <a href="https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Rooms/General_Layer_Functions/General_Layer_Functions.htm">layer</a> on which <b>EventQueue</b> was created on.</div></td>
    </tr>
    <tr>
        <td><div align="center">step</div></td>
        <td><div align="center"><code>{<a href="https://github.com/Mtax-Development/GML-OOP/wiki/PriorityQueue">PriorityQueue</a>}</code></div></td>
        <td><div align="center">Not applicable</div></td>
        <td><div align="center">Yes</div></td>
        <td><div align="center">Executes <a href="https://github.com/Mtax-Development/GML-Instantiable-Constructors/wiki/Event%20Methods"><i>Event Methods</i></a> it contains during a <code>Step</code> <a href="https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Object_Events.htm">Event</a> of the <b>EventQueue</b> if a cycle completed that frame.</div></td>
    </tr>
    <tr>
        <td><div align="center">draw</div></td>
        <td><div align="center"><code>{<a href="https://github.com/Mtax-Development/GML-OOP/wiki/PriorityQueue">PriorityQueue</a>}</code></div></td>
        <td><div align="center">Not applicable</div></td>
        <td><div align="center">Yes</div></td>
        <td><div align="center">Executes <a href="https://github.com/Mtax-Development/GML-Instantiable-Constructors/wiki/Event%20Methods"><i>Event Methods</i></a> it contains during every <code>Draw</code> <a href="https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Object_Events.htm">Event</a> of the <b>EventQueue</b> if its <code><a href="https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Instances/Instance_Variables/visible.htm">visible</a></code> <a href="https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Instances/Instance_Variables/Instance_Variables.htm">Built-In Instance Variable</a> is set to <code>true</code>.</td>
    </tr>
    <tr>
        <td><div align="center">drawGUI</div></td>
        <td><div align="center"><code>{<a href="https://github.com/Mtax-Development/GML-OOP/wiki/PriorityQueue">PriorityQueue</a>}</code></div></td>
        <td><div align="center">Not applicable</div></td>
        <td><div align="center">Yes</div></td>
	    <td><div align="center">Executes <a href="https://github.com/Mtax-Development/GML-Instantiable-Constructors/wiki/Event%20Methods"><i>Event Methods</i></a> it contains during every <code>Draw GUI</code> <a href="https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Object_Events.htm">Event</a> of the <b>EventQueue</b> if its <code><a href="https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Instances/Instance_Variables/visible.htm">visible</a></code> <a href="https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Instances/Instance_Variables/Instance_Variables.htm">Built-In Instance Variable</a> is set to <code>true</code>.</td>
    </tr>
    <tr>
        <td><div align="center">cycle</div></td>
        <td><div align="center"><code>{<a href="https://github.com/Mtax-Development/GML-OOP/wiki/Overview#data-type-listing">real</a>}</code></div></td>
        <td><div align="center"><code>1</code></div></td>
        <td><div align="center">No</div></td>
        <td><div align="center">States which part of the frame cycle is the current frame. Each frame, <code>60</code> divided by <a href="https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/General_Game_Control/game_get_speed.htm">target frame rate</a> is added to it. Then, If it equals or exceeds <code>1</code>, the content of <code>step</code> <a href="https://github.com/Mtax-Development/GML-OOP/wiki/PriorityQueue">PriorityQueue</a> is executed and the value becomes <code>0</code>.</td>
    </tr>
    <tr>
        <td><div align="center">frameIsStep</div></td>
        <td><div align="center"><code>{<a href="https://github.com/Mtax-Development/GML-OOP/wiki/Overview#data-type-listing">bool</a>}</code></div></td>
        <td><div align="center"><code>true</code></div></td>
        <td><div align="center">No</div></td>
        <td><div align="center">States whether the content of <code>step</code> <a href="https://github.com/Mtax-Development/GML-OOP/wiki/PriorityQueue">PriorityQueue</a> is executed this frame.</td>
    </tr>
</table>
