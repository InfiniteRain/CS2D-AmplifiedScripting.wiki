# 1. Installation

In order to properly install this API, first of all, download it, then put the folder of the API into the folder you store you dependencies at (usually, the path of such folder looks something like `sys/lua/<project name>/lib/`). Then, in the main script, before doing anything else, you should load the module using the `require` function. It should look like that: `require("sys/lua/myProject/lib/CS2D-AmplifiedScripting")`. Now that the API is loaded, you have access to the `cas` table which holds everything this API has to offer. By the way, for future reference, CAS stands for **C**S2D **A**mplified **S**cripting.

# 2. Basic mod

So let's start out by writing our first little mod. If you don't want to waste your time on that, feel free to proceed to the next section for more detailed information. 

What is one of the simplest things to do in CS2D and what did everyone start off from? That's right, a shitty hat script. Let's try and make it not shitty, though.

First of all, of course, we have to load the CAS module, as shown above.

    require("sys/lua/hats/lib/CS2D-AmplifiedScripting")

My own style of coding usually dictates that a mod should have one global table sole purpose of which is to hold all the data about the mod. That means everything, including functions, variables, hooks and whatever else goes there. Let's call it `hats`, a simple name for a simple mod. The first thing to put there would be the list of hats, using which we can easily add/remove hats without any hassle. Since menu can only support only 9 buttons, it will limit the maximum number of hats to 9. We _could_ create an infinitely expanding menu, but it's too much work for a simple script.

Also, we need a player data table so that we have somewhere to hold the information about the current hat. We also need a table to hold the instances of hooks at. Let's just call them `player` and `hook`.


    hats = { -- Global table.
        -- The list of available hats.
        list = {
            {name = "No hat"},
            {name = "Umbrella", path = "gfx/hats/umbrella.png"},
            {name = "Party hat", path = "gfx/hats/partyhat.png"},
            {name = "Pirate hat", path = "gfx/hats/piratehat.png"}
        },
        
        -- The table which holds the data about players.
        player = {},
        
        -- The table which holds the hook instances.
        hook = {}
    }

So, as you can see, within the hat list above, `name` represents the name of the hat (obviously), which will be displayed in the hat menu, `path` represents the path to the image file. What is important, is that if the hat won't have the image path, then it will count as no hat.

Now we need to create a new table within `hats.player` whenever a player joins the server and then clear the said table when the player leaves the server. We'll need to use `join` and `leave` hooks.

    local joinHook = function(player)
        -- Adding a new player entry into the player data table.
        hats.player[player] = {
            hat = 1,
            image = false
        }
    end
    
    local leaveHook = function(player)
        -- Erasing the player entry from the player data table.
        hats.player[player] = nil
    end

In the player data table, field `hat` will represent the ID of the hat player uses. The `image` field will hold the instance of the image of the hat.

Above we just declared local functions and did nothing to them. Now that we have them declared, we have to hook them to appropriate hooks. That's where the features of CAS kick in.

    hats.hook.join = cas.hook.new("join", joinHook)
    hats.hook.leave = cas.hook.new("leave", leaveHook)

First of all, every class in CAS has a `new` static method which returns a fresh instance of said class. Second of all, what we did here, is _created two instances of cas.hook class_ and passed two arguments to the constructor of said class. The first argument is the type of hook, as in when the hooked function will execute. `join` executes whenever a player joins the server, while `leave` executes whenever a player leaves it. The second argument takes in a function which becomes a hooked function. Note that "player" in the hooked function will not represent a numeric ID of that player, but instead, an instance which you can manipulate from the get-go, without needing anything too complicated. 

Now that we have two instances of hook class, we can call their methods. For example, if we no longer need a hook we can free it by using its methods like that: `hats.hook.join:free()`, but since we need it, we won't be freeing it.

Now, let's create a function which shows the hat choice to the player.

    function hats.showSelection(player)
        local menuTable = {
            title = "Choose a hat",
            buttons = {}
        }

        for id, hat in pairs(hats.list) do
            table.insert(menuTable.buttons, 
                {
                    caption = hat.name, 
                    disabled = (hats.player[player].hat == id)
                })
        end
        
        player:openMenu(menuTable)
    end

In CAS, in order to open up a menu for a player, you don't pass a string which represents it. Instead, you pass a table which holds the information about the menu you wish to open for a player. Menu table has two mandatory fields, `title` and `buttons`. The `title` field represents the title of the menu (obviously) while the `buttons` represents the list of buttons which the said menu will have. The `buttons` field is a table which holds up to 9 tables within itself, these tables have one mandatory field, `caption`, which represents the caption the button will have. [Click here]() to learn more about the menu representing tables.

Okay, so the function will take an instance of `cas.player` as an argument, this is the player the menu will be opening for. Inside the function, we started off with creating the menu representing table, we added the title and the empty table of buttons, which we'll fill in the loop coming up next. This loop iterates over our list of hats and adds the buttons with the captions represented there. The last step for that function is to open the menu for the player. We accomplish it by using `openMenu` field of the player instance and passing the menu representing table to it. The button will be disabled if it represents the hat the player is already wearing.

