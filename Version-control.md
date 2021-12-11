# version control

## MRTK

설치 지침은 MRTK 및 Unity 릴리스의 안정적인 최신 조합인 **MRTK 2.6.1** 및 **Unity 2019.4 LTS** 를 대상으로 합니다.

Unity 2019.4 LTS 설치: https://docs.microsoft.com/ko-kr/windows/mixed-reality/develop/unity/choosing-unity-version

MRTK 다운로드: https://www.microsoft.com/en-us/download/details.aspx?id=102778

MRTK를 사용한 유니티 초기 MR 환경 설정: https://docs.microsoft.com/ko-kr/windows/mixed-reality/develop/unity/tutorials/mr-learning-base-02?tabs=winxr

**!! Azure Spatial Anchor가 2019버전에서 호환성 이슈가 있어서 2020.3으로 해야함. 위 링크는 설치법만 참고 !!**

관련내용: https://docs.microsoft.com/ko-kr/windows/mixed-reality/develop/unity/choosing-unity-version

## Azure Spatial Anchors를 사용하여 Unity에서 빌드
ref: https://docs.microsoft.com/ko-kr/azure/spatial-anchors/unity-overview

개발자는 Azure Spatial Anchors를 사용하는 혼합 현실 애플리케이션을 만들고 배포하기 위해 Unity를 선택할 수 있습니다.

_버전 2.9 이상의 Azure Spatial Anchors SDK는 다음 패키지를 사용하여 Unity XR 플러그 인 프레임워크가 포함된 Unity 2020.3(LTS)에서 구성되어야 합니다._

AR Foundation: 4.0.12

Windows XR 플러그 인(HoloLens 디바이스 지원): 4.4.1

ARCore XR 플러그 인(Android 디바이스 지원): 4.0.12

ARKit XR 플러그 인(iOS 디바이스 지원): 4.0.12


_Azure Spatial Anchors SDK 버전 2.8 이하는 Unity XR 플러그 인 프레임워크를 지원하지 않으며 다음 패키지를 사용하여 Unity 2019.4(LTS)에서 구성해야 합니다._

** 현재 자습서에서 권장하는 버전 **

AR Foundation: 3.1.3

Windows Mixed Reality(HoloLens 디바이스 지원): 4.2.1

ARCore XR 플러그 인(Android 디바이스 지원): 3.1.3

ARKit XR 플러그 인(iOS 디바이스 지원): 3.1.3


_Azure Spatial Anchors SDK 다운로드 페이지: https://dev.azure.com/aipmr/MixedReality-Unity-Packages/_packaging?_a=package&feed=Unity-packages&package=com.microsoft.azure.spatial-anchors-sdk.core&protocolType=Npm&version=2.10.0-preview.1&view=versions_

## 빠른 시작: Azure Spatial Anchors를 사용하는 Unity HoloLens 앱 만들기

ref: https://docs.microsoft.com/ko-kr/azure/spatial-anchors/quickstarts/get-started-unity-hololens?tabs=azure-portal

Unity(LTS) 및 Visual Studio 2019 이상이 설치된 Windows 컴퓨터가 필요합니다. 

ASA SDK 버전 2.9 이상(Unity XR 플러그 인 프레임워크 사용)에서 Unity 2020 LTS 를 사용하거나 ASA SDK 버전 2.8 이하에서 Unity 2019 LTS 를 사용합니다. 

Visual Studio 설치에는 유니버설 Windows 플랫폼 개발 워크로드 및 Windows 10 SDK(10.0.18362.0 이상) 구성 요소가 포함되어야 합니다. 

Windows용 Git 및 Git LFS도 설치해야 합니다.


개발자 모드가 설정된 HoloLens 디바이스가 필요합니다. 

Windows 10 2020년 5월 업데이트가 디바이스에 설치되어 있어야 합니다. 

HoloLens의 최신 릴리스로 업데이트하려면 설정 앱을 열고 업데이트 및 보안 으로 이동한 다음, 업데이트 확인 을 선택합니다.

앱에서 SpatialPerception 기능을 사용하도록 설정해야 합니다. 이 설정은 빌드 설정 > 플레이어 설정 > 게시 설정 > 기능 에 있습니다.

앱에서 Windows Mixed Reality SDK 의 Virtual Reality Supported(가상 현실 지원)를 사용하도록 설정해야 합니다. 이 설정은 빌드 설정 > 플레이어 설정 > XR 설정 에 있습니다.

튜토리얼 에셋 최신 릴리즈: https://github.com/microsoft/MixedRealityLearning/releases/

## 빠른 시작: Azure Spatial Anchors를 사용하여 Unity Android 앱 만들기

ref: https://docs.microsoft.com/ko-kr/azure/spatial-anchors/quickstarts/get-started-unity-android?tabs=azure-portal

Android SDK 및 NDK 도구 및 OpenJDK 모듈이 있는 Android 빌드 지원 을 포함하여 Unity(LTS)가 설치된 Windows 또는 macOS 머신. ASA SDK 버전 2.9 이상(Unity XR 플러그 인 프레임워크 사용)에서 Unity 2020 LTS 를 사용하거나 ASA SDK 버전 2.8 이하에서 Unity 2019 LTS 를 사용합니다.

Windows에서 실행하는 경우 Windows용 Git 및 Git LFS도 필요합니다.

macOS에서 실행하는 경우 HomeBrew를 통해 Git이 설치됩니다. 터미널의 한 줄에 /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)" 명령을 입력합니다. 그런 다음, brew install git 및 brew install git-lfs를 실행합니다.

개발자 사용 및 ARCore 지원 Android 디바이스.

컴퓨터가 Android 디바이스와 통신하려면 추가 디바이스 드라이버가 필요할 수 있습니다. 추가 정보 및 지침은 여기를 참조하세요.

## 21.10.18 프로젝트 설정

MRTK 유니티 설정

https://docs.microsoft.com/ko-kr/learn/modules/mixed-reality-toolkit-project-unity/

안드로이드 설정 (현재 OpenXR과 버전 호환이 안 되는 이슈가 있음, ios와 동일한 버전 사용해야함)

https://docs.microsoft.com/ko-kr/windows/mixed-reality/mrtk-unity/supported-devices/using-ar-foundation?view=mrtkunity-2021-05