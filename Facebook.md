
# Facebook
Facebook API 는  iOS, Android, HTML5 게임을 위해 규격화된 방법으로 Facebook의 게임 연동 기능과 상호작용 할 수 있게 해 줍니다.

Defold Facebook API 는 다양한 플랫폼에서 돌아가는 Facebook API를 iOS, Android, HTML5 (Facebook Canvas를 통해서)에서 동일하게 동작하게끔 통일된 함수들을 제공합니다. 게임에서 Facebook 연동을 시작하려면 Facebook 계정이 필요합니다.

> Defold 1.2.92 에서 Facebook API가 새로운 방법으로 재설계 되었습니다. 이전 API도 여전이 작동하므로 크리티컬한 변경사항은 없습니다. 하지만 예전 API는 새로운 어플리케이션에는 사용하지 않는 것이 좋습니다.

## Registering as a Facebook developer
Facebook 연동 개발을 하려면 Facebook developer에 가입해야 합니다. 여기서 Defold 게임과 커뮤니케이션 할 수 있는 Facebook 어플리케이션을 생성할 수 있습니다.

* [Facebook for developers](https://developers.facebook.com/)로 이동합니다.
* Facebook 계정으로 로그인 합니다.
* 지침에 따라 개발자 계정을 등록하고 확인합니다.

![Register as a developer](http://www.defold.com/static/images/facebook/register_dev.png)

![developer](http://www.defold.com/static/images/facebook/register_verify.png)

## Creating a Facebook app
다음 단계는 Facebook application을 생성하는 것입니다. 구석에 My Apps 메뉴를 열어서 생성한 앱 목록을 볼 수 있습니다. 여기서 Add a New App 을 선택합니다.

![Add new app](http://www.defold.com/static/images/facebook/add_new_app_menu.png)

타겟 플랫폼 선택화면이 나타나면 **basic setup** 를 클릭해서 마법사(wizards)를 스킵합니다.

> 마법사를 통해 제공되는 대부분의 정보는 Defold의 개발과는 무관합니다. 특히 일반적으로  "Info.plist" 또는 "AndroidManifest.xml" 을 직접 편집할 필요가 없습니다.

![Add new app platform](http://www.defold.com/static/images/facebook/add_new_app_platform.png)

앱 대쉬보드에서는 플랫폼 설정을 쉽게 추가, 삭제, 변경할 수 있습니다. 이제 앱의 이름을 지정하고 **Display Name**, **Namespace**, **Category** 를 선택할 수 있습니다. 다시 말하지만, 이 모든 값들은 앱 대쉬보드에서 수정해야 합니다. 이 과정을 마치면 Facebook은 고유한 앱 식별자로 앱을 생성합니다. **App ID** 는 특정 앱을 식별한 이후로는 변경하는 것이 불가능합니다.

![New app id](http://www.defold.com/static/images/facebook/new_app_id.png)

![App dashboard settings](http://www.defold.com/static/images/facebook/add_platform.png)

**Settings** 탭을 클릭해서 숫자로 된 **App ID**를 확인합니다. 이 식별자는 Defold 게임의 [project settings](project settings)에 필요한 값입니다. 불행히도 이 설정은 에디터에서는 숨겨져 있지만(곧 변경될 예정임), "game.project"에 마우스 오른쪽 클릭해서 **Open With ▸ Text Editor** 메뉴를 선택해서 식별자를 쉽게 추가할 수 있습니다.

![Open project settings with](http://www.defold.com/static/images/facebook/project_open_with.png)

[facebook] 섹션에 **App ID**에 해당하는 appid=456788687846098 를 추가합니다. 숫자가 맞는지 확인하고 파일을 저장합니다.

![Game project](http://www.defold.com/static/images/facebook/game_project.png)

이제, Facebook 앱 페이지의 **Settings** 탭으로 돌아와서 **\+ Add Platform** 를 클릭해서 앱에 새 플랫폼을 추가합니다. 각 플랫폼 별로 채워야하는 설정 항목들이 있습니다.

![Select platform](http://www.defold.com/static/images/facebook/select_platform.png)

## iOS
iOS의 경우 "game.project"에 설정한 **bundle_identifier** 를 Bundle ID에 지정해야 합니다.

![iOS settings](http://www.defold.com/static/images/facebook/settings_ios.png)

## Android
Android의 경우 **Google Play Package Name**에 "game.project"에서 설정한 **package** 식별자를 지정해야 합니다.  또한 인증서의 해쉬값을 생성해서 **Key Hashes** 필드에 입력해야 합니다. openssl 을 사용하여  "certificate.pem"에서 해쉬를 생성할 수 있습니다.

```
$ cat certificate.pem | openssl x509 -outform der | openssl sha1 -binary | openssl base64
```

(서명 파일을 생성하는 자세한 방법은 Android 매뉴얼의 [Creating certificates and keys](android#Creating-certificates-and-keys)에서 참고 바랍니다.)

![Android settings](http://www.defold.com/static/images/facebook/settings_android.png)
