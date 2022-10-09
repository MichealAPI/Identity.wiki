# Introduction
[Identity](https://builtbybit.com/resources/identity.24985/) is a useful Minecraft plug-in for creating Identity with last name, first name, gender, and age.
We will learn a few fundamentals in order to begin customizing our experience as much as possible.

# How do the colors work?
To begin, let's look at how to use colours.
They are entirely based on MiniMessage, so I recommend reading the [MiniMessage wiki](https://docs.adventure.kyori.net/minimessage/format.html) on how to use them. There is also included a link below that will allow you to test the different colour formats without having to reload the plug-in ([here](https://webui.adventure.kyori.net/)).

## Inventory customization
Identity's inventories are all structured in a fully configurable and easy-to-understand manner.

#### Format

```yaml
{SLOT}:
  action: {ACTION}
  material: {MATERIAL}
  custom-model-data: {CUSTOM_MODEL_DATA}
  texture: {HEAD_TEXTURE}
  name: {DISPLAYNAME}
  lore:
    - "lore line..."
    - "lore line..."
    - ...
```
The actions that occur when you click serve to interact with the setup, are predefined and can be utilized in inventories relating to them:

1. **ADD_AGE** _(+1 to the value of age)_
1. **REMOVE_AGE** _(-1 to the value of age)_
1. **CONFIRM_AGE** _(Confirms the selected age)_
1. **ENTER_NAME** _(Starts the name setup process)_
1. **FEMALE** _(Selects female gender)_
1. **MALE** _(Selects male gender)_
1. **NONBINARY** _(Selects nonbinary gender)_
1. **NONE**

If the material is **CUSTOM_HEAD**, then a texture value for a custom head is required.
To get these, go to https://minecraft-heads.com/custom-heads and, once there, click on the head that you desire, scroll down to the "**Minecraft URL**" field and enter that value into the config. 

#### Example

```yaml
0:
  action: ADD_AGE
  material: "CUSTOM_HEAD"
  custom-model-data: 10030
  texture: "b056bc1244fcff99344f12aba42ac23fee6ef6e3351d27d273c1572531f"
  name: "<green><bold>Click to add <gray>(+1)"
  lore:
    - "<gray>Click to add a year"
```

# How do Post-Commands and Gender-Commands work?
Post-commands and Gender-Commands are commands that are executed at the end of the setup process; gender commands are initiated based on the gender that was selected.

#### Post-Commands format
```yaml
post-process:
  commands:
    {YOUR_COMMAND_NAME}:
      executor: {EXECUTOR} #PLAYER, CONSOLE
      command: "{YOUR_COMMAND}" #You can use the placeholders **{X} {Y} {Z}** for the player's coordinates and **{PLAYER}** for the player's name. 
```


#### (Settings.yml - Example)
```yaml
post-process:
  commands:
    heal-command:
      executor: CONSOLE
      command: "/heal {PLAYER}"

```


#### Gender-Commands format
```yaml
post-process:
  gender-commands:
    {GENDER_NAME}: #Gender name can be male, female & non-binary.
      executor: {EXECUTOR} #PLAYER, CONSOLE
      command: "{YOUR_COMMAND}" #You can use the placeholders **{X} {Y} {Z}** for the player's coordinates and **{PLAYER}** for the player's name. 
```

#### (Settings.yml - Example)
```yaml
post-process:
  gender-commands:
    non-binary:
      executor: CONSOLE
      command: "/heal {PLAYER}" 
```

# Per-Age-Item
A frequently asked question is how I set a specific item in the GUI for each age during setup.
So here's an example, along with the format:

#### Format (Into settings.yml)
```yaml
inventories:
  age:
    data:
      per-age-item:
        {AGE}:
          custom-model-data: {CUSTOM_MODEL_DATA}
          material: {MATERIAL}
          name: {DISPLAYNAME}
          lore:
            - "lore line..."
            - "lore line..."
            - ...
```

#### Example (From settings.yml)
```yaml
inventories:
  age:
    data:
      per-age-item:
        25:
          custom-model-data: 10038
          material: PAPER
          name: "<green>Click to confirm (%actualage%)"
          lore:
            - "<gray>This is your age, click to confirm."
```

#API
The ability to use an **API** is one of the most useful features of this plug-in.
Add Identity.jar to your project as a library and you're ready to go.

### Methods

```java

     /**
     * If the player's data exists, return a new Person object with the player's name, gender, and age.
     *
     * @param uuid The UUID of the player you want to get the identity of.
     * @return A Person object.
     */

    public Person getUserIdentity(UUID uuid);

     /**
     * If the player's data exists, return a new Person object with the player's name, gender, and age.
     *
     * @param playerName The name of the player you want to get the identity of.
     * @return A Person object.
     */
  
    public Person getUserIdentity(String playerName); **(Deprecated)**
```


#### Example Usage
```java
    @Override
    public void onEnable() {
        if(Bukkit.getPluginManager().getPlugin("Identity").isEnabled()) {
            Identity identity = (Identity) Bukkit.getPluginManager().getPlugin("Identity");
            Person person = identity.getAPI().getUserIdentity("Drago903");
            System.out.println(
                      "Name: " + person.getName()
                    + " Gender: " + person.getGender()
                    + " Age: " + person.getAge());
        }
    }
```
 
 

 






 





 