Now, let's create a function which will be hooked to menu action so that we can get output from the menu that was opened to the player.

    local menuHook = function(player, title, button)
        if title == "Choose a hat" then
            if button >= 1 and button <= 9 then
                hats.player[player].hat = button
                
                if hats.player[player].image then
                    hats.player[player].image:free()
                end
                	
                if hats.list[hats.player[player].hat].path then
                    hats.player[player].image = cas.playerImage.new(hats.list[hats.player[player].hat].path, "top", player)
                else
                    hats.player[player].image = false
                end   
            end
        end
    end

    hats.hook.menu = cas.hook.new("menu", menuHook)

In this function, we check if the title of the menu is the title of the menu we need, which is `"Choose a hat"`. After that, we check if the pressed button is in the range of 1 to 9, so 0 (menu close) would not affect our hat. After all those checks happen, we set the player's hat ID to the one that was chosen. Then, if the player already has a hat image, free it. After that, we check if the hat with the said ID has a path to the hat image, if it has, then we overwrite the image field of the player with a new image of the chosen hat. If the hat with the said ID doesn't have a path to the hat image, then we simply dispose of the image instance of the player by setting it to false. To finish it all, we hook the function to the menu action.

Now that we are done with the menu, we'll need a way for the players to open it. We accomplish it by using the server action hook. 

    local serverAction = function(player, action)
        if action == 1 and player:getTeam() ~= 0 then
            hats.showSelection(player)
        end
    end
    
    hats.hook.serverAction = cas.hook.new("serveraction", serverAction)

This is self-explanatory. We simply check if the player has pressed the first server action (F2) and that he wasn't a spectator. Then, we open the menu. After all that, we hook the said function.

As we all know, images disappear on round restart, which means that we'll need to redraw the hats on round start. We will accomplish this by using start round hook.

    local startRound = function(mode)
        for _, player in pairs(cas.player.getLivingPlayers()) do
            if hats.player[player].hat then
                hats.player[player].image = cas.playerImage.new(hats.list[hats.player[player].hat].path, "top", player)
            end
        end
    end
    
    hats.hook.startRound = cas.hook.new("startround", startRound)

In this function, we iterate over all the living players and update their hat images, if they had a hat in the first place. Then we just hook the function start round action.

***
That's it! Our first little mod is now done! Was it not shitty? _Not necessarily._ We did get to know CAS a bit more intimately, though. Feel free to proceed to next sections in order to get more detailed information.

***
Full code: 

    require("sys/lua/hats/lib/CS2D-AmplifiedScripting")
    
    hats = { -- Global table.
        -- The list of available hats.
        list = {
            {name = "No hat"},
            {name = "Umbrella", path = "gfx/hats/umbrella.png"},
            {name = "Party hat", path = "gfx/hats/partyhat.png"},
            {name = "Pirate hat", path = "gfx/hats/piratehat.png"}
        },
        
        -- The table which holds the data about players.
        player = {},
        
        -- The table which holds the hook instances.
        hook = {}
    }
    
    local joinHook = function(player)
        -- Adding a new player entry into the player data table.
        hats.player[player] = {
            hat = 1,
            image = false
        }
    end
    
    local leaveHook = function(player)
        -- Erasing the player entry from the player data table.
        hats.player[player] = nil
    end
    
    hats.hook.join = cas.hook.new("join", joinHook)
    hats.hook.leave = cas.hook.new("leave", leaveHook)
    
    function hats.showSelection(player)
        local menuTable = {
            title = "Choose a hat",
            buttons = {}
        }

        for id, hat in pairs(hats.list) do
            table.insert(menuTable.buttons, 
                {
                    caption = hat.name, 
                    disabled = (hats.player[player].hat == id)
                })
        end
        
        player:openMenu(menuTable)
    end
    
    local menuHook = function(player, title, button)
        if title == "Choose a hat" then
            if button >= 1 and button <= 9 then
                hats.player[player].hat = button
                
                if hats.player[player].image then
                    hats.player[player].image:free()
                end
                	
                if hats.list[hats.player[player].hat].path then
                    hats.player[player].image = cas.playerImage.new(hats.list[hats.player[player].hat].path, "top", player)
                else
                    hats.player[player].image = false
                end   
            end
        end
    end

    hats.hook.menu = cas.hook.new("menu", menuHook)
    
    local serverAction = function(player, action)
        if action == 1 and player:getTeam() ~= 0 then
            hats.showSelection(player)
        end
    end
    
    hats.hook.serverAction = cas.hook.new("serveraction", serverAction)
    
    local startRound = function(mode)
        for _, player in pairs(cas.player.getLivingPlayers()) do
            if hats.player[player].hat then
                hats.player[player].image = cas.playerImage.new(hats.list[hats.player[player].hat].path, "top", player)
            end
        end
    end
    
    hats.hook.startRound = cas.hook.new("startround", startRound)