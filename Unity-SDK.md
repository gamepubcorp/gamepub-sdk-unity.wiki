## 시작하기

### SDK 다운로드

최신 버전의 GamePub SDK for Unity 를 받으려면 [Resources/Downloads](https://docs.igamepub.co.kr/gamepub-sdk-guide/resources/downloads) 에서 `.unitypackage` 파일을 다운로드하십시오.

### 프로젝트에 추가하기(import)

Unity 프로젝트를 연 상태에서 다운로드 한`.unitypackage` 파일을 두 번 클릭합니다. 여기에 표시된대로 패키지의 모든 항목을 가져옵니다:

![import unity package](https://user-images.githubusercontent.com/72954886/96225015-64de4c80-0fcb-11eb-89a6-4f1bc4a5485b.png)

### Unity Scene 에 GamePubSDK 프리펩 추가하기

패키지를 가져온 후 **Project** 패널에서 `Assets/GamePubSDK/` 아래에 **GamePubSDK** 프리펩을 찾을 수 있습니다. 
게임 인트로 씬의 **Hierarchy** 패널로 드래그합니다:

![add prefab](https://user-images.githubusercontent.com/72954886/96225043-70317800-0fcb-11eb-9b47-0a74f3126599.png)

### 기본 환경 설정

#### 공통

메뉴 GamePubSDK > Edit Settings 을 클릭하면 설정화면이 나옵니다.

![sdk server setting](https://user-images.githubusercontent.com/72954886/129674297-aa120bbb-e20d-41a7-8d11-b32c9517a3a3.png)

* Sdk App ID : SDK Admin 에 등록된 APP ID
* Test Build : 설정시 Debug.Log 가 자동 비활성화

#### Android

##### Firebase 안드로이드 앱 설정
* Android 앱 등록
* 업로드 키 인증서 등록 (APK 빌드 시 사용한 Keystore의 SHA-1)
* google-services.json 다운로드

##### google-services.json 파일 변환 (Firebase Unity SDK 를 사용중인 경우에는 하지 않아도 됩니다.)
1. google-services.json 파일을 xml 형태로 변환합니다. 파일 변환은 [Convert google-services.json to values XML](https://dandar3.github.io/android/google-services-json-to-xml.html) 에서 지원합니다.
2. 변환된 google-services.xml 파일은 `Assets/Plugins/Android/res/values`  에 복사합니다.

##### 스토어 설정 launcherTemplate.gradle

```groovy
android {
    ...
    defaultConfig {
        ...       
        resValue "string", "android_store", "Google" //or One
        resValue "string", "onestore_license_key", "licence-key-input"        
    }
    ...
```

| Key                  | Desc                     |
| -------------------- | ------------------------ |
| android_store        | 스토어 설정(Google, One) |
| onestore_license_key | 원스토어 라이센스 키     |



## 의존성 설정

### Android Gradle 사용시
Assets > Plugins > Android > gradle guide 를 참고해주세요.

* mainTemplate.gradle

```
dependencies {
    implementation fileTree(dir: 'libs', include: ['*.jar'])

    implementation 'io.github.gamepubcorp:pubsdk:0.3.41' //added

    implementation 'com.google.code.gson:gson:2.8.5' //added
    implementation "org.jetbrains.kotlin:kotlin-stdlib-jdk7:1.3.11" //added

**DEPS**}
```

* launcherTemplate.gradle

```
dependencies {
    implementation project(':unityLibrary')
    implementation 'androidx.multidex:multidex:2.0.1' //added
    }

android {
    compileSdkVersion **APIVERSION**
    buildToolsVersion '**BUILDTOOLS**'

    compileOptions {
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
    }

    defaultConfig {
        minSdkVersion **MINSDKVERSION**
        targetSdkVersion **TARGETSDKVERSION**
        applicationId '**APPLICATIONID**'
        ndk {
            abiFilters **ABIFILTERS**
        }
        versionCode **VERSIONCODE**
        versionName '**VERSIONNAME**'

        multiDexEnabled true //added

        resValue("string", "facebook_app_id", "com.your.app.id.here") //added
        resValue("string", "google_web_client_id", "com.your.client.id.here") //added
    }
    ...
```


* gradleTemplate.properties

```
android.useAndroidX=true
android.enableJetifier=true
```

* baseProjectTemplate.gradle

```
allprojects {
    buildscript {
        repositories {**ARTIFACTORYREPOSITORY**
            google()
            mavenCentral()
            maven {
                url "https://s01.oss.sonatype.org/content/repositories/releases/"
            }
        }

        dependencies {            
            classpath 'com.android.tools.build:gradle:3.4.0'
            classpath "org.jetbrains.kotlin:kotlin-gradle-plugin:1.3.11"
            classpath 'com.google.gms:google-services:4.3.0'
            **BUILD_SCRIPT_DEPS**
        }
    }

    repositories {**ARTIFACTORYREPOSITORY**
        google()
        mavenCentral()
        maven {
            url "https://s01.oss.sonatype.org/content/repositories/releases/"
        }
        flatDir {
            dirs "${project(':unityLibrary').projectDir}/libs"
        }
    }
}

task clean(type: Delete) {
    delete rootProject.buildDir
}
```
### iOS PodFile 사용시
Assets > GamePubSDK > Editor > CocoaPods 를 참고해주세요.

* Cocoapods 설치

```
$ sudo gem install cocoapods
```

* Podfile 사용자 정의시 설정 방법

특정버전 고정:
```
pod 'PubSDK', '0.3.13'
```

* Podfile_2019_4 파일 전체내용

```
source 'https://github.com/CocoaPods/Specs.git'
platform :ios, '10.0'

target 'UnityFramework' do
    pod 'PubSDK'
end

target 'Unity-iPhone' do
end
use_frameworks!
```

### Resolver 사용시(Firebase 사용시 자동설치되는 모듈.)

Resolver 사용시에는 별도로 pod 이 실행되기 때문에 iOS Dependency Manager 를 None 으로 설정해주시기 바랍니다.

![ios depend](https://user-images.githubusercontent.com/72954886/129675921-a0020712-deb4-4b97-9758-46881f6c8a9b.png)

* PubSDKDependencies.xml

``` xml
<?xml version="1.0" encoding="utf-8"?>
<dependencies>
    <iosPods>
        <iosPod name="PubSDK" minTargetSdk="10.0" version="0.3.13">
        </iosPod>        
    </iosPods>
    <androidPackages>
        <androidPackage spec="io.github.gamepubcorp:pubsdk:[0.3.41]"/>        
        <repositories>
            <repository>https://s01.oss.sonatype.org/content/repositories/releases</repository>
        </repositories>
        <androidPackage spec="com.google.code.gson:gson:2.8.5"/>
        <androidPackage spec="org.jetbrains.kotlin:kotlin-stdlib-jdk7:1.3.11"/>
    </androidPackages>
</dependencies>
```

### Unity 2019 하위 버전에서 사용법

* mainTemplate.gradle

```
// GENERATED BY UNITY. REMOVE THIS COMMENT TO PREVENT OVERWRITING WHEN EXPORTING AGAIN
buildscript {
	repositories {        
		google()
		jcenter()
		maven {
                url "https://s01.oss.sonatype.org/content/repositories/releases"
        }
	}

	dependencies {
            classpath 'com.android.tools.build:gradle:3.4.0'
			classpath "org.jetbrains.kotlin:kotlin-gradle-plugin:1.3.11"
			classpath 'com.google.gms:google-services:4.3.0'
	}
}

allprojects {
   repositories {	   
	   google()
	   jcenter()
	   maven {
		   url "https://s01.oss.sonatype.org/content/repositories/releases"
		}
		flatDir {
			dirs 'libs'
		}
   }
}

([rootProject] + (rootProject.subprojects as List)).each {
	ext {
		it.setProperty("android.useAndroidX", true)
		it.setProperty("android.enableJetifier", true)
	}
}

apply plugin: 'com.android.application'

dependencies {
	implementation fileTree(dir: 'libs', include: ['*.jar'])

	implementation 'io.github.gamepubcorp:pubsdk:0.3.41'

	implementation 'com.google.code.gson:gson:2.8.5'
	implementation "org.jetbrains.kotlin:kotlin-stdlib-jdk7:1.3.11"	

	**DEPS**
}

android {
	compileSdkVersion **APIVERSION**
	buildToolsVersion '**BUILDTOOLS**'

	compileOptions {
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
    }

	defaultConfig {
		minSdkVersion **MINSDKVERSION**
		targetSdkVersion **TARGETSDKVERSION**
		applicationId '**APPLICATIONID**'
		ndk {
            abiFilters **ABIFILTERS**
        }
		versionCode	**VERSIONCODE**
		versionName	'**VERSIONNAME**'

		multiDexEnabled true

		resValue("string", "facebook_app_id", "com.your.app.id.here") //added
		resValue("string", "google_web_client_id", "com.your.client.id.here") //added
	}
	...
}

**SOURCE_BUILD_SETUP**
```

* Podfile_2017_4 파일 전체내용

```
source 'https://github.com/CocoaPods/Specs.git'
platform :ios, '10.0'

target 'Unity-iPhone' do
    use_frameworks!
    pod 'PubSDK', '~> 0.3.13'
end
```

## 로그인 환경설정
### Android
#### 구글 로그인

1. Firebase 콘솔 > 프로젝트 설정 > 일반 > 지원 이메일 설정

![support email](https://user-images.githubusercontent.com/72954886/132199848-9b0f6023-5940-428d-9ee7-fce8ec59598b.png)

2. Firebase 앱 등록과 인증서 지문을 등록하면 API 키가 자동생성됩니다.

![aos-google-step1](https://user-images.githubusercontent.com/72954886/124858036-4c461480-dfe8-11eb-8e83-376d4daa7b29.png)

3. [Google API 콘솔](https://console.developers.google.com/apis/credentials) 에 접속합니다.
4. 클라이언트 ID (Web Client ID) 를 복사합니다.

![aos-google-step2](https://user-images.githubusercontent.com/72954886/127124463-9666d7e0-1d51-46bb-adaf-d0c4b261dc4f.png)

#### 페이스북 로그인

[Developer Facebook Console](https://developers.facebook.com/apps) > 앱 ID 복사

#### 애플 로그인

1. Identifiers 메뉴로 이동 후 "+" 버튼을 클릭해주세요.

![apple developer](https://user-images.githubusercontent.com/72954886/101319035-9de8be00-38a4-11eb-85cc-910c28f233c9.png)

2. 애플 로그인(Sign In with Apple)을 진행한 유저의 정보를 전달받기 위한 Services ID를 등록하겠습니다.

![service-id-setting](https://user-images.githubusercontent.com/72954886/132818034-b52c479b-640e-4196-8ba6-2356afb7097a.png)

* Description : 애플 로그인시 게임명이 노출될 공간입니다. (변경이 가능합니다)
* Identifier : com.gamepub 도메인명이 포함되도록 작성해주세요. (단, AppID 와 다르게 작성해주세요.)

![register-service-id](https://user-images.githubusercontent.com/72954886/132818071-e5b0b0ab-cd21-4d3d-b715-a1171bad8360.png)

3. Services ID가 등록되었다면 Identifiers 메뉴 리스트에서 등록한 Services ID를 클릭하여 설정 페이지로 이동해주세요.

![service id config](https://user-images.githubusercontent.com/72954886/101322397-4cdbc880-38aa-11eb-8107-2b73d95be58a.png)

* Primary App ID : 연결할 앱 ID 를 선택해주세요
* Domains and Subdomains : 시스템팀에 문의해주세요.
* Return URLs : 시스템팀에 문의해주세요.

![auth-config](https://user-images.githubusercontent.com/72954886/132829133-41eb9394-ef27-4f5a-b74c-356f63a49ff6.png)

4. Save 후 Service ID 는 개발사에 전달해주세요.
5. 아래 apple_client_id 값으로 Service ID 를 넣어주시면 됩니다.

##### launcherTemplate.gradle 설정

```groovy
android {
    ...
    defaultConfig {
        ...       
        resValue("string", "facebook_app_id", "com.your.app.id.here")
        resValue("string", "google_web_client_id", "com.your.client.id.here")
        resValue("string", "apple_client_id", "com.your.client.id.here")
    }
    ...
```

| 값                   | 설명                                                         |
| -------------------- | ------------------------------------------------------------ |
| facebook_app_id      | 페이스북에서 발급 받은 앱ID                                  |
| google_web_client_id | [Google API 콘솔](https://console.developers.google.com/apis/credentials)에서 프로젝트와 OAuth 2.0 항목을 선택하면 기존 프로젝트의 웹 클라이언트 ID를 확인할 수 있습니다.(웹 애플리케이션 유형) |


### iOS
#### 구글 로그인

* Firebase 앱 등록

![ios-google-step1](https://user-images.githubusercontent.com/72954886/124858249-a8109d80-dfe8-11eb-8c9f-b928d7b9d188.png)

* [Google API 콘솔](https://console.developers.google.com/apis/credentials) 에 접속합니다.

![ios-google-step2](https://user-images.githubusercontent.com/72954886/124858359-db532c80-dfe8-11eb-9c51-9a31cc8ec1bc.png)

* 클라이언트ID (google_web_client_id) 와 iOS URL 스키마 (REVERSED Client ID) 를 복사합니다.

![ios-google-step3](https://user-images.githubusercontent.com/72954886/124858388-ea39df00-dfe8-11eb-87b1-9f68d6efe2b4.png)

#### 페이스북 로그인

* [Developer Facebook Console](https://developers.facebook.com/apps) > 앱 ID 복사

#### 애플 로그인

* Apple Developer Center 설정

![sign apple 1](https://user-images.githubusercontent.com/72954886/123914456-61082400-d9ba-11eb-97a6-39c068111f96.png)

* GamePub iOS SDK 탭 > Apple Login 활성화 시 유니티 빌드후 자동 적용

##### Preferences > GamePub SDK 탭을 통해서 설정.
- [Google API 콘솔](https://console.developers.google.com/apis/credentials)에서 프로젝트와 OAuth 2.0 항목을 선택하면 기존 프로젝트의 웹 클라이언트 ID 와 iOS URL 스키마를 확인할 수 있습니다.(iOS 플랫폼을 확인해주세요)
- Facebook App ID 에 값을 입력합니다.
- 애플로그인을 활성화시키면 유니티 빌드시 Capability 설정까지 자동으로 설정됩니다.


![sdk settings](https://user-images.githubusercontent.com/72954886/129674322-269060a5-89f9-412d-9fa8-bb2b9268adaa.png)

| 값                 | 설명                                                         |
| ------------------ | ------------------------------------------------------------ |
| Facebook App ID    | 페이스북에서 발급 받은 앱ID                                  |
| Google Client ID   | [Google API 콘솔](https://console.developers.google.com/apis/credentials)에서 프로젝트와 OAuth 2.0 항목을 선택하면 기존 프로젝트의 웹 클라이언트 ID를 확인할 수 있습니다.(iOS 플랫폼을 확인해주세요) |
| REVERSED Client ID | [Google API 콘솔](https://console.developers.google.com/apis/credentials)에서 프로젝트와 OAuth 2.0 항목을 선택하면 기존 프로젝트의 iOS URL 스키마를 확인할 수 있습니다.(iOS 플랫폼을 확인해주세요) |


## 초기화
### SetupSDK 구현부

```
GamePubSDK.Ins.SetupSDK(result =>
{
    result.Match(
        value =>
        {
            //value.Code = 0
            //value.Msg = "setupSDK Success"
        },
        error =>
        {
            //error.Code
            //error.Message
        });
});
```
### 에러 코드

| Error                    | Error Code | Description                                        |
| ------------------------ | ---------- | -------------------------------------------------- |
| PUB_NETWORK_ERROR        | 1002       | 네트워크 연결 안됨                                 |
| PUB_API_ERROR_NO_DATA    | 2001       | 어드민에 설정된 데이터가 없습니다.                 |
| PUB_SERVICE_TIMEOUT      | -3         | 구글 결제 서버 접속실패 : 요청응답에 대한 시간초과 |
| PUB_SERVICE_DISCONNECTED | -1         | 구글 결제 서버 접속실패 : 접속이 끊어짐            |
| PUB_SERVICE_UNAVAILABLE  | 2          | 구글 결제 서버 접속실패 : 네트워크 연결이 끊어짐   |
| PUB_BILLING_UNAVAILABLE  | 3          | 구글 결제 서버 접속실패 : 구글 로그인 필요         |
| PUB_SERVICE_ERROR        | 6          | 구글 결제 서버 접속실패 : 에러                     |


## 로그인/로그아웃/탈퇴/검증

### 로그인 구현부

```c#
public class MainController : MonoBehaviour
{    
    public void OnClickExampleLogin()
    {        
        GamePubSDK.Ins.Login(PubLoginType.GOOGLE,
            PubAccountServiceType.ACCOUNT_LOGIN, result =>
            {
                result.Match(
                    value =>
                    {
                        UpdateLoginResult(value);
                    },
                    error =>
                    {
                        messageText.text = error.Message;
                    });
            });
    }
    ...
```

### 로그인 결과처리

```c#
public void UpdateLoginResult(PubLoginResult result)
{
    if (result != null)
    {            
        if (result.ResponseCode == (int)PubApiResponseCode.SUCCESS)
        {
            if (result.UserLoginInfo.Status == (int)PubAccountStatus.B)
            {
                messageText.text = result.UserLoginInfo.BlockMessage;
                popup_panel.SetActive(true);
            }
            else if (result.UserLoginInfo.Status == (int)PubAccountStatus.U)
            {                    
                SceneManager.LoadSceneAsync("Main");
            }
            else if (result.UserLoginInfo.Status == (int)PubAccountStatus.S)
            {                                        
                messageText.text = "탈퇴된 계정입니다.";
                popup_panel.SetActive(true);
            }
        }
        else if (result.ResponseCode == (int)PubApiResponseCode.SERVICE_MAINTENANCE)
        {
            messageText.text = result.Maintenance.Message;
            popup_panel.SetActive(true);
        }        
    }
}
```

LoginType 정의
```
public enum PubLoginType
{
    NONE,
    GOOGLE,
    FACEBOOK,
    GUEST,
    APPLE,
}
```

AccountServiceType 정의
```
public enum PubAccountServiceType
{
    NONE,
    ACCOUNT_LOGIN,      //로그인
    ACCOUNT_CONVERSION, //계정전환
    ACCOUNT_LINK,       //계정연동
}
```

PubUserLoginInfo 정의
```
public class PubUserLoginInfo
{    
    public string AccountID { get { return accountID; } }           //계정ID
    public string Language { get { return language; } }             //계정 언어
    
    public string RegDate { get { return regDate; } }               //계정 생성 일시
    public string SecedeDate { get { return secedeDate; } }         //탈퇴 요청 일시
    public string SecedeWaitDate { get { return secedeWaitDate; } } //탈퇴 처리 일시
    public string BlockDate { get { return blockDate; } }           //차단 시작 일시
    public string BlockExpire { get { return blockExpire; } }       //차단 만료 일시
    public string BlockMessage { get { return blockMessage; } }     //차단 메시지

    public int AppId { get { return appId; } }                      //프로젝트 아이디
    public int IntDate { get { return intDate; } }                  //가입일자
    public int Status { get { return status; } }                    //계정 상태
    public bool AgreePush { get { return agreePush; } }             //푸쉬 동의
    public bool AgreeNight { get { return agreeNight; } }           //야간 푸쉬 동의
    public bool AgreeAd { get { return agreeAd; } }                 //광고 푸쉬 동의
    public int BlockReason { get { return blockReason; } }          //차단 사유 코드
}
//Status
U : 정상
S : 탈퇴
B : 차단
//BlockReason
0 : 정상
100 : 관리자
200 : 로그인검증오류
300 : 구글결제사용자환불
```

PubMaintenance 정의
```
public class PubMaintenance
{        
    public int AppId { get { return appId; } }              //프로젝트 아이디

    public string Store { get { return store; } }           //스토어
    public string StartDate { get { return startDate; } }   //공지 노출 시작시점
    public string EndDate { get { return endDate; } }       //공지 노출 종료시점
    public string Link { get { return link; } }             //클릭 링크 경로
    public string RegDate { get { return regDate; } }       //등록 날짜
    public string Language { get { return language; } }     //언어코드
    public string Message { get { return message; } }       //내용
}
```

### 자동로그인
```
if (GamePubSDK.Ins.GetActiveLoginType() != PubLoginType.NONE)
{
    GamePubSDK.Ins.Login(GamePubSDK.Ins.GetActiveLoginType(),
    PubAccountServiceType.ACCOUNT_LOGIN, result =>
    {
        result.Match(
            value =>
            {                
                UpdateLoginResult(value);
            },
            error =>
            {
                //error.Message
            });
    });
}
```
#### 성공코드

| ResponseCode        | Code | Description |
| :------------------ | :--- | :---------- |
| SUCCESS             | 1000 | 성공        |
| SERVICE_MAINTENANCE | 1006 | 서버 점검   |

#### 에러코드

| ResponseCode               | Code | Description   |
| :------------------------- | :--- | :------------ |
| CANCEL                     | 1001 | 사용자 취소   |
| NETWORK_ERROR              | 1002 | 네트워크 에러 |
| SERVER_ERROR               | 1003 | 서버 에러     |
| AUTHENTICATION_AGENT_ERROR | 1004 | 인증 실패     |
| USER_IP_BLOCK              | 1005 | IP 제재       |



### 로그아웃 구현부

```
GamePubSDK.Ins.Logout(result =>
{
    result.Match(
        value =>
        {
            UpdateRawSection(value);            
        },
        error =>
        {
            UpdateRawSection(error);
        });
});
```

### 탈퇴

```
GamePubSDK.Ins.Secede(result =>
{
    result.Match(
        value =>
        {
            UpdateRawSection(value);            
        },
        error =>
        {
            UpdateRawSection(error);
        });
});
```

#### 에러코드

| Error Code | Description      |
| ---------- | ---------------- |
| 102        | DB 프로세스 오류 |
| 202        | 계정 탈퇴 불가   |
| 1002       | 네트워크 에러    |


### 탈퇴취소

```
GamePubSDK.Ins.SecedeCancel(GamePubSDK.Ins.GetActiveLoginType(), result =>
{
    result.Match(
        value =>
        {
            UpdateRawSection(value);            
        },
        error =>
        {
            UpdateRawSection(error);
        });
});
```

#### 에러코드

| Error Code | Description        |
| ---------- | ------------------ |
| 102        | DB 프로세스 오류   |
| 202        | 계정 탈퇴취소 불가 |
| 1002       | 네트워크 에러      |


### 로그인 검증

server to server 참고

## 계정 전환/연동
게스트 계정을 영구계정으로 전환시켜주는 기능입니다.(게스트계정만 사용 가능합니다.)

>전환화면 UI는 개발사에서 구현해주세요.

### 계정전환
```c#
GamePubSDK.Ins.Login(PubLoginType.GOOGLE,
    PubAccountServiceType.ACCOUNT_CONVERSION, result =>
    {
        result.Match(
            value =>
            {
                UpdateUserInfo(value);                        
            },
            error =>
            {
                UpdateRawSection(error);
            });
    });
```
#### 에러코드

| Error Code | Description                    |
| ---------- | ------------------------------ |
| 102        | DB 프로세스 오류               |
| 201        | Before - 게스트 계정 호출 가능 |
| 202        | Before - 계정 정지             |
| 203        | Before - 계정 탈퇴 유예기간    |
| 301        | New - 계정 사용중              |
| 302        | New - 계정 정지                |
| 303        | New - 계정 탈퇴 유예 기간      |
| 1002       | 네트워크 에러                  |



### 계정연동

하나의 게임 계정에 복수 개의 소셜계정(구글/페이스북 등)을 연결/해제할 수 있는 기능입니다.(최소 연동 소셜 계정은 1가지입니다.)

>연동화면 UI는 개발사에서 구현해주세요.

#### 구현
```
GamePubSDK.Ins.Login(PubLoginType.GOOGLE,
    PubAccountServiceType.ACCOUNT_LINK, result =>
    {
        result.Match(
            value =>
            {
                UpdateUserInfo(value);
            },
            error =>
            {
                UpdateRawSection(error);
            });
    });
```

#### 에러코드

| Error Code | Description                      |
| ---------- | -------------------------------- |
| 102        | DB 프로세스 오류                 |
| 201        | Before - 계정 정보 불일치        |
| 202        | Before - 게스트 계정 호출 불가   |
| 203        | Before - 이미 등록된 로그인 수단 |
| 204        | Before - 계정 정지               |
| 205        | Before - 계정 탈퇴 유예기간      |
| 301        | New - 계정 사용중                |
| 302        | New - 계정 정지                  |
| 303        | New - 계정 탈퇴 유예 기간        |
| 1002       | 네트워크 에러                    |



## 결제

### 결제 초기화

소비되지 않은 결제건에 대하여 처리후 결제정보리스트를 전달해줍니다. (로그인후에만 호출가능)

```c#
GamePubSDK.Ins.InitBilling(result =>
{
    result.Match(
        value =>
        {
            foreach(PubPurchaseData data in value.PurchaseResultList)
            {
                UpdateRawSection(data);
            }
        },
        error =>
        {
            UpdateRawSection(error);
        });
});
```



### 인앱 상품 조회

인앱 상품목록을 가져옵니다.
```c#
GamePubSDK.Ins.GetProductList().InAppProducts;
```
##### PubInAppProduct 정의

```c#
public class PubInAppProduct
{
        public string ProductID { get { return productId; } } //인앱상품 아이디
        public string Currency { get { return currency; } }		//통화코드
        public string Price { get { return price; } }					//가격
        public string Title { get { return title; } }					//상품 제목
        public string Decs { get { return decs; } }						//상품 설명
}
```



### 인앱 상품 결제

아래 함수 하나로 구글, 애플 결제가 가능합니다.
```
// productId : 스토어에 등록된 상품ID
// serverId  : 결제를 진행한 캐릭터의 서버아이디
// playerId  : 결제를 진행한 캐릭터의 캐릭터 아이디
// etc       : 결제를 진행한 캐릭터 기타 정보
GamePubSDK.Ins.InAppPurchase(
            "productId",
            "serverId",
            "playerId",
            "etc",
            result =>
        {
            result.Match(
                value => {
                    UpdateRawSection(value);
                },
                error => {
                    UpdateRawSection(error);
                });
        });
```
##### 에러코드

| Error Code | Description                 |
| ---------- | --------------------------- |
| 102        | DB 프로세스 오류            |
| 104        | 호출 정보 확인 필요         |
| 201        | 계정 정보 조회 불가         |
| 102        | DB 프로세스 오류            |
| 201        | 계정 정보 조회 불가         |
| 201        | result - 결제 정보 불일치   |
| 201        | sendItme - 결제 정보 불일치 |
| 202        | 영수증 검증 실패            |
| 1001       | 사용자 결제 취소            |
| 1002       | 네트워크 에러               |



##### PurchaseInfo 정의

결제 성공 후 결제한 아이템의 정보입니다.
```c#
public class PubPurchaseData
{
    		public int IntDate { get { return intDate; } }              		//구매한 날짜
        public int Status { get { return status; } }                		//결제시도 결과
        public string Tid { get { return tid; } }                   		//결제시도시 PUB 서버로 부터 받은 고유아이디
        public string ServerId { get { return serverId; } }         		//게임 서버 아이디
        public string PlayerId { get { return playerId; } }         		//게임 캐릭터 아이디
        public string Etc { get { return etc; } }                   		//게임서버 아이템 지급 요청 시 전달 값
        public string ProductId { get { return productId; } }       		//인앱 상품 아이디
        public string VoidedTid { get { return voidedTid; } }       		//개인 환불 TID
        public string ItemSendCode { get { return itemSendCode; } } 		//Item 발송 결과
        public string Reward { get { return reward; } }             		//인게임 아이템 지급 목록
        public string ReceiptPayLoad { get { return receiptPayLoad; } }	//결제 영수증
}
//Status
1 : 가결제
100 : 결제완료
200 : 아이템지급
300 : 개인환불
400 : 개인환불 재결제
//ItemSendCode (0:실패, 1:성공)
```
### 결제 아이템 지급
server to server 참고

## 기타 API

### 쿠폰

>쿠폰을 입력 받는 UI는 개발사에서 구현해주세요.



#### 쿠폰 사용
```
// key       : 발급받은 쿠폰 키
// serverId  : 캐릭터의 서버아이디
// playerId  : 캐릭터의 캐릭터 아이디
// etc       : 캐릭터의 기타 정보
GamePubSDK.Ins.CouponUse(key, serverId, playerId, etc, result =>
{
    result.Match(value =>
    {
        Debug.Log(value.Code);
        Debug.Log(value.Msg);
    }, error =>
    {
        Debug.Log(error.Message);
    });
});
```

##### 에러코드

| Error Code | Description             |
| ---------- | ----------------------- |
| 101        | 성공                    |
| 102        | DB 프로세스 오류        |
| 103        | 입력 문자열 부족        |
| 104        | 회원정보 조회 불가      |
| 401        | 쿠폰 호출 횟수 초과     |
| 402        | 쿠폰 사용 기간 아님     |
| 403        | 쿠폰 사용 횟수 초과     |
| 404        | 이미 사용된 쿠폰        |
| 405        | 인게임 아이템 지급 실패 |
| 406        | 아이템 지급 URL 없음    |
| 1002       | 네트워크 에러           |



#### 쿠폰 아이템 지급

server to server 참고

### 사용자 정보 설정

사용자 언어, 푸시, 야간푸시, 광고푸시를 설정할 수 있습니다.
>on/off 설정하는 UI는 개발사에서 구현해주세요.

#### 푸시 설정
```
// languageCode : 언어 코드
// push         : 푸시
// pushNight    : 야간 푸시
// pushAd       : 광고 푸시
GamePubSDK.Ins.UserInfoUpdate(
    PubLanguageCode,
    push,
    pushNight,
    pushAd,
    result =>
    {
        result.Match(
            value =>
            {
                //value.AgreePush
            },
            error =>
            {
                //error.Message
            });
    });
```
##### 에러코드

| Error Code | Description            |
| ---------- | ---------------------- |
| 102        | DB 프로세스 오류       |
| 201        | 회원정보 업데이트 불가 |
| 1002       | 네트워크 에러          |



### 공지사항

>공지사항 UI는 개발사에서 구현해주세요.



```
GamePubSDK.Ins.OpenNotice(result =>
{
    result.Match(
        value =>
        {            
            for(int i=0; i<value.NoticeList.Length; i++)
            {                        
                //value.NoticeList[i].Title;
                //value.NoticeList[i].Contents;
            }
        },
        error =>
        {
            //error.Message
        });
});
```
#### 에러 코드

| Error                 | Error Code | Description        |
| --------------------- | ---------- | ------------------ |
| PUB_API_ERROR_NO_DATA | 2001       | 데이터가 없습니다. |
| PUB_NETWORK_ERROR     | 1002       | 네트워크 에러      |

PubNoticeData 정의

```
public class PubNoticeData
{    
    public string Type { get { return type; } }
    public string Title { get { return title; } }
    public string Contents { get { return contents; } }
    public string ImageURL { get { return imageURL; } }
    public string Link { get { return link; } }
    public string StartDate { get { return startDate; } }
    public string EndDate { get { return endDate; } }
    public string RegDate { get { return regDate; } }
}
```

### 고객지원

게임펍 어드민에 설정된 고객센터 URL 로 이동됩니다.

```
GamePubSDK.Ins.OpenHelpURL(result =>
{
    result.Match(
        value => {            
        },
        error => {            
        });
});
```

#### 에러 코드

| Error                 | Error Code | Description        |
| --------------------- | ---------- | ------------------ |
| PUB_API_ERROR_NO_DATA | 2001       | 데이터가 없습니다. |
| PUB_NETWORK_ERROR     | 1002       | 네트워크 에러      |


### 이용약관

이용약관 UI를 호출합니다.

>대시보드 - 약관 - 이용약관 설정 항목를 설정해주세요.



```c#
GamePubSDK.Ins.OpenPolicyLink(PubPolicyType.SERVICE, result =>
{
    result.Match(
        value =>
        {
            UpdateRawSection(value);
        },
        error =>
        {
            UpdateRawSection(error);
        });
});
```

#### 에러 코드

| Error                 | Error Code | Description        |
| --------------------- | ---------- | ------------------ |
| PUB_API_ERROR_NO_DATA | 2001       | 데이터가 없습니다. |
| PUB_NETWORK_ERROR     | 1002       | 네트워크 에러      |

### 개인정보취급방침
개인정보 취급방침 UI를 호출합니다.
>대시보드 - 약관 - 개인정보처리방침 설정 항목를 설정해주세요.


```c#
GamePubSDK.Ins.OpenPolicyLink(PubPolicyType.PRIVACY, result =>
{
    result.Match(
        value =>
        {
            UpdateRawSection(value);
        },
        error =>
        {
            UpdateRawSection(error);
        });
});
```

#### 에러 코드

| Error                 | Error Code | Description        |
| --------------------- | ---------- | ------------------ |
| PUB_API_ERROR_NO_DATA | 2001       | 데이터가 없습니다. |
| PUB_NETWORK_ERROR     | 1002       | 네트워크에러       |

### 환불규정
환불규정 UI를 호출합니다.
>대시보드 - 약관 - 환불정책 설정 항목를 설정해주세요.


```c#
GamePubSDK.Ins.OpenPolicyLink(PubPolicyType.REFUND, result =>
{
    result.Match(
        value =>
        {
            UpdateRawSection(value);
        },
        error =>
        {
            UpdateRawSection(error);
        });
});
```

#### 에러 코드

| Error                 | Error Code | Description        |
| --------------------- | ---------- | ------------------ |
| PUB_API_ERROR_NO_DATA | 2001       | 데이터가 없습니다. |
| PUB_NETWORK_ERROR     | 1002       | 네트워크 에러      |


### 원격 구성
대시보드 - 게임 - 원격구성 을 통해 설정된 값을 불러옵니다.

#### 원격구성 동기화 진행

```
GamePubSDK.Ins.SyncRemoteConfig(result =>
{
    result.Match(value =>
    {
        UpdateRawSection(value);        
    }, error =>
    {
        UpdateRawSection(error);
    });
});
```

#### 원격구성 값 가져오기

```
string strValue = GamePubSDK.Ins.GetValue("key");
```

### 이미지배너 구성
대시보드 - 운영 - 이미지배너 를 통해 설정된 값을 불러옵니다.

#### 이미지배너 데이터 가져오기
```c#
// Github 샘플프로젝트 참고바랍니다.
GamePubSDK.Ins.GetImageBanner(result =>
{
    result.Match(
        value =>
        {
            if (value.ImgBannerList.Length != 0)
            {
                for (int i = 0; i < value.ImgBannerList.Length; i++)
                {
                    UpdateRawSection(value.ImgBannerList[i]);
                    img_banner_panel.imgSlider.Banners.Add(new Banner(value.ImgBannerList[i].Images));
                }                        
            }
        },
        error =>
        {
            UpdateRawSection(error);
        });
});
```

### Ping 설정하기

주기적으로 SDK 서버와 통신하여 메시지를 응답받습니다. 게임이 백그라운드 상태이거나 로그아웃상태일때는 Ping 이 멈추고 게임이 실행되고 로그인되있다면 다시 Ping 이 시작됩니다.

```c#
void Awake()
{
    //Ping 설정
    GamePubSDK.Ins.Ping(PingListener);
}
private void PingListener(Result<PubUnit> result)
{        
    result.Match(
        value =>
        {
            UpdateRawSection(value);
            switch(value.Code)
            {
                case (int)PubMessageCode.MultiStatus:
                    {
                        break;
                    }
                case (int)PubMessageCode.PRECONDITION_FAILED:
                    {
                        break;
                    }
                case (int)PubMessageCode.Locked:
                    {
                        break;
                    }
                case (int)PubMessageCode.SERVICE_UNAVAILABLE:
                    {
                        break;
                    }
            }
        }, error =>
        {
            UpdateRawSection(error);
        });
}
```