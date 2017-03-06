# Input
이 매뉴얼은 입력 동작(input action)을 캡쳐하고 상호작용 스크립트의 반응(interactive script reactions)을 생성하는 방법에 대해 설명합니다.

Defold는 다양한 장치로부터 입력을 받을 수 있으며 사용자의 설계와 일치하는 스크립트 로직을 작성할 수 있습니다. Defold가 지원하는 입력장치의 종류는 아래와 같습니다.

1. 키보드 (키 입력 및 텍스트 입력)
2. 마우스 (마우스휠 동작 포함)
3. 멀티터치 (iOS 및 Android 기기)
4. 게임패드 (운영체제를 통해 지원됨)

> MS윈도우에서는 현재 XBox 360 컨트롤러만 지원됩니다. 360 컨트롤러를 윈도우 장치에 연결하려면 올바르게 셋업이 되었는지 확인하고 http://www.wikihow.com/Use-Your-Xbox-360-Controller-for-Windows 를 참고 바랍니다.

모든 유저 입력은 엔진에 의해 수집(capture)되며 게임 오브젝트의 스크립트나 GUI 스크립트로 전달(dispatch)되어 입력 포커스를 획득하고 on_input() 함수를 구현할 수 있습니다.

입력이 스크립트에 도달하기 전에 입력 바인딩(input bindings)를 통해 의미 있는 동작(meaningful actions)으로 번역됩니다.

![Input bindings](http://www.defold.com/static/images/input/input_bindings.png)

입력 포커스를 획득한 컴포넌트에 따라서 이 입력을 그냥 넘겨버릴지 on_input() 함수로 도달했는지 안했는지가 결정되게 됩니다. 아래에서 이들이 어떻게 작동하는지 자세히 살펴 보도록 하겠습니다.

## Input bindings
입력 바인딩은 Lua 스크립트로 입력값을 보내기 이전에 원시 입력(raw input)을 의미 있는 **actions**으로 번역하기 위한 테이블입니다. 입력 바인딩은 기본적으로 "game.input_binding"라는 이름으로 프로젝트 루트의 "input" 폴더에 위치해 있습니다. 하지만 엔진이 바인딩을 찾을 수 있도록 프로젝트 셋팅([Project settings](Project settings) 참고)을 업데이트해서 경로와 이름을 수정할 수도 있습니다.

![Input set bindings](http://www.defold.com/static/images/input/input_set_bindings.png)

여기 장치별로 특정한 5가지 종류의 트리거가 있습니다.

1. key_trigger 와 text_trigger 는 키보드 버튼 입력용
2. mouse_trigger 는 마우스 입력용
3. gamepad_trigger 는 시스템 게임패드용 (예: Xbox 나 Playstation 컨트롤러)
4. touch_trigger는 터치 입력의 모든 종류
5. text_trigger는 텍스트 입력용

trigger type 에 마우스 오른쪽 클릭하고 "Add TYPE_trigger…​"를 선택해서 새 트리거를 추가할 수 있습니다. 각 트리거는 두개의 필드를 가지고 있습니다.

#### input
입력을 대기할 수 있는 스크롤 목록(scroll list)
#### action
입력이 발생할때 생성되며 스크립트로 전달되는 액션의 이름. 여러 액션에 동일한 이름을 설정할 수도 있습니다. 예를 들어, **Space** 키에 "jump" 액션을 바인딩하고 게임패드 "A" 버튼에도 같은 액션을 바인딩 할 수 있습니다.

> 불행하게도 터치 입력은 다른 입력과 동일한 액션 이름을 가질수 없다는 버그가 알려져 있습니다.

예를 들어,  게임에서 좌우로 이동하기 위한 키를 바인딩 하려 한다면 아래와 같이 설정할 수 있습니다.

![Input key bindings](http://www.defold.com/static/images/input/input_key_bindings.png)

여기서, KEY_LEFT와 KEY_RIGHT 입력은 각각 "move_left" 와 "move_right" 라는 액션 이름으로 바인딩 되었습니다. 논리적인 액션과 하드웨어의 입력을 분리하는 이유는 나중에 하드웨어 입력이 어떤 동작을 트리거 할지 변경해야할 경우 한 곳만 수정하면 되기 때문입니다.

## Acquiring and releasing input focus
입력 동작(input action)을 듣기 위해서는, 게임 오브젝트에 스크립트(혹은 GUI 스크립트)를 생성하고 스크립트에서 "acquire_input_focus" 메세지를 자신의 게임 오브젝트로 보내면 됩니다.

```lua
function init(self)
        msg.post(".", "acquire_input_focus")
end
```

이 메세지는 Defold에게 현재 게임 오브젝트의 입력 동작을 직접 알려줍니다. 기술적으로, 이 오브젝트에게 발생하는 일은 **입력스택(input stack)**(자세한 설명은 아래 참고)에 추가됩니다. 입력 동작 듣기를 중지하기 위해서는 게임 오브젝트에 "release_input_focus" 메세지를 보내면 됩니다.

```lua
...
msg.post(".", "release_input_focus")
...
```

## on_input()
입력 동작에 반응하기 위해서는, 게임 오브젝트(입력 포커스를 획득한)의 스크립트에 on_input() 함수가 필요합니다. 게임 엔진은 이 함수에 입력 동작들을 전달(dispatch) 합니다.

```lua
function on_input(self, action_id, action)
```

이 함수는 2개의 파라미터를 취합니다. ("self" 제외) :

#### action_id
인풋 바인딩(input bindings)에서 설정된 메세지의 이름. 해쉬됨
#### action
메세지 데이터를 포함하고 있는 Lua 테이블

우리가 위에서 설정했던 "move_left" 과 "move_right" 바인딩을 다루기 위해서는 아래 코드처럼 작성하면 됩니다.

```lua
function on_input(self, action_id, action)
        if action_id == hash("move_left") and action.pressed then
                local pos = go.get_position()
                pos.x = pos.x - 100
                go.set_position(pos)
        elseif action_id == hash("move_right") and action.pressed then
                local pos = go.get_position()
                pos.x = pos.x + 100
                go.set_position(pos)
        end
end
```

> 컬렉션 프록시로 작업하려면, 컬렉션을 통해 입력이 어떻게 전달되는지를 이해하는것이 중요합니다. 만약 컬렉션 프록시를 사용해 입력을 획득할 수 없다면, 아래 [Input and Collection Proxies](#input-and-collection-proxies)를 읽어 보시기 바랍니다.

## Input and Collection Proxies
ㅁㄴㅇ