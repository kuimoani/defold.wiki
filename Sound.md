# Sound
이 메뉴얼은 Defold 프로젝트로 사운드를 가져와 재생하고 제어하는 방법에 대하 성멸합니다.

Defold의 사운드 구현은 간단하지만 강력합니다.  알아 두어야 할 개념은 두 가지 뿐입니다.

#### Sound components
이 컴포넌트는 소리를 재생하기 위한 실제 사운드를 포함하고 있습니다.

#### Sound groups
각 사운드 컴포넌트를 그룹에 속하도록 지정할 수도 있습니다. 그룹을 사용하여 소속된 사운드들을 직관적인 방법으로 쉽게 관리할 수 있습니다. 예를 들어, "sound_fx" 같은 그룹을 만들어 간단한 함수 호출로 다른 그룹의 사운드들을 소리가 작아지게 할 수 있습니다.

## Creating a sound component
사운드 컴포넌트는 게임 오브젝트의 내장 오브젝트로만 만들 수 있습니다. 새 게임 오브젝트를 만들고 오른쪽 클릭하고 **Add Component**를 선택합니다. **Sound**를 선택하고 **OK**를 누르세요.

![Select component](http://www.defold.com/static/images/sound/sound_select_component.png)

생성된 컴포넌트에는 아래와 같은 속성들이 있습니다.

#### Sound
Sound는 프로젝트에 있는 사운드 파일로 설정되며 Wave나 Ogg Vorbis 포멧을 지원합니다. (자세한 내용은  http://en.wikipedia.org/wiki/WAV 와 http://en.wikipedia.org/wiki/Vorbis 참고)

#### Looping
체크되어 있다면 직접적으로 중단 시킬때 까지 재생이 반복됩니다.

#### Gain
이 컴포넌트에서 사운드의 게인(gain)을 직접 설정할 수 있습니다. 이를 통해 사운드 편집 프로그램으로 되돌아가서 재작업하고 다시 익스포트하는 과정없이 쉽게 게인(gain)을 조절하게 해 줍니다. 어떻게 게인(gain)이 계산되는지 자세히 알려면 아래를 참고하십시오.

#### Group
사운드가 속할 사운드 그룹의 이름입니다. 이 속성값이 비어있다면, 사운드는 기본적으로 "master" 그룹에 할당됩니다.

![Create component](http://www.defold.com/static/images/sound/sound_create_component.png)

## Gain
![Gain](http://www.defold.com/static/images/sound/sound_gain.png)

사운드 시스템은 4가지 단계로 게인(gain)을 계산하여 처리합니다.

1. 사운드 컴포넌트에서 셋팅된 게인(gain)
2. "play_sound" 메세지를 통해 셋팅되거나 "set_gain" 메세지를 통해 변경되는 게인(gain)
3. sound.set_group_gain() 함수를 호출해서 그룹에 셋팅되는 게인(gain)
4. "master" 그룹에 셋팅된 게인(gain). 이는 sound.set_group_gain(hash("master")) 로 변경 가능

위의 4단계의 게인(gain)을 곱하여 최총 출력 게인(gain)을 계산합니다. 기본 게인(gain)은 어디에서나 1.0입니다. (0 dB)
