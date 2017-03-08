# Developing games for iOS
이 매뉴얼은 Defold에서 iOS 장치의 앱과 게임을 개발하는 방법을 설명합니다.

iOS 개발은 개발중에도 iOS 기기에 앱이나 게임을 올릴 수 있도록 개발자 등록을 해야 한다는 점에서 Android 개발과 다릅니다. 또 iOS는 휴대폰이나 타블렛에 있는 모든 앱이 Apple이 발행한 인증서(certificate)와 프로비져닝 프로파일(provisioning profile)에 서명해야 한다고 요구합니다.

## Apple’s code signing process
iOS 앱과 관련된 보안은 여러가지 요소로 구성되어 있습니다. 필요한 도구에 액세스 하려면 우선 [Apple’s iOS Developer Program](https://developer.apple.com/programs/)에 가입해야 합니다. 등록 후에는 [Apple’s Developer Member Center](https://developer.apple.com/membercenter/index.action) 로 이동하기 바랍니다.

![Apple Member Center](http://www.defold.com/static/images/ios/apple_member_center.png)

**Certificates, Identifiers & Profiles** 섹션은 필요한 모든 도구를 포함하고 있으며 여기에서 생성, 삭제, 수정이 가능합니다.

#### Certificates
Apple은 당신을 개발자로 식별하는 암호화된 인증서를 발행합니다. 당신은 development 또는 production 인증서를 생성할 수 있습니다. Developer 인증서는 샌드박스 테스트 환경에서 인앱결제(in-app purchase) 같은 특정한 기능을 테스트 할 수 있게 해 줍니다. Production 인증서는 App Store에 완성된 앱을 업로드 하기 위해 서명하는데 사용됩니다. 테스트를 하려면 당신의 기기에 앱을 설치하기 전에 인증서 부터 서명해야 합니다.

#### Identifiers
다양한 용도의 식별자. 여러 앱에서 사용할 수 있는 와일드카드 식별자(예를 들어 "some.prefix.\**")를 등록할 수 있습니다. App ID는 Passbook integration과 Game Center 등의 활성화 여부와 같은 Application Service 정보를 포함할 수 있습니다. 이러한 App ID는 와일드카드 식별자가 될 수 없습니다. Application Services가 작동하려면 어플리케이션의 "bundle identifier" 가 App ID 식별자와 일치해야만 합니다.

#### Devices
각 개발 장치는 UDID (Unique Device IDentifier)를 등록해야 합니다. 장치에서 UDID를 알아내는 방법은 아래를 참고 바랍니다.

#### Provisioning Profiles
프로비져닝 프로파일은 특정 장치와 App ID를 사용한 인증서와 관련되어 있습니다. 이는 기본적으로 어떤 개발자가 어떤 장치에서 어떤 앱을 사용할 수 있는지를 알려줍니다.

Defold에서 게임이나 앱에 서명할 때에는 유효한 인증서와 유효한 프로비져닝 프로파일이 필요합니다.

> Member Center 홈페이지에서 할 수 있는 일 중에 일부는 XCode 개발환경 내에서도 수행할 수 있습니다.
