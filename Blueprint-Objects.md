<h3>Description</h3>
<b>Blueprint Objects</b> are <a href="https://manual.gamemaker.io/monthly/en/Quick_Start_Guide/Objects_And_Instances.htm">Object Assets</a> with code operating <a href="https://github.com/Mtax-Development/GML-Instantiable-Constructors/wiki/Event-Methods"><i>Event Methods</i></a> from their respective <a href="https://github.com/Mtax-Development/GML-Instantiable-Constructors/wiki/Instantiable-Constructors"><i>Instantiable Constructors</i></a> when their <a href="https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Object_Events.htm">Events</a> execute. During execution of repeated <a href="https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Object_Events.htm">Events</a>, respective <a href="https://github.com/Mtax-Development/GML-Instantiable-Constructors/wiki/Event-Methods"><i>Event Methods</i></a> are submitted into the <a href="https://github.com/Mtax-Development/GML-Instantiable-Constructors/wiki/Event-Queue"><i>Event Queue</i></a>. In case of instant <a href="https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Object_Events.htm">Events</a>, they are executed immediately in the <a href="https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Language_Features/with.htm">scope</a> of their <a href="https://github.com/Mtax-Development/GML-Instantiable-Constructors/wiki/Instantiable-Constructors"><i>Instantiable Constructor</i></a>.  Each <b>Blueprint Object</b> either is or <a href="https://manual.gamemaker.io/monthly/en/index.htm?#t=GameMaker_Language%2FGML_Overview%2FStructs.htm&rhsearch=Inheritance&rhhlterm=Inheritance">inherits</a> the <code>Object</code> parent with its code, which operates instantiation and basic <code>Step</code>, <code>Draw</code> and <code>Clean Up</code> <a href="https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Object_Events.htm">Events</a>.
<hr>

<h3>Implementing additional Blueprint Objects</h3>
1. Create a new <a href="https://manual.gamemaker.io/monthly/en/Quick_Start_Guide/Objects_And_Instances.htm">Object Asset</a> and name it using the same name pattern as <a href="https://github.com/Mtax-Development/GML-Instantiable-Constructors/wiki/Instantiable-Constructors"><i>Instantiable Constructor</i></a> that will use it.<br>
2. Set <code>Object</code> as the parent of this newly created <a href="https://manual.gamemaker.io/monthly/en/Quick_Start_Guide/Objects_And_Instances.htm">Object Asset</a>.<br>
3. <a href="https://github.com/Mtax-Development/GML-Instantiable-Constructors/wiki/Instantiable-Constructors#Implementing-additional-Instantiable- Constructors">Implement the <i>Instantiable Constructor</i></a>.<br>
4. Add new <a href="https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Object_Events.htm">Events</a> or override existing ones to customize them, according to the code of its <a href="https://github.com/Mtax-Development/GML-Instantiable-Constructors/wiki/Instantiable-Constructors"><i>Instantiable Constructor</i></a> constructor:<br>

* If the <a href="https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Object_Events.htm">Event</a> is repeatable, fill its code with the following code pattern submitting an appropriate <a href="https://github.com/Mtax-Development/GML-Instantiable-Constructors/wiki/Event-Methods"><i>Event Method</i></a> into the <a href="https://github.com/Mtax-Development/GML-Instantiable-Constructors/wiki/Event-Queue"><i>Event Queue</i></a>:<br>
<pre>
EventQueue.<i>priorityQueueName</i>.add(base.priority, [base, base.<i>eventMethodName</i>]);
</pre>
* If the <a href="https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Object_Events.htm">Event</a> is instant, fill its code with the following code pattern to execute it in the <a href="https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Language_Features/with.htm">scope</a> of its <a href="https://github.com/Mtax-Development/GML-Instantiable-Constructors/wiki/Instantiable-Constructors"><i>Instantiable Constructor</i></a>:<br>
<pre>
with (base)
{
	<i>eventMethodName</i>();
}
</pre>
