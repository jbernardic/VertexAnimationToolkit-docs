---
label: Spawn a crowd with Blueprints
icon: people
order: -4
---

# Spawn a crowd with Blueprints

For big crowds, a single **Vertex Animation Instanced Mesh** component draws every character. You add characters to it, move them and tell them what to play.

Each character in the crowd is called an **instance**. When you add one, you get back a number: its **Instance ID**. You use that number to move the character, change its animation or remove it.

## 1. Create a crowd Blueprint

1. In the Content Browser, right-click and choose **Blueprint Class > Actor**. Name it `BP_Crowd`.
2. Open it, click **Add** in the **Components** panel and add a **Vertex Animation Instanced Mesh**.
3. Select the new component and set **Animation Set** to `VAT_Zombie`.

![A Vertex Animation Instanced Mesh component with its Animation Set](../images/get-started/crowd-component.png)

## 2. Spawn characters

In the **Event Graph**, after **Event BeginPlay**:

1. Add a **For Loop** from 0 to 99.
2. In the loop, call **Add Instance** on the crowd component. Give it a transform with each character's location and tick **World Space**.
3. Call **Play Section** with the returned **Instance ID** and a section name, such as `Walk`. Tick **Random Start** so the characters don't move in sync.
4. Add the Instance ID to an array variable called `CrowdIds`. You'll need it to move the characters.

![The BeginPlay graph that spawns 100 characters](../images/get-started/spawn-graph.png)

Drag `BP_Crowd` into your level and press **Play**. You'll see 100 walking characters.

![A hundred characters in game](../images/get-started/crowd-in-game.png)

## 3. Move them

On **Event Tick**, call **Move Instances** with your `CrowdIds` array and an array of new transforms, one per character. Tick **World Space**.

![Moving the crowd every frame](../images/get-started/move-graph.png)

## 4. Change animations and remove characters

| To... | Call |
|---|---|
| Switch to another animation | **Play Section** |
| Play an attack or another one-off action | **Play Montage** |
| Remove one character | **Remove Instance** |
| Remove everyone | **Clear Instances** |

==- Prefer C++?
Add `VertexAnimationToolkitRuntime` to your module's dependencies, then:

```cpp
#include "VertexAnimationInstancedMesh.h"

// In your actor's header
UPROPERTY(VisibleAnywhere)
TObjectPtr<UVertexAnimationInstancedMesh> Crowd;

TArray<int32> CrowdIds;

// In the constructor
Crowd = CreateDefaultSubobject<UVertexAnimationInstancedMesh>(TEXT("Crowd"));
RootComponent = Crowd;

// In BeginPlay: spawn 100 walking characters on a grid
for (int32 Index = 0; Index < 100; ++Index)
{
    const FVector Location(Index % 10 * 200.0, Index / 10 * 200.0, 0.0);
    const int32 Id = Crowd->AddInstance(FTransform(Location), /*bWorldSpace*/ true);
    Crowd->PlaySection(Id, TEXT("Walk"), 0.0f, 1.0f, -1.0f, /*bRandomStart*/ true);
    CrowdIds.Add(Id);
}

// In Tick: move everyone at once
Crowd->MoveInstances(CrowdIds, NewTransforms, /*bWorldSpace*/ true);
```
===

## You did it

You baked a character, placed it in a level and spawned a crowd. Here's where to go next:

[!ref icon="package" text="Add animations and meshes to your bake"](../guides/01-bake_profile.md)
[!ref icon="play" text="Blend animations, play montages and react to events"](../guides/02-animations.md)
[!ref icon="paintbrush" text="Give each character its own colour"](../guides/03-materials.md)
