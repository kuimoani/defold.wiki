# Physics
Defold는 2D 물리 시뮬레이션을 위해 [Box2D](http://www.box2d.org/) 물리 엔진을 개량한 버전을 포함하고 있으며 뉴턴의 물리 법칙에 따라 다른 종류의 충돌 오브젝트간의 상호작용을 시뮬레이션 합니다. 이 메뉴얼은 물리가 동작하는 방법에 관해 설명합니다.

## Collision objects
충돌 오브젝트는 물리 동작으로 게임 오브젝트를 확장하는데 사용되는 컴포넌트입니다. 충돌 오브젝트는 서로 다른 물리 속성(무게, 반발력, 마찰력 같은)을 가지고 있으며, 한 개 혹은 그 이상의 모형(shape) 컴포넌트를 첨부해서 공간 확장을 할 수 있습니다. Defold는 여러 종류의 충돌 오브젝트를 지원하고 있습니다:


#### Static objects
정적 객체는 스스로 반응하지는 않지만 다른 오브젝트가 충돌하게 되면 반응합니다. 이는 움직이지 않는 건축물 같은 지형(바닥, 벽 등등)에 유용합니다(성능상 이득임). 정적 오브젝트는 움직이거나 변경할 수 없습니다.

#### Dynamic objects
물리 엔진은 모든 충돌(collision)을 해결하고 힘(forces)의 결과를 반영합니다. 이는 현실적으로 움직여야 하는 오브젝트에 유용합니다. 수동으로 제어할 수 있는 유일한 방법은 이 동적 오브젝트에 힘을 가하는 것 뿐입니다.

#### Kinematic objects
이 타입은 다른 물리 오브젝트와 충돌하지만 충돌을 해결하는 작업을 직접 처리(아니면 그냥 무시하거나)해야 합니다. 키네마틱 오브젝트는 충돌이 발생하면서 모든 리액션을 직접 세밀하게 제어하는 것을 원하는 경우에 유용합니다.

#### Triggers
트리거는 간단한 충돌을 등록하는 오브젝트입니다. 이는 어떤 오브젝트(플레이어 캐릭터 같은)가 특정한 지점에 도달했을 때 발생하는 이벤트가 필요한 게임로직에 유용합니다.

## Editing collision objects
에디터는 충돌 오브젝트를 게임 오브젝트에 쉽게 배치할 수 있게 해 줍니다.

![Physics collision object](http://www.defold.com/static/images/physics/physics_collisionobject.png)

충돌 오브젝트는 하나 혹은 그 이상의 물리 모형(physics shapes)으로 구성됩니다.

* Box shapes
* Sphere shapes
* Capsule shapes (3D 물리에서만 동작함!)

당신은 위의 모형(shape)을 추가하고 변형 도구(transform tool)을 사용하여 스케일, 회전, 포지션을 수정할 수 있습니다. 각 충돌 오브젝트는 아래와 같은 속성들을 가집니다.

![Physics properties](http://www.defold.com/static/images/physics/physics_properties.png)

"Collision Shape" 속성은 일반 원시 모형(primitive shape)을 사용하지 않는 타일맵의 지형(geometry)을 사용합니다. 자세한 것은 [Tilesource collision shapes](#Tilesource collision shapes) 에서 살펴 보도록 하겠습니다.

**Type** 속성은 충돌 오브젝트의 종류("Dynamic", "Kinematic", "Static", "Trigger")를 설정하는데 사용됩니다. "Dynamic"으로 설정하면 **Mass**(질량) 속성을 0이 아닌 값으로 설정해야 합니다. 또한 동적(Dynamic) 혹은 정적(Static) 오브젝트를 위해서는 **Friction**(마찰력) 과 **Restitution**(반발력) 값을 설정 해야 합니다.

> 만약 "Dynamic"  타입으로 설정하고 mass를 0이 아닌 값으로 셋팅하는 것을 깜빡 한다면 컴파일시 에러가 발생합니다: **"ERROR: GAMESYS: Invalid mass 0.000000 for shape type 0"**
