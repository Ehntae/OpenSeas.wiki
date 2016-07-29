<h3>Here listed are all <i>(hopefully if I'm not a lazy twat)</i> the engine-called events that can be hooked into.</h3>


<br />
<h4>Engine Hooks</h4>


<h5>EngineInit</h5>
<ul>
	<li>Trig: On engine initialisation [Engine::initialise]</li>
	<li>Args: None</li>
</ul>
<br />


<h5>EngineUpdate</h5>
<ul>
	<li>Trig: Each engine update tick [Engine::update]</li>
	<li>Args: None</li>
</ul>
<br />


<h5>EngineStateChange</h5>
<ul>
	<li>Trig: When the engine state changes [Engine::setState]</li>
	<li>Args: 
		<ul>
			1. <a href="https://github.com/Aeomi/OpenSeas/wiki/Enums#engine-states-enginestates">ENUM Engine:STATES</a> : Previous state<br />
			2. <a href="https://github.com/Aeomi/OpenSeas/wiki/Enums#engine-states-enginestates">ENUM Engine:STATES</a> : New state
		</ul>
	</li>
</ul>
<br />


<h5>EngineQuitting</h5>
<ul>
	<li>Trig: When engine begins quit procedure [Engine::Quit]</li>
	<li>Args: None</li>
</ul>
<br />