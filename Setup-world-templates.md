#### How to set a template World?
Most users of WorldSystem don't want to use the standard worlds and want to add their own.  
In the following, I will explain how to do this.

### 1. Preparing
***
First, you need to put your Minecraft worlds that you want to use in `/plugins/WorldSystem/worldsources`.  
That is the folder, that WorldSystem uses for the templates.

![The worlds in right place](https://raw.githubusercontent.com/Argantiu/WorldSystem-Updated/refs/heads/v2.4.40/.github/worldtypes.png) 

In my example, I have two different worlds in that folder called `Flatmap` and `Watermap`.

### 2. Configuring
***
After we have done this, we have configured them so that WorldSystem can use them.  
Open the config.yml with a text-editor or like me in the terminal via nano.
```yml
#[...]
worldtemplates:
  multi_choose: false
  default: 'template_default'
  templates:
    1:
      name: 'template_default'
    2:
      name: 'another_template'
      permission: ws.template.another_template
      cost: 100
#[...]
```
Under `templates:` you can set template worlds.  
In my case, Flatmap & Watermap:
```yml
#[...]
worldtemplates:
  multi_choose: false
  default: 'template_default'
  templates:
    1:
      name: 'Flatmap'
    2:
      name: 'Watermap'
#[...]
```
After this, we can decide, whether the player is allowed to choose from the given templates.  
If you want your players to be allowed to choose the template change following:
```yml
#[...]
worldtemplates:
  multi_choose: true
#[...]
```

After we have done this, we are almost done.  
We only have to tell WorldSystem the default world, the player gets when `multichoose` is set to `false`.  
We just have to put the name of the world under the point default.
```yml
#[...]
worldtemplates:
  multi_choose: false
  default: 'Flatmap' # Only active if multi_choose: false
#[...]
```
After this, we are done and can reload our server to use the template worlds.
  
My config.yml with the given example:
```yml
#[...]
worldtemplates:
  multi_choose: true
  default: 'Flatmap'
  templates:
    1:
      name: 'Flatmap'
    2:
      name: 'Watermap'
      permission: ws.template.Watermap # Only players with permission have access
      cost: 100 # Player has to pay 100 (Needs Vault installed)
    3:
      name: 'OptionalMap'
#[...]
``` 

> [!NOTE]
> ###### - Put the worlds into worldsources folder  
> ###### - Put the names in the config.yml under the point templates.  
> ###### - Set multichoose in config.yml to true or false.  
> ###### - Set the default world name under the point default. 