# 2 - The API

This section will go into smallest of the details about the actual usage of this API. Before we start discussing anything else, there is an important thing you have to know beforehand. As all of you might already have guessed, CAS is integrated into basic OOP implementation. The OOP module of CAS is very similar to the way OOP in Python is. That means that there isn't a dedicated way to declare a static, private, protected or public fields. Instead, everything is much more basic. If the field of the instance starts with an underscore (_), that means that this field is meant to be private and you shouldn't touch it (even though, nothing restricts you from actually changing it). Due to almost everything in this module being integrated into OOP, whenever you encounter a variable starting with an underscore, it's probably best that you don't touch it. Instead, use setter and getter methods if those are available.

In the first section, we will cover the OOP module in a more detailed way.

## 2.1 - OOP Module

This subsection assumes that you have a basic understanding of the OOP. If you don't, [read about it here](https://en.wikipedia.org/wiki/Object-oriented_programming). Now that that's done, let's get right into it.

The OOP module of CAS actually consists of only a single Lua function, called `cas.class`. This function returns a _class_. A class is actually just a table with a few Lua metatable implementations. Upon creation, the class has only one compulsory static method, which is `new`. As obvious as it might sound, the `new` method returns an instance of said class. After the creation of the class, you can declare a constructor and/or a destructor for it. The constructor is an instance method which gets executed whenever the instance was actually instantiated. The arguments passed to the `new` method get passed to the constructor. The destructor is also an instance method, but it runs whenever the instance was garbage-collected.

This OOP module also supports inheritance. The `cas.class` function can actually take a single argument. If you pass another class as an argument to the `cas.class` function, then the newly created class will inherit all the properties of the passed class. All children get an instance field `super`, which is used to access the values of the parent class. The `super` field can actually be called as a method, in that case, the constructor of the parent class will be called. It can also be used as a table, in which case it will access the properties of the parent class.

Well, that pretty much sums it up. But even then, I'll show you a practical example of how to use it. Let's say that we want to create an RPG mod and we are working on the enemies players can fight. What the enemy usually has? Well, first and foremost, it has to be located somewhere on the map, so that means that a monster has to have a position. We also want to limit the number of spawned enemies for performance reasons, that means that we'll need a static field which keeps track of the number of currently spawned enemies, and if the limit was reached, the script will restrict us from instantiating any more enemies. We want to have two enemies which have different sprites and amount of health, so we'll create a base class and make it the parent class for two different types of enemies.

    -- BASE CLASS
    baseEnemy = cas.class() -- Creating the class.
    
    baseEnemy.enemyCount = 0 -- Static field which keeps track of the number of enemies.
    
    function baseEnemy:constructor(x, y)
        if baseEnemy.enemyCount >= 10 then
            error("Enemy limit was reached!", 2)
        end

        self._x = x
        self._y = y

        baseEnemy.enemyCount = baseEnemy.enemyCount + 1
    end
    
    function baseEnemy:destructor()
        baseEnemy.enemyCount = baseEnemy.enemyCount - 1
    end

    -- CHILDREN

    -- EVIL CHICKEN
    evilChicken = cas.class(baseEnemy) -- Creating class and inherit properties from the base enemy class.
    
    function evilChicken:constructor(x, y)
        self:super(x, y)

        self._health = 200
        self._imagePath = "gfx/enemies/evil_chicken.png" 
    end
    
    -- EVIL BOB
    evilBob = cas.class(baseEnemy)

    function evilBob:constructor(x, y)
        self:super(x, y)

        self._health = 300
        self._imagePath = "gfx/enemies/bob_the_cat.png"
    end

So, in the code above, we have created the base class for our enemies. After that, we declared a static field which keeps track of the spawned enemies. For the constructor, we take in the position of the soon-to-be-spawned enemy. In the constructor, we check if the count of spawned enemies does not exceed the limit, if it does, then abort the instantiation by throwing an error. After that, we declare private fields of the instance. These fields represent the position of the enemy. Note that, again, a property starting with an underscore (_) is a sign to yourself as well as the possible developers in your team that this property is private and should not be messed with. Now that we got our positional fields declared, we increase the overall count of the enemies by 1. In the destructor (which is called upon garbage collection), we decrease the overall count of the enemies by 1.

Both of the following classes inherit properties of the base class. In the constructors of these classes, the first thing we do is calling the constructors of the parent class, that way we set up the current classes without needing to re-write everything written in the base class. After that, we give them different health and paths to the images of the enemies themselves. So every derived class now has the position, health and path to the image, the check for the enemy limit happens aswell (because the constructor of the parent was called).