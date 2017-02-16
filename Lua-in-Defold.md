# Lua in Defold
디폴드 엔진은 스크립팅을 위한 Lua 언어가 내장되어 있습니다. Lua는 강력하고, 빠르며 가볍고 쉽게 임베드 되는 동적언어입니다. 이것은 비디오 게임 스크립팅 언어로 널리 사용되고 있습니다. Lua 프로그램은 간단한 절차적인 방식으로 실행됩니다. 이 언어는 동적으로 타이핑되며 바이트코드 인터프리터에 의해 실행됩니다. 증가하는 가비지 컬렉션을 관리하기 위한 자동 메모리 관리 기능도 있습니다. 

이 매뉴얼은 Defold에서 Lua로 작업할 때 무엇이 필요한지 고려하며 Lua 프로그래밍의 기본을 빠르게 소개할 것입니다.  만약 당신이 파이썬, 펄, 루비, 자바스크립트 같은 다른 동적 언어에 경험이 있다면, 당신은 좀 더 빨리 이해할 수도 있습니다.  당신이 만약 프로그래밍을 완전히 처음 시작한다면 초심자를 위한 Lua 책이 필요할 수도 있습니다. 선택지는 많이 있습니다.

## Lua versions
우리는 Defold가 모든 플랫폼에서 같은 동작을 하는데 촛점을 맞추고 있습니다. 하지만 현재 Lua 버전간에 약간의 불일치가 있습니다.  HTML5와 iOS 64 비트 플랫폼의 경우 우리는 Lua 5.1을 사용하지만 다른 플랫폼에서는 LuaJIT을 사용합니다. LuaJIT은 5.1 기반이긴 하지만 몇가지 부가적인 기능이 더 추가되었습니다.

**게임이 모든 플랫폼에서 동일하게 작동하도록 하려면 Lua 5.1에 맞춰 개발하는것이 좋습니다. **

## Lua books and resources
- Programming in Lua (first edition) Later editions are available in print.
- Lua 5.1 reference manual
- Beginning Lua Programming (Wrox, 2007)
- Game Development with Lua (Charles River Media, 2005)

## Syntax
프로그램 문법은 간단하고 쉽게 읽을 수 있습니다. 명령문은 각 라인마다 하나씩 쓰여지며 명령문의 끝을 표시할 필요가 없습니다. 선택적으로 세미콜론;으로 명령문을 구분할 수 있습니다. 코드블록은 키워드로 구분되며 end 키워드로 끝을 구분합니다. 주석은 블록이나 각 줄의 끝에 쓸 수 있습니다.
```lua
--[[
이렇게 여러줄로 주석을 
쓸 수 있습니다.
--]]

a = 10
b = 20 ; c = 30 -- 한 줄에서 명령어 두 개 쓰기

if my_variable == 3 then
	call_some_function(true) -- 한 줄 주석 쓰기
else
	call_another_function(false)
end
```

## Variables and data types
Lua는 동적으로 자료형이 정해지는데 실제 값은 자료형이 있지만 변수는 없는 것을 의미합니다. 즉 다른 정적 타입언어와 달리 원하는대로 변수에 아무 값이나 할당할 수 있습니다. Lua에는 8가지 기본 자료형이 있습니다.

#### nil
이 자료형은 nil값을 가지고 있습니다.  일반적으로 할당되지 않은 변수와 같이 의미있는 값이 없음을 나타냅니다.
```lua
print(my_var) -- "my_var"변수에 아직 값이 지정되지 않았다면 "nil"이 출력됩니다.
```

#### boolean
불린은 true나 false값을 가지고 있습니다. false나 nil인 조건은 false값이 되며, 다른 모든 값은 true가 됩니다.
```lua
flag = true
if flag then
    print("flag는 true이다.")
else
    print("flag는 false이다.")
end

if my_var then
    print("my_var는 nil도 false도 아니다!")
end

if not my_var then
    print("my_var는 nil이거나 false이다!")
end
```

#### number
숫자형은 내부적으로 64비트 정수(integer) 또는 64비트 부동 소숫점(float)으로 표시됩니다. Lua는 필요에 따라 자동적으로 이러한 표현을 변환하므로 일반적으로 걱정할 필요가 없습니다.

```lua
print(10) --> prints '10'
print(10.0) --> '10'
print(10.000000000001) --> '10.000000000001'

a = 5 -- integer
b = 7/3 -- float
print(a - b) --> '2.6666666666667'
```

