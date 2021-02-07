## Easy Guide to Permissions

If you haven't had to deal with permissions before, it can be a little daunting trying to figure things out. This guide is to help you setup Waygates alongside the popular permissions plugin LuckPerms.

## Step 1 - About Permissions

If you'd like to have an initial understanding as to what a permission is and how it relates to your Minecraft server, check out the Key Definitions of the [LuckPerms Usage Page](https://luckperms.net/wiki/Usage).

## Step 2 - Install LuckPerms

Download [Luckperms](https://www.spigotmc.org/resources/luckperms.28140/) using the provided link and install it into your Plugins Directory.

## Step 3 - Setup Your User

In the server console, run the command:

```
lp user <your username> permission set luckperms.* true
```

What we're doing here is asking LuckPerms to grant your user the permission `luckperms.*`, giving you full access to manage LuckPerms permissioning from inside Minecraft. Doing this inside Minecraft has the added benefit of autocomplete as we run our commands. (Note: Any commands run inside Minecraft needs a `/` before the command. So `lp` becomes `/lp` inside Minecraft chat)

## Step 4 - Setup For Players

Now you can setup players for the plugin. To do this, find the permissions you want to give players and add these to the `default` group. The `default` group is inherited by all users, so you won't have to do any additional setup.

If you would like a very basic setup, you can use:

```
lp group default permission set wg.player.global true
```

## Step 5 - Setup For Admin (optional)

If you have administrator users (or perhaps just for yourself), you can setup an `admin` group and assign this group elevated permissions.

Create the group:

```
lp creategroup admin
```

Then add yourself (and any other users) to this group, replacing usernames as needed.

```
lp user <your username> parent add admin
```

Finally, add the permissions to the group so you inherit them.

```
lg group admin permission set wg.admin
```