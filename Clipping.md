# Clipping
텍스쳐나 텍스트를 사용한 GUI 노드는 그래픽을 GUI에 추가하지만 때로는 화면의 그래픽 일부분을 제거하거나 특정 부분을 보여주는 마스크 기능이 필요한 경우가 있습니다. 이 메뉴얼은 이를 구현하는 방법을 설명합니다.

예를 들어, 게임에서 플레이어가 자신의 방향을 잡기 위한 미니맵이 있는 HUD 요소를 화면에 생성해야 한다고 칩시다.

![Minimap HUD](http://www.defold.com/static/images/clipping/clipping_minimap.png)

클리핑(clipping)과 함께 파이 노드(pie node)를 사용하면 미니맵을 매우 쉽게 만들 수 있습니다.

![Making the minimap](http://www.defold.com/static/images/clipping/clipping_making_minimap.png)

1. pie 노드 추가. 맵을 위한 "열쇠구멍" 역할을 하게됨
2. box 노드를 추가하고 맵 텍스쳐를 반영함
3. box 노드를 pie노드의 자식노드로 지정함
4. pie 노드의 **Clipping** 프로퍼티를 "Stencil"로 설정함

![Clipping preview](http://www.defold.com/static/images/clipping/clipping_preview.png)
