### 디폴드 한글 매뉴얼
자꾸 영어가 걸림돌이라 간단히 발번역을 해보았습니다. Defold에 관심있으신 다른 분들께도 도움이 되길 바랍니다.

[영어 원본 링크](http://www.defold.com/manuals/introduction/)

# 디폴드에 오신 것을 환영합니다.
Defold에 오신 것을 환영합니다. 이 메뉴얼은 Defold의 핵심 컨셉을 다루며, 가장 중요한 기능에 대한 개요를 알려드리려 합니다. 모든 설명은 간단하게 제공되며, 자세한 내용은 링크를 통해 확인 바랍니다.

## 철학적 개념

Defold는 단순함과 명료함을 철학으로 디자인 되었으며, 턴키(turn-key)방식의 생산 플랫폼이지만, 모든 것을 제작하는 도구는 아닙니다. 대신 우리는 Defold가 게임 제작자들에게 독창적인 비전을 실현할 수 있게끔 쉽고, 강력한 도구로서 힘을 실어 줄 수 있을 것으로 믿고 있습니다.

때로는 더 많은 작업이 들어갈 수도 있지만, 철학적 목표는 분명합니다. 준비된 솔루션이 완벽히 들어맞는 경우는 좀처럼 드물며 모든 게임 제작자들에게 정확하게 필요한 도구를 제공하는것은 어렵거나 불가능합니다.

당신이 경험있는 개발자라면, 아마 Defold의 핵심 컨셉을 쉽게 이해할 수 있을 것입니다. 하지만 심플함에도 불구하고 우리의 컨셉 일부는 당신이 처음 예상했던 것과는 다를 수 있으므로 주의깊게 읽어 주시기 바랍니다.

## 스크립트

스크립트는 게임 오브젝트의 동작을 정의하는 프로그램을 포함하고 있는 컴포넌트입니다. 스크립트를 이용하여 당신은 오브젝트들(플레이어나 다른 오브젝트들 까지도)이 어떻게 다양한 상호작용으로 반응 해야 하는지 등의 게임 규칙을 명시 할 수 있습니다. 모든 스크립트는 Lua(루아)로 프로그래밍 됩니다. Defold를 사용하기 위해서, 당신이나 당신의 팀원들은 Lua 프로그래밍을 공부할 필요가 있습니다. 더 많은 정보가 필요하면 디폴드의 Lua 문서를 읽어 보시기 바랍니다.

오브젝트간에 의사소통을 위해서 Defold는 Message passing(메세지 전달)을 통해 Lua를 확장합니다. 또한 Defold는 유용한 함수 라이브러리를 제공합니다.

예를 들어, 게임 오브젝트로부터 폭파 사운드를 내는데 필요한 Lua 코드는 다음과 같습니다. :

> msg.post("#explosion", "play_sound")

여기 "explosion"은 스크립트가 위치한 오브젝트의 사운드 컴포넌트 이름입니다. "play_sound"는 사운드 컴포넌트가 반응할 메세지입니다. 이것은 컴포넌트간 어떻게 소통하는지 Message passing의 간단한 예제입니다. 스크립팅 중에는 스크립트와 오브젝트 사이에 데이터는 공유되지 않습니다. 컴포넌트(스크립트를 포함한)는 오직 msg.post() 함수를 사용해서 메세지 전달에 의해 정보를 교환할 뿐입니다.

## 메세지

Components communicate with each other and other systems through message passing. Components also respond to a set of predefined messages that alter them or trigger specific actions. You send messages to hide graphics, play sounds or nudge physics objects. The engine also uses messages to notify components of events, for instance when physics shapes collide.

The message passing mechanism needs a recipient for each sent message. Therefore, everything in the game has an address, or an URL. Every game object and component has a unique URL which allows any two components in your app or game to send messages to each other.

See the Message passing documentation for an in depth explanation of how message passing works.

Factories

In some situations you cannot manually place all needed game objects in a collection, but you have to create the game objects dynamically, on the fly. For instance, a player might fire bullets and each shot should be dynamically spawned and sent off whenever the player presses the trigger. To create game objects dynamically (from a pre-allocated pool of objects), you use a factory component.

Factory
Defold provides two types of factories and you can read about them in the respective manual.

Factories
Collection factories
Collaboration

Most games are created as a collaborative effort between two or more people. We believe that the ability to work together is key for a fast development cycle. Collaboration is therefore a cornerstone of the Defold platform.

Collaboration
When you create a new project, a central repository is automatically created on our servers. During development, the files you create and modify are your personal view of this repository. When you have done some work and is ready to share your changes, just synchronize your personal view with the central repository. The editor uploads your changes, downloads any new changes (from other team members) and helps resolve conflicts if you and someone else has edited the same piece of project data. All changes are recorded and logged so there is a clear history of what has happened in your project. You don’t have to worry about backups and you will never need to email files back and forth with your team. Read more about project collaboration in the Workflow documentation.

Defold’s collaboration tools are built on the popular and extremely powerful distributed verion control system "Git". (If you’re interested in Git, you can read more on http://git-scm.com).

Libraries

In addition to collaborating through project branches, Defold allows you to share data between projects through a powerful library mechanism. You can use it to set up shared libraries that are accessible from all your projects, either for yourself or across the whole team. Read more about the library mechanism in the Libraries documentation.

Building blocks

This is a list of all the available building blocks for creating apps and games. They are listed together with the icon used for the type of building block in the Defold editor.

Game object



See above for a description of game objects.

Collection



See above for a description of collections.

Script



See above for a description of scripts.

Sound



The sound component is responsible for playing a specific sound. Currently, Defold supports soundfiles of the type WAV.

Collision object



Collision objects are components that extend game objects with physical properties (like spatial shape, weight, friction and restitution). These properties govern how the collision object should collide with other collision objects. The most common types of collision objects are kinematic objects, dynamic objects and triggers. A kinematic object gives detailed collision information that you have to manually respond to, a dynamic object is automatically simulated by the physics engine to obey Newtonian laws of physics. Triggers are simple shapes that detect if other shapes have entered or exited the trigger.

Factory



See above for a description of factories.

Sprite



A sprite is a component that extends game objects with graphics. It displays an image either from a Tile source or from an Atlas. Sprites have built-in support for flip-book and bone animation. Sprites are usually used for characters and items. See the 2D graphics documentation for more information.

Atlas



An atlas is a set of separate images that are compiled into a larger sheet for performance and memory reasons. You can store still images or flip-book animated series of images. Atlases are used by Sprite and ParticleFX components to share graphics resources. See the 2D graphics documentation for more information.

Atlas
Tile source



A tile source describes a texture that is composed of multiple smaller images, everyone with the same size. The component support flip-book animation. You can define animations over a sequence of images in the tile source. Tile sources can also automatically calculate collision shapes automatically from image data. This is very useful for creating tiled levels that object can collide and interact with. Tile sources are used by Tile map (and Sprite and ParticleFX although Atlases are usually to prefer) components to share graphics resources. See the 2D graphics documentation for more information.

Tile source
Tile source animation
Tile source shape
Tile map



Tile map components display images from a tile source in one or more overlaid grids. They are most commonly used to build game environments: ground, walls, buildings and obstacles. A tile map can display several layers aligned on top of each other with specified blend mode. This is useful to, for example, put foilage on top of grass background tiles. It is also possible to dynamically change the displayed image in a tile. That allows you to, for instance, destroy a bridge and make it impassable by simply replacing the tiles with ones depicting the broken down bridge and containing the corresponding physics shape.

Tile map
Tile map palette
ParticleFX



Particles are very useful for creating nice visual effects, particularly in games. you can use them to create fog, smoke, fire, rain or falling leaves. Defold contains a powerful particle effects editor that allows you to build and tweak effects while you run them real time in your game. The ParticleFX documentation gives you the details on how that works.

ParticleFX
GUI



A GUI component contains elements used to construct user interfaces: text and colored and/or textured blocks. Elements can be organized into hierarchial structures, scripted and animated. GUI components are typically used to create heads-up displays, menu systems and on-screen notifications. GUI components are controlled with GUI scripts that defines the behavior of the GUI and controls the user interaction with it. Read more in the GUI documentation.

GUI
GUI script



GUI scripts are used to define the behaviour of GUI components. They control GUI animations and how the user interacts with the GUI.

Font



A Font is built from a TrueType or OpenType font file. The Font specifies which size to render the font in and what type of decoration (outline and shadow) the rendered font should have. Fonts are used by GUI components.

GUI
Input binding



Input binding files define how the game should interpret hardware input (mouse, keyboard, touchscreen and game pads). The file bind hardware input to high level input actions like "jump" and "move_forward". In script components that listens to input you are then able to script the actions the game or app should take given certain input. See the Input documentation for details.

Input binding
Camera



Camera components helps to decide what part of the game world should be visible and how it should be projected. A common use case is to attach a camera to the player game object, or having a separate game object with a camera that follows the player around with some smoothing algorithm.

Material



Materials define how different objects should be rendered by specifying shaders and their properties.

Render



Render files contains settings used when rendering the game to the screen. Render files define which Render script to use for rendering and which materials to use.

Render script



A Render script is a Lua script that controls how the game or app should be rendered to the screen. There is a default Render script that covers most common cases, but you can write your own if you need custom lighting models and other effects.

Collection proxy



A Collection proxy is used to load and enable collections on the fly while an app or game is running. The most common use case for Collection proxies are to load levels as they are to be played. See the Collection proxy documentation for details.