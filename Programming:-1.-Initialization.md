Initializing StormForge has two way depends on what you want to do.
# 1. Initializing with setting structure
This is the easiest way to initialize StrormForge. Just fill out EngineInitParam structure and call Engine::Start with init parameter. Initialization structure has default parameters make the system work. However, you may want to change values according to your purpose.
See EngineInitParam in SFEngine.h for more detail

You can add your custom component after Engine start.

# 1. Initializing with component registration
For fully custom initialization, you can do every thing in Engine::Start and Engine::RegisterBasicComponents by yourself.
Mostly you wouldn't want that, but in case you want to switch any component provided, you should initialize the engine by yourself.
Note that Engine::GetInstance()->InitializeComponents() should be called after adding all components, and 
EngineTask_Terminate should be run&waited before you call Engine::GetInstance()->DeinitializeComponents() and Engine::GetInstance()->ClearComponents(). EngineTask_Terminate task will terminate thing running on the other thread.



