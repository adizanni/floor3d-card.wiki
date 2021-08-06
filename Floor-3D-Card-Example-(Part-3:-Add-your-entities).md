# Part 3: Add your entities

## Pre-requisite

You have created the card according to Wiki Floor 3D Card Example Part 1 and Part 2

## Add entities

Identify the object in the model to which you  want to bind your entity.

Enter in Edit mode in the view and double click the identified object.

![](https://user-images.githubusercontent.com/35622920/128534063-68d49d25-f8a4-46aa-ad30-270eb0e2c1b5.png) 

In this case we selected the hanging light in the Kitchen. The object id is:

```
Hanging_light_1
```

Once you have identified the object it is time to bind the entity

### Light entity

Identify a light or switch entity in Home Assistant

![](https://user-images.githubusercontent.com/35622920/128534591-5ea77c20-38f8-4641-85b6-e1837541bffc.png)

In this case:

```
switch.lumi_lumi_plug_c5eb0d01_on_off
```

Proceed to the configuration:

![](https://user-images.githubusercontent.com/35622920/128535110-59e91af1-f62e-4019-bfa4-a3308c97e8c7.png)

this is the resulting Yaml code:

```yaml
entities:
  - entity: switch.lumi_lumi_plug_c5eb0d01_on_off
    type3d: light
    object_id: Hanging_light_1
    light:
      lumens: '300'
```

Light switched off:

![](https://user-images.githubusercontent.com/35622920/128535633-f9e298bb-baff-4e0c-9f87-476b3962ac73.png)

Light switched on:

![](https://user-images.githubusercontent.com/35622920/128535632-f3354bd0-58f6-41d0-a170-627d22fd7fba.png)



