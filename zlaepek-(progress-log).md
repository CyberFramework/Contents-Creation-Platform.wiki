### 2021-06-23

https://github.com/Azure/azure-spatial-anchors-samples<br>
:azure-spatial-anchor-sample download<br>
(~~todo~~ done) 샘플 코드 다운로드, azure cloud 어떻게 사용하는 지 확인<br>


### 2021-09-13

(done) sharing service API<br>
https://zlaepek.azurewebsites.net/swagger/index.html<br>
- azure cosmos DB에 저장되어 있는 anchor를 device간 sharing 할 수 있도록 하는 API, web app<br>
![캡처](https://user-images.githubusercontent.com/69634389/134849739-90a7010c-5bb7-4476-ae3c-eba03dbef7f5.PNG)


(done) android sharing device sample app<br>
3번샘플 실행<br>
- anchor를 device간 sharing sample for android<br>
![KakaoTalk_20210913_123609454](https://user-images.githubusercontent.com/69634389/134849853-722d29fc-20cc-4d7f-bdc0-a0afab7bcba5.jpg)



(~~ing~~ done) running time 3D model importer 다운로드<br>
https://assetstore.unity.com/packages/tools/modeling/runtime-obj-importer-49547?locale=ko-KR<br>
:무료 asset 사용 시도, unity 상에서는 잘 작동되나, android bulid version에서는 안됨<br>

     1. (trying) 이 asset을 사용하여 android, hololens에서 사용 가능하게 만든다<br>
     2. 모든 환경에서 잘 작동하는 asset을 찾는다


### 2021-09-15


(todo)<br>

     1. (~~ing~~done) running time중 3D model을 불러올 수 있도록 한다 <br>
     1.1 홀로렌즈 상에서 작동되는 코드인지 확인한다 <br>
     2. AWS cloud에 3D model을 azure spatial anchor의 키와 매칭하여 업로드를 한다 <br>
     3. 업로드한 model들을 azure spatial anchor의 키에 맞게 프로그램 내애서 불러올 수 있도록 한다 <br>
     4. host가 물체와 interaction함으로써 수정된 정보(위치, 크기 등)을 AWS cloud에 업데이트 할 수 있도록 한다 <br>
     5. 같은 anchor를 보고 있는 client 역시 동일한 물체 상태를 볼 수 있도록, AWS cloud와 프로그램을 동기화 해준다 <br>

     -----------
     (시간이 된다면 추가작업)<br>

     1. host의 변경 (host만 interaction 할수 있다는 점을 보안하기 위해, host를 다른 사용자에게 이전하는 기능)<br>
     2. 사운드, 미디어 (youtube link를 통한 재생 구현)<br>


### 2021-09-15

(todo) anchor sharing device sample app - hololens ver 빌드 후 별도 테스트 필요<br>


### 2021-09-27

![3 shareModel](https://user-images.githubusercontent.com/69634389/134849212-b88faf80-0c46-4a83-8cfb-7f49254f1725.png)
(done) running time 3D model importer 작동<br>
    - pc, mobile 작동확인, 홀로렌즈 확인 필요<br>
(todo) check 작동 of running time 3D model importer on hololens<br>


### 2021-09-28

(~~ing~~ done) rotation, scale, transform 적용<br>
서버에서 정보를 받아와서 적용하는 것 구현<br>


### 2021-09-30

(done) 3d model upload (기존 url링크 활용)<br>
(todo) datatable type으로 select하여 활용방법<br>
![blueprint](https://user-images.githubusercontent.com/69634389/135455080-2d2d357f-fa14-44c6-b545-5005d2e3badf.PNG)
blue print 작성


### 2021-10-02
(done) upload "objfile runtime importer, aws instance server database query (mySQL)" - sql_objloader.unitypackage<br>
!주의) 빌드시 edit-> project setting-> grapics-> always included shader(?)-> 에서 standard(괄호 있는 셰이더) 를 포함해 줘야 빌드한 프로젝트에서 실행할 수 있음

### 2021-10-10
####회의 진행: <br>
objfile runtime importer (r, s, p) 수정 코드 전달완료, <br>
(~~todo~~ fail) 수요일 회의 전까지 runtime obj importer와 mrtk interaction code합체한 샘플 테스트 (복수의 android 기기간 model 위치 싱크 테스트) <br>
  - 생각보다 android의 정확도가 낮아 판별할 수 없음 (r,s,p) 중 p만 적용된 코드를 받음... <br>
(ing) hololens test용 프로젝트 및 개발환경 세팅 <br>

### 2021-10-12
(ing) hololens setting중 error발견

!주의) https://github.com/microsoft/MixedRealityToolkit-Unity/issues/8839 홀로렌즈 빌드시 error발생 -> 이대로 하면 해결<br>


### 2021-10-23
(ing hololens2 성능 테스트용 빌드 순서 작성)<br>
"Use Azure Spatial Anchors to anchor objects in the real world"<br>
 - https://docs.microsoft.com/ko-kr/learn/modules/azure-spatial-anchors-tutorials/<br>

   >사전준비<br>
    A Windows 10 PC configured with the correct tools<br>
    - https://docs.microsoft.com/en-us/windows/mixed-reality/develop/install-the-tools<br>
   >   >(using unity)
        Windows 10 - (home:done)
        Visual Studio 2019 (16.8 이상) - (home:16.9.3)
   >   >   >C++를 사용한 데스크톱 개발 (home:done)
            UWP(유니버설 Windows 플랫폼) 개발 (home:done)
   >   >   >   >Windows 10 SDK 버전 10.0.19041.0 또는 10.0.18362.0 (home:둘다 추가함)
                USB 장치 연결(USB를 통해 HoloLens 배포/디버깅에 필요) (home:done)
                C++(v142) 유니버설 Windows 플랫폼 도구(유니티 사용 시 필요) HoloLens(1세대) (home:1세대 아니지만)
   >   >   >Unity를 사용한 게임 개발( Unity 를 사용할 계획인 경우 ) (home:done)
            
   >Windows 10 SDK 10.0.18362.0 or later<br> (home:10.0.19041.0 또는 10.0.18362.0 둘다 추가함)
    A HoloLens 2 device configured for development<br> .................................................................................
    _**Unity Hub with Unity 2020.3.X/2019.4.X installed and the Universal Windows Platform Build Support module added<br> (home:2020.3.6f1, UWP module)**_

   >Set up a mixed reality project in Unity module<br>
   >   >- https://docs.microsoft.com/en-us/learn/modules/mixed-reality-toolkit-project-unity/<br>
        0. 사전준비
        A Windows 10 PC configured with the correct tools<br>
        Windows 10 SDK 10.0.18362.0 or later<br>
        _**Unity Hub with Unity 2019.4.X installed<br>**_
        Mixed Reality Feature Tool<br> (home:done)
        Basic familiarity with Unity - interface, scene creation, package import, addition of GameObjects to a scene<br> (??)

        1. introduction
------------------------------------------------------------------------------------------
    Mixed Reality Feature Tool<br>
    Basic familiarity with Unity - interface, scene creation, package import, addition of GameObjects to a scene<br>
    Completed the Create a Spatial Anchors resource section of the Quickstart: Create a Unity HoloLens app that uses Azure Spatial Anchors tutorial<br>


    

이 모듈은 이러한 학습 경로의 일부입니다.<br>
HoloLens 2 fundamentals: develop mixed reality applications<br>
    
에뮬레이터 시작에 대한 내용<br>
https://docs.microsoft.com/en-us/windows/mixed-reality/develop/advanced-concepts/using-the-hololens-emulator<br>
Hyper-V 를 지원해야함<br>
    
    
    