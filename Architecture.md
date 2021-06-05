# Input
- Movement (cima, baixo, direita, esquerda)
- Direction Inputs
- Action
- SwapSkill

# CharacterState (enum) (BaseChar.cs)
    - None
    - Spawning
    - Alive
    - Dead

# IControllerChar (IControllerChar.cs)
- HandleInput()

# Abstract BaseChar (BaseChar.cs)
- int Life;
- int Speed;
- Skills[] skills;
- CharacterState State;

# Hero: BaseChar, IControllerChar (Hero.cs)
- 

# Enemy: BaseChar, IControllerChar
- EnemyType Type [Runner, Tank, SimpleRange, Poisoner]
- bool AiEnabled;
- HandleInput()

# Player: Mono (Player.cs)
- IControllerChar: MyChar
- JoyEnum JoysticketIndex;
- InputHandler()

# GameAppContext
- Player[] Players;
- AISystem: AISystem
- List<Alien> Aliens;

# AISystem
- List<Alien> Aliens;