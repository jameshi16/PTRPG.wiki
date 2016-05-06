# What do I need to script?
You might be surprised to know, but all you need is a text editor, like Notepad++ to be able to script in this game.
Scripting for this game is extremely special, and it will be unlike scripting in many other games.

# How do I start?
Always, no matter what script you are writing for, start with declaring dependency.as.
`#include "dependency.as"`

This will give you access to scripting for the game.

Now, this step is extremely crucial. Productivity Text RPG will read the very first function you write in the script as the loading function.

    void jameshi16-DestroyTheWorld()
    {
        //Do loading stuff
    }

Scripts with the same loading function and same class names will cause errors in both the scripts. Therefore, it is extremely important to use a function name **and** class name that no one will use.
One example is to incorporate your name into the function name.

Now, we write your script class. For example, we want to expand on an event:

    class EventDestoryTheWorld : EventASScript
    {
       int ExecuteEvent (Game @game)
         {
            game.player.setPlayerName("World is destoryed");
         }
    bool canExecute (Game @game) { return true; }
    }


In this case, to load this class, you will need to modify your loading function to:

    void jameshi16-DestroyTheWorld()
    {
      EventDestoryTheWorld edtw;
      edtw.AddToGame();
    }


As you can see, I did an .AddToGame() to the object edtw I created. This is why loading functions are important, because it is how the Text RPG is able to register new objects.