#### string
문자열은 널문자(\0)를 포함하는 8비트값을 가지는 불변의 바이트 시퀀스(immutable sequences of bytes)입니다. Lua는 문자열의 내용에 대해 아무런 추정을 하지 않으므로 어떠한 데이터든 저장할 수 있습니다. 문자열의 정의는 쌍따옴표(")나 싱글따옴표(')로 쓸 수 있습니다. Lua는 런타임에 숫자와 문자열을 변환합니다. 문자열은 .. 연산자에 의해 문자열 끼리 연결할 수 있습니다.

문자열은 C언어 스타일의 이스케이프 시퀀스를 따릅니다 :

| | |
| ------------ | ------------ |
|	\a	|	bell	|
|	\b	|	back space		|
|	\f	|	form feed	|
|	\n	|	newline	|
|	\r	|	carriage return	|
|	\t	|	horizontal tab	|
|	\v	|	vertical tab	|
|	\\\	|	backslash	|
|	\"	|	double quote	|
|	\'	|	single quote	|
|	\\[	|	left square bracket	|
|	\\]	|	right square bracket	|
|	\ddd	|	10진수를 표시하며 여기서 ddd는 최대 3자리로 표시됩니다.	|

```lua
my_string = "hello"
another_string = 'world'
print(my_string .. another_string) --> "helloworld"

print("10.2" + 1) --> 11.2
print(my_string + 1) -- 에러, "hello"를 숫자로 변환할 수 없음
print(my_string .. 1) --> "hello1"

print("one\nstring") --> one
                                 --> string

print("\097bc") --> "abc"

multi_line_string = [[
여러줄로 구성된 문자열입니다. 이것은 모두 문자열
변수에 저장되며 매우 유용합니다.
]]
```

#### function
함수는 Lua에서 최상위 값입니다. 즉 함수에 파라미터를 전달하거나 값을 반환 할 수 있습니다. 함수에 할당된 변수는 함수에 대한 참조(reference)를 포함합니다. 변수를 익명함수에 할당 할 수 있지만 Lua는 편의상  (function name(param1, param2) …? end) 와 같은 문법을 제공합니다.
```lua
-- 'my_plus'에 함수를 할당하기
my_plus = function(p, q)
    return p + q
end

print(my_plus(4, 5)) --> 9

-- 변수 'my_mult'에 함수를 할당하는 편리한 방법
function my_mult(p, q)
    return p * q
end

print(my_mult(4, 5)) --> 20

-- 함수를 'func' 매개변수로 가져옴
function operate(func, p, q)
    return func(p, q) -- 'p'와 'q' 매개변수를 제공된 함수로 호출
end

print(operate(my_plus, 4, 5)) --> 9
print(operate(my_mult, 4, 5)) --> 20

-- adder 함수를 생성하고 반환함
function create_adder(n)
    return function(a)
        return a + n
    end
end

adder = create_adder(2)
print(adder(3)) --> 5
print(adder(10)) --> 12
```

#### table
테이블은 Lua의 유일한 구조적 데이터 타입입니다. 이것은 리스트, 배열, 시퀀스, 심볼테이블, 세트, 레코드, 그래프, 트리 등을 표현하는데 사용되는 관계형 배열 객체(associative array object)입니다. 테이블은 항상 익명이며 테이블을 할당하는 변수는 테이블 자체값은 포함할 수 없지만 참조값은 포함 할 수 있습니다. 테이블을 시퀀스로(순서대로) 초기화 할 때, 첫 번째 인덱스 번호는 0이 아니라 1입니다.
```lua
-- 테이블을 시퀀스로 초기화
weekdays = {"Sunday", "Monday", "Tuesday", "Wednesday",
            "Thursday", "Friday", "Saturday"}
print(weekdays[1]) --> "Sunday"
print(weekdays[5]) --> "Thursday"

-- 시퀀스 값을 사용하여 테이블을 레코드로 초기화
moons = { Earth = { "Moon" }, Uranus = { "Puck", "Miranda", "Ariel", "Umbriel", "Titania", "Oberon" } }
print(moons.Uranus[3]) --> "Ariel"

-- 테이블을 빈 생성자{} 로 만들기
a = 1
t = {}
t[1] = "first"
t[a + 1] = "second"
t.x = 1 -- same as t["x"] = 1

-- 테이블의 키, 값을 쌍으로 반복하기
for key, value in pairs(t) do
    print(key, value)
end
--> 1   first
--> 2   second
--> x   1

u = t -- u는 이제 t와 같은 테이블을 참조함
u[1] = "changed"

for key, value in pairs(t) do -- 여전히 t로 반복중!
    print(key, value)
end
--> 1   changed
--> 2   second
--> x   1
```
#### userdata
유저데이터는 임의의 C 데이터를 Lua 변수에 저장 할 수 있도록 제공되고 있습니다. Defold는 Hash값(hash), URL 객체(url), 수학 객체(vertor3, vector4, matrix4, quaternion), 게임 객체, GUI노드(node), 렌더 서술자(predicate), 렌더 타겟 (render_target), 렌더 상수 버퍼(constant_buffer)을 저장하는데 유저데이터 객체를 사용합니다.

#### thread
스레드는 독립적인 실행 스레드를 나타내며 코루틴(coroutines)을 구현하는데 사용됩니다. 자세한 것은 아래를 참고 바랍니다.


## Operators
#### Arithmetic operators(산술 연산자)
수학 연산자 +, -, *, /, 단항- (부정), 지수 ^
```lua
a = -1
print(a * 2 + 3 / 4^5) --> -1.9970703125
```

#### Relational/comparison operators(관계/비교 연산자)
< (~보다 작은), > (~보다 큰), <= (~보다 작거나 같은), >= (~보다 크거나 같은), == (같은), ~= (같지 않은). 이 연산자들은 항상 true나 false를 반환합니다. 서로 다른 자료형의 값은 다른 것으로 간주됩니다. 만약 자료형이 같을 경우, 자료형에 맞게 비교됩니다.  Lua는 테이블, 유저데이터, 함수는 참조(reference)에 의해 비교합니다. 같은 오브젝트를 참조하는 경우에만 두 값이 같은 것으로 간주합니다.
```lua
a = 5
b = 6

if a <= b then
    print("a는 b보다 작거나 같다.")
end
```
논리 연산자: and, or, not. and연산자는 false일 경우 첫번째 인수를 반환하고, 그렇지 않으면 두번째 인수를 반환합니다. or연산자는 false가 아닐 경우 첫번째 인수를 반환하고, 그렇지 않으면 두번째 인수를 반환합니다.
```lua
print(true or false) --> true
print(true and false) --> false
print(not false) --> true

if a == 5 and b == 6 then
    print("a는 5이고 b는 6이다.")
end
```

#### Concatenation (연결)
문자열은 ..연산자로 연결할 수 있습니다. 숫자형을 연결하면 문자열로 변환됩니다.
```lua
print("donkey" .. "kong") --> "donkeykong"
print(1 .. 2) --> "12"
```

#### Length
단항 길이 연산자인 #은 문자열의 길이를 바이트 수로 계산합니다. 테이블의 길이는 시퀀스의 갯수로 계산되며, 인덱스 번호는 0이 아니라 1부터 색인됩니다. 주의: 만약 마지막 시퀀스가 nil값이라면 선행 시퀀스의 인덱스가 길이가 됩니다.
```lua
s = "donkey"
print(#s) --> 6

t = { "a", "b", "c", "d" }
print(#t) --> 4

u = { a = 1, b = 2, c = 3 }
print(#u) --> 0

v = { "a", "b", nil }
print(#v) --> 2
```

## Flow control (흐름제어)
Lua는 일반적인 흐름제어를 제공합니다.

#### if then else
조건을 테스트할 때, 조건이 true이면 then구문을 실행하고, 그렇지 않으면 (선택적으로) else구문을 실행합니다. if문을 중첩하는 대신 elseif 구문을 사용할 수 있습니다. 이것은 Lua가 가지고 있지 않은 switch문을 대체합니다.
```lua
a = 5
b = 4

if a < b then
    print("a는 b보다 작습니다.")
end

if a == '1' then
    print("a는 1이다.")
elseif a == '2' then
    print("a는 2이다.")
elseif a == '3' then
    print("a는 3이다.")
else
    print("이게 뭔지 모르겠어...")
end
```

#### while
조건이 true일 동안 구간을 반복 실행합니다.
```lua
weekdays = {"Sunday", "Monday", "Tuesday", "Wednesday",
            "Thursday", "Friday", "Saturday"}

-- Print each weekday
i = 1
while weekdays[i] do
    print(weekdays[i])
    i = i + 1
end
```

#### repeat until
조건이 true일때까지 구간이 반복됩니다. 이 조건은 구간 뒤에 계산되므로 적어도 한 번은 실행 됩니다.
```lua
weekdays = {"Sunday", "Monday", "Tuesday", "Wednesday",
            "Thursday", "Friday", "Saturday"}

-- Print each weekday
i = 0
repeat
    i = i + 1
    print(weekdays[i])
until weekdays[i] == "Saturday"
```

#### for
Lua는 for반복문을 위해 numeric과 generic 방식이 있습니다. numeric은 2나 3 같은 숫자값을 취하는 반면, generic은 iterator 함수에 의해 모든 값들을 반복순환하며 반환합니다.
```lua
-- 1에서 10까지 숫자 출력하기
for i = 1, 10 do
    print(i)
end

-- 1에서 10까지 2씩 건너뛰며 숫자 출력하기
for i = 1, 10, 2 do
    print(i)
end

-- 10에서 1까지 출력하기
for i=10, 1, -1 do
    print(i)
end

t = { "a", "b", "c", "d" }
-- 시퀀스를 반복하며 값 출력하기
for i, v in ipairs(t) do
    print(v)
end
```

#### break and return
break구문은 for, while, repeat같은 반복문 블록 안에서 빠져나올 때 사용됩니다. return구문은 함수가 값을 반환하거나 실행을 끝내야 할 때 사용됩니다. break와 return은 블록에서 마지막 명령어로 사용되어야 합니다.
```lua
a = 1
while true do
    a = a + 1
    if a >= 100 then
        break
    end
end

function my_add(a, b)
    return a + b
end

print(my_add(10, 12)) --> 22
```

## Locals, globals and lexical scoping
모든 변수는 기본적으로 global 변수이며 Lua 런타임 컨텍스트의 모든 곳에서 접근 할 수 있습니다. 아니면 명확하게 현재 범위에서만 접근 할 수 있게 local 변수를 선언 할 수도 있습니다.

Lua는 소스 파일에 따라 분리된 영역을 가지고 있습니다. 한 파일에서 최상위 레벨의 local변수 선언은 Lua 스크립트 파일의 local 변수임을 의미합니다. 각 함수는 또다른 중첩 영역을 생성하며 각 제어 구조 블록은 추가적인 영역을 생성합니다. do와 end 키워드를 사용하여 명확한 별도 영역을 만들 수도 있습니다. Lua는 언어적인 영역(lexical scope)를 가지고 있으며 이는 둘러싸인 영역으로부터 local변수에 모든 접근을 할 수 있다는 것을 의미합니다. local변수는 사용하기 전에 선언부터 해야함을 알아두기 바랍니다.

```lua
function my_func(a, b)
    -- 'a'와 'b'는 이 함수의 local변수이며 이 영역 안에서 사용 가능합니다.
    do
        local x = 1
    end

    print(x) --> nil. 'x'는 do-end구문 안에서 선언되었으므로 사용할 수 없습니다.
    print(foo) --> nil. 'foo'는 'my_func'이후에 선언되었습니다.
    print(foo_global) --> "value 2"
end

local foo = "value 1"
foo_global = "value 2"

print(foo) --> "value 1". 'foo'는 선언 이후이고 최상위 영역에 있으므로 사용가능합니다.
```
스크립트 파일에서 local함수를 선언하는 것은(일반적으로 좋은 방법입니다.) 코드의 순서를 주의깊게 살펴볼 필요가 있습니다. 서로 호출되는 함수가 필요할 경우엔 전방선언(forward declarations)이 필요할 수도 있습니다.
```lua
local func2 -- 'func2'를 전방선언함

local function func1(a)
    print("func1")
    func2(a)
end

function func2(a) -- or func2 = function(a)
    print("func2")
    if a < 10 then
        func1(a + 1)
    end
end

function init(self)
    func1(1)
end
```
만약 다른 함수에 둘러싸인 함수를 만든다면, 안쪽 함수 역시  local 변수들에 모든 접근이 가능합니다. 이 방식은 다양한 생성자를 만드는데 매우 유용합니다.
```lua
function create_counter(x)
    -- 'x'는 'create_counter'함수의 로컬변수입니다.
    return function()
        x = x + 1
        return x
    end
end

count1 = create_counter(10)
count2 = create_counter(20)
print(count1()) --> 11
print(count2()) --> 21
print(count1()) --> 12
```
#### Variable shadowing
같은 이름으로 재선언된 변수는 그림자효과가 발생하게 되어 재설정됩니다.
```lua
my_global = "global"
print(my_global) -->"global"

local v = "local"
print(v) --> "local"

local function test(v)
    print(v)
end

function init(self)
    v = "apple"
    print(v) --> "apple"
    test("banana") --> "banana"
end
```

## Coroutines
함수는 처음부터 끝까지 실행되며 중간에 멈출 방법이 없지만, 코루틴은 편리한 방법으로 그것을 가능하게 합니다. 만약 게임 오브젝트의 y좌표를 특정한 위치로 이동시키며 프레임마다 애니메이션 효과를 줘야 한다고 생각해봅시다. 아래에서 보는 것 처럼 update() 함수를 활용하여 이 문제를 해결 할 수 있지만 코루틴을 사용하여 쉬운 방법으로 더 확장 할 수도 있습니다. 모든 상태값은 코루틴 안에 저장됩니다.

코루틴에서 yield가 호출될 때 제어권이 호출자에게 반환되지만 실행 지점이 기억되어 나중에 계속 실행되게 됩니다.
```lua
-- 이것이 바로 우리의 코루틴!
local function sequence(self)
    coroutine.yield(120)
    coroutine.yield(320)
    coroutine.yield(510)
    coroutine.yield(240)
    return 440 -- 마지막 값을 반환한다.
end

function init(self)
    self.co = coroutine.create(sequence) -- 코루틴을 생성하여 'self.co'를 스레드 오브젝트로 만든다.
    go.set_position(vmath.vector3(100, 0, 0)) -- 위치 초기화하기
end

function update(self, dt)
    local status, y_pos = coroutine.resume(self.co, self) -- 코루틴을 재실행한다.
    if status then
        -- 코루틴이 아직 살아 있다면 yield가 새 위치값을 반환할 것이다.
        go.set_position(vmath.vector3(100, y_pos, 0))
    end
end
```

## Defold scripts
Defold 에디터는 Lua 스크립팅을 위해 문법 컬러링과 자동완성 기능을 지원합니다. Defold 함수 이름을 완성시키기 위해 Ctrl+Space를 누르면 입력중인 함수명에 알맞은 함수 목록을 보여줍니다.

![Auto completion](http://www.defold.com/static/images/lua/lua_completion.png)

Defold의 Lua 스크립트는 3가지 형식으로 구분되며, 각각 다른 Defold 라이브러리를 사용할 수 있습니다.

#### Logic scripts
확장자는 .script 이며 게임 오브젝트의 스크립트 컴포넌트에 의해 실행됩니다. 로직 스크립트는 일반적으로 게임 오브젝트를 제어하거나 레벨을 로딩하여 게임 규칙 등과 엮는 로직을 구현하는데 사용됩니다. 로직 스크립트는 GUI나 Render 함수를 제외한 모든 Defold 라이브러리 함수에 접근 할 수 있습니다. 

#### GUI scripts
확장자는 .guiscript 이며 GUI컴포넌트에 의해 실행되고 일반적으로 HUD나 메뉴 같은 GUI요소들을 표시하는데 요구되는 로직을 포함하고 있습니다. GUI스크립트는 GUI라이브러리 함수에 접근 할 수 있습니다.

#### Render scripts
확장자는 .renderscript 이며 렌더링 파이프라인에 의해 실행되고 각 프레임마다 게임의 모든 그래픽을 렌더링하는데 필요한 로직을 포함하고 있습니다. 렌더 스크립트는 Render 라이브러리 함수에 접근 할 수 있습니다.

## Script execution and callbacks
Defold executes Lua scripts as part of the engine lifecycle and exposes the lifecycle through a set of predefined callback functions. When you add a script component to a game object the script becomes part of the game object’s and its component(s) lifecycle. The script is evaluated in the Lua context when it is loaded, then the engine executes the following functions and passes a reference to the current script component instance as parameter. You can use this "self" reference to store state in the component instance. "self" is a userdata object that acts like a Lua table but you can’t iterate over it with pairs() or ipairs().





