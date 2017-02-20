# Model component
Defold는 3D 엔진의 기능을 사용하고 있습니다. 2D 메터리얼을 사용하더라도 모든 렌더링은 3D로 처리되지만 화면에는 직교(orthographic)로 투영되어 2D 처럼 보이게 됩니다. 이 매뉴얼은 어떻게 3D 모델, 스켈레톤, 애니메이션을 게임에 불러오는지 설명합니다.

Defold는 3D 에셋이나 모델을 컬렉션에 포함해서 3D 컨텐츠를 완전하게 활용하는 것이 가능합니다. 3D 에셋만을 사용해서 완전한 3D 게임을 만들 수도 있고 2D 컨텐츠와 섞어서 개발 할 수도 있습니다.

## Creating a model
예제를 봅시다. 우리는 블렌더(Blender)로 간단한 모델을 만들어 UV 매핑 텍스쳐를 입히고 스켈레톤을 만들고 간단한 애니메이션도 만들었습니다. 이제 우리는 이 모델을 Defold로 가져오려 합니다.

> 블렌더(Blender)는 강력하고 유명한 3D 모델링, 애니메이션, 렌더링 프로그램입니다. http://www.blender.org 에서 무료로 다운로드 가능하고 Windows, Max OS X, Linux 에서 동작합니다.

![Model in Blender](http://www.defold.com/static/images/model/blender.png)

모델이 완료되면 확장자가 **.dae**인 파일을 생성하기 위해 Blender Collada exporter를 선택합니다. 여기서 모델을 구성하는 모든 점(vertex), 선(edge), 면(face) 뿐만아니라 UV좌표(UV coordinate: 텍스쳐 이미지 일부분이 특정 메쉬의 어느 부분으로 매핑되는지), 스켈레톤의 뼈대, 애니메이션 데이터를 포함하는 메쉬(mesh) 파일을 익스포트 할 수 있습니다.

> 폴리곤 메쉬(polygon mesh)에 대한 자세한 설명은 http://en.wikipedia.org/wiki/Polygon_mesh 를 참고 바랍니다. UV좌표(UV coordinates)와 UV매핑(UV mapping)에 대한 설명은 http://en.wikipedia.org/wiki/UV_mapping 를 참고 바랍니다.

이제, 모델을 임포트 하기 위해,  **.dae** 파일과 텍스쳐 이미지를 **Project Explorer**의 원하는 위치로 간단히 드래그-앤-드롭 하면 됩니다.

![Imported model assets](http://www.defold.com/static/images/model/imported_assets.png)

