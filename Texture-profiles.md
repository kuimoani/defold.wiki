# Texture profiles
Defold는 자동 텍스쳐 프로세싱과 이미지 데이터 압축(**Atlas, Tile sources, Cubemaps** 그리고 모델과 GUI 등에서 사용되는 stand-alone 텍스쳐에서)을 지원합니다. 이 메뉴얼은 사용 가능한 기능에 대해 설명합니다.

압축은 메모리 공간을 줄이고 그래픽 하드웨어는 압축된 텍스쳐를 관리할 수 있습니다. 또한 압축은 이미지 리소스와 번들 사이즈를 줄이기도 합니다. PNG 파일 압축은 더 작은 파일로 생성할 수 있지만, PNG 파일을 메모리로 읽어올 경우 압축을 풀어야할 필요가 있습니다.

텍스처 처리는 특정 텍스쳐 프로파일을 통해 구성됩니다. 이 파일에서 프로파일을 생성해서 어떤 압축 포멧으로 특정 플랫폼 번들 생성시에 사용할지 나타냅니다. 그런 다음 프로파일이 파일 경로 패턴과 일치하는 파일들을 묶어서 프로젝트에서 어떤 파일이 어떻게 압축되는지를 정밀하게 제어할 수 있습니다.

사용 가능한 모든 텍스쳐 압축은 손실이 많기 때문에, 텍스쳐 데이터에 이상현상이 생길 수 있습니다. 이러한 이상현상은 원본 메터리얼이 어떻게 보이는지, 어떤 압축 방법을 사용했는지에 따라 크게 좌우됩니다. 원본 메터리얼을 테스트 해보고 최상의 결과를 위해 실험을 해보는 것이 좋습니다. 혹은 구글로 검색하는 것도 좋습니다.

> 압축은 자원 집중적이고 시간 소모적인 작업입니다. 그래서 압축할 텍스쳐 이미지들의 수량과 텍스쳐 포멧에 따라 빌드 시간이 아주 오래 걸릴 수도 있습니다.

## Texture profiles
각 프로젝트는 특정한 **.texture_profiles** 파일을 포함하고 있는데 이는 텍스쳐를 압축할 때 사용되는 구성을 포함하고 있습니다. 기본적으로 이 파일은 "builtins/graphics/default.texture_profiles" 경로에 있으며 모든 텍스쳐 리소스와 모든 플랫폼의 비압축 데이터를 남기는 프로파일과 일치하는 구성을 가집니다.

텍스쳐 압축을 추가하려면:

1. **File > New > Other…** 메뉴를 선택하고 "Texture Profiles File"를 선택해서 새 텍스쳐 프로파일 파일을 생성함(또는 "default.texture_profiles"를 "builtins"의 외부로 복사함)
2. "game.project"의 **texture_profiles** 항목을 새 파일을 지정하도록 수정
3. **.texture_profiles** 파일을 열어서 원하는 대로 수정함

![New profiles file](http://www.defold.com/static/images/texture_profiles/texture_profiles_new_file.png)

![Setting the texture profile](http://www.defold.com/static/images/texture_profiles/texture_profiles_game_project.png)

editor preferences에서 텍스쳐 프로파일 사용 여부를 켜고 끌 수 있습니다. **File > Preferences** 를 선택하고 **Defold** 창에 포함된 **Enable texture profiles** 체크박스로 변경 가능합니다.

![Texture profiles preferences](http://www.defold.com/static/images/texture_profiles/texture_profiles_preferences.png)


