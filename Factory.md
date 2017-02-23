# Factory components
팩토리 컴포넌트는 오브젝트 풀(pool of objects)에서 실행중인 게임으로 게임오브젝트를 동적으로 스폰하는데 사용됩니다. 펙토리 컴포넌트를 게임 오브젝트에 추가하고, **Prototype** 속성에 특정 게임 오브젝트 파일을 지정하면 설계도면 찍어내듯이 새 게임 오브젝트를 찍어낼 수 있습니다.

![Factory component](http://www.defold.com/static/images/factory/factory_component.png)

![Factory component](http://www.defold.com/static/images/factory/factory_collection.png)

게임 오브젝트 생성을 트리거 하기 위해서는 factory.create()를 호출하면 됩니다.

*factory.script*
```lua
local p = go.get_position()
p.y = vmath.lerp(math.random(), min_y, max_y)
local component = "#star_factory"
factory.create(component, p)
```

![Spawned game object](http://www.defold.com/static/images/factory/factory_spawned.png)

