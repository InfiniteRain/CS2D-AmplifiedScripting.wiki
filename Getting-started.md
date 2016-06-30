# 1. Installation.

In order to properly install this API, first of all, download it, then put the folder of the API into the folder you store you dependencies at (usually, the path of such folder looks something like `sys/lua/<project name>/lib/`). Then, in the main script, before doing anything else, you should load the module using the `require` function. It should look like that: `require("sys/lua/myProject/lib/CS2D-AmplifiedScripting")`. Now that the API is loaded, you have access to the `cas` table which holds everything this API has to offer. By the way, for future reference, CAS stands for **C**S2D **A**mplified **S**cripting.

# 2. Basic usage.

So let's start out by writing our first little mod. What is one of the most simplest things to do in CS2D and what did everyone start off from? That's right, a shitty hat script. Let's try and make it not shitty, though.

First of all, of course, we have to load the CAS module, as shown above.

`require("sys/lua/hats/lib/CS2D-AmplifiedScripting")` 

My own style of coding usually dictates that a mod should have one global table sole purpose of which is to hold all the data about the mod. That means everything, including functions, variables, hooks and whatever else goes there. Let's call it `hats`, a simple name for a simple mod. The first thing to put there would be the list of hats, using which we can easily add/remove hats without any hassle. Since menu can only support only 9 buttons, it will limit the maximum number of hats to 9. We _could_ create an infinitely expanding menu, but it's too much work for a simple script.

Also, we need a data table so that we have somewhere to hold the information about the current hat at as well as a table to hold the instances of hooks at. Let's just call them `players` and `hook`.


    hats = { -- Global table.
        -- The list of available hats.
        list = {
            {name = "Umbrella", path = "gfx/hats/umbrella.png"},
            {name = "Party hat", path = "gfx/hats/partyhat.png"},
            {name = "Pirate hat", path = "gfx/hats/piratehat.png"}
        },
        
        -- The table which holds the data about players.
        player = {},
        
        -- The table which holds the hook instances.
        hook = {}
    }

So, as you can see, within the hat list above, `name` represents the name of the hat (obviously), which will be displayed in the hat menu, `path` represents the path to the image file. I think it's not hard to understand.

Now we need to create a new table within `hats.player` whenever a player joins the server, we need to clear said table as the player leaves the server, too. We'll need to use `join` and `leave` hooks.

    local joinHook = function(player)
        -- Adding a new player entry into the player data table.
        hats.player[player] = {
            hat = false,
            image = false
        }
    end
    
    local leaveHook = function(player)
        -- Erasing the player entry from the player data table.
        hats.player[player] = nil
    end

In the player data table, field `hat` will represent the ID of the hat player uses. If the player has no hat, then it is equaled to false. The `image` field will hold the instance of the image of hat.

Above we just declared local functions and did nothing to them. Now that we have them declared, we have to hook them to appropriate hooks. That's where the features of CAS kick in.

    hats.hook.join = cas.hook.new("join", joinHook)
    hats.hook.leave = cas.hook.new("leave", leaveHook)

First of all, every class in CAS has a `new` static method which returns a fresh instance of said class. Second of all, what we did here, is _created two instances of cas.hook class_ and passed two arguments to the constructor of said class. The first argument is the type of hook, as in when the hooked function will execute. `join` executes whenever a player joins the server, while `leave` executes whenever a player leaves it. The second argument takes in a function which becomes a hooked function. Note that "player" in the hooked function will not represent a numeric ID of that player, but instead, an instance which you can manipulate from the get-go, without needing anything too complicated. 

Now that we have two instances of hook class, we can call their methods. For example, if we no longer need a hook we can free it by using its methods like that: `hats.hook.join:free()`, but since we need it, we won't be freeing it.

Now, let's create a function which shows the hat choice to player.

    function hats.showSelection(player)
        local menuTable = {
            title = "Choose a hat",
            buttons = {}
        }

        for id, hat in pairs(hats.list) do
            table.insert(menuTable.buttons, 
                {
                    caption = hat.name, 
                    disabled = (hats.player[player].hat == id and true or false)
                })
        end
    end