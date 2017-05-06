The game states are the diferent portions of the game, like the initial menu, the pause menu or the room game itself.

These scenes are classes that inherit from Engine::State::CState, this Class constructor has many virtual functions that has to be overwritten to make it compile.

States are stored in the /src/states folder, split into header (hpp)(the definition of the class and it's variables/objects/etc) and the implementation (cpp)

After creating a state, it has to be added into the Makefile STATES variable in order to compile it


The States are managed by the StateEngine, this class has a pool or stack of States, each tick, the methods of the state in the top of that stack will be triggered, it's possible to put new states in the stack, remove them or change the scene clearing the whole stack.


# STATES METHODS

### void Init();

This method is fired when the state is added to the States pool (right after Crunch.State.ChangeState()), its used to load the resources neeeded.

### void Cleanup();

This method is fired when the state is taken from the pool, after pop or ChangeState, it's used to free the resources.

### void Pause();

This method is fired when other State is pushed into the states pool right over the current one

### void Resume();

Fired when the state becomes the first on the states pool, after popping the states that were there before.

### void HandleEvents(Engine::State::CStateEngine* state);

Fired each tick, it's used to manage the events, the CStateEngine reference is passed as argument, this class has an event element (SDL_Event) that can be accessed using "state -> event"

### void Draw(Engine::State::CStateEngine* state);

Fired each tick, it's used to draw the scene

### void Update(Engine::State::CStateEngine *state);

Fired each tick, used to update the state (player position, etc)

### static TYPEOFTHESCENE* Instance();

This is the most important method, this method returns a reference to the class instance, states are singletones so this allows getting the instance by TYPEOFSCENE::Instance()

implemented like this:
```
static TYPEOFTHESCENE* Instance() {
      return &m_NAMEOFTHESCENE;
    }
```



# State Manager

States are managed by the CStateEngine class, instanced into the engine as Crunch.State.

This allows to load, unload or change the state, it has the following methods:

### void Init();

This method is fired when the engine is ready
                                                                                                 
### void Cleanup();                          

This method is fired when the engine stops
                                                                     
### void ChangeState(CState* state);

This method is used to clear the state pool and jump to other state, it takes a CState instance ([Read here](https://github.com/solarHunter/solarHunter/wiki/_new#static-typeofthescene-instance))

### void PushState(CState* state);    

This method pushes other state in the top of the states pool, this new state will be focused in the next tick. it takes a CState instance as stated above
                                                                           
### void PopState();                  

This method removes the state on the top of the pool, the next state (bellow) will be focused in the next tick.
                                                                            
### void HandleEvents();                                                                                       

This method gets the SDL events, evaluate the system ones and passes the other ones to the state on top of the stack
   
### void Update();                                                                                               

This method fires the Update method of the State in the top of the stack

### void Draw();                                                        

This method fires the Draw method of the State in teh top of the stack
                                        
### bool Running();  

This method checks if the game recieved a Quit()

### void Quit();

This method stops the loop, forcing the engine disposal and quiting the program