###  Here listed are all _(hopefully if I'm not a lazy twat)_ the engine-called events that can be hooked into.

***

Engine Hooks

* EngineInit
    * Trig: On engine initialisation [Engine::initialise]
    * Args: None

* EngineUpdate
    * Trig: Each engine update tick [Engine::update]
    * Args: None


* EngineStateChange
    * Trig: When the engine state changes [Engine::setState]
    * Args: 
        1. Previous state
        2. Current state
    