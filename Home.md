1.위치 관리자 객체 참조하기 (LocationManager)
2.위치 리스너 구현하기 (GPSListener implements LocationListener)
3.위치정보 업데이트 요청 ( requestLocationUpdates() )
4.매니페스트 권한 추가 (ACCESS_FINE_LOCATION)
5.Google Play Service 라이브러리 추가 (MapView 에서 MapFragment로 서비스 변경)


•SDK Manager->Extras->Google Play Service 모듈설치

•File -> Project Structure -> app -> Dependencies + -> Library dependency
-> play services선택 후 ok


6.레이아웃에 프래그먼트 정의
<fragment

android:id="@+id/map" android:layout_width="match_parent" android:layout_height="match_parent" class="com.google.android.gms.maps.SupportMapFragment"

// 이 객체는 자바 소스에서 참조하여 구글맵 객체 위에 지도가 표시. // MapFragment 객체를 자바 소스에서 참조한 후 getMap 메소드 호출하면 구글맵 객체를 참조

/>


7.매니페스트 등록


•<permission android:name="org.androidtown.lbs.map.permission.MAPS_RECEIVE"
android:protectionLevel="signature" /> * 프로젝트 보안 수준 설정


•<uses-permission android:name="org.androidtown.lbs.map.permission.MAPS_RECEIVE"/> <uses-permission android:name="android.permission.INTERNET"/> <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/> <uses-permission android:name="com.google.android.providers.gsf.permission.READ_GSERVICES"/>

◦구글맵 권한 설정


•<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/> <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"/> <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />

◦일반 권한 설정이동

•<uses-feature
android:glEsVersion="0x00020000" android:required="true" /> * OpenGL 사용 설정

•<uses-library android:name="com.google.android.maps"/>•라이브러리 사용

•<meta-data android:name="com.google.android.maps.v2.API_KEY"

android:value="얻어온 api키 값 입력"/>
•API키가 설정 되어야 하는데 먼저a.커맨드창에서 cd C:Documents and Settings사용자이름.android로 이동
b.keytool -list -v -keystore debug.keystore -storepass android -keypass android
c.SHA1 뒤에 값을 복사하여 https://console.developers.google.com 이동 후 프로젝트 만들기
d.API메뉴에서 구글맵 API사용 설정
e.사용자 인증정보에서 키 SHA1키 입력 후 뒤에 ;패키지 이름 입력.(하나의 키는 하나의 앱만 허용)
f.만들어진 API 키값을 meta-data value에 넣어준다.


•<meta-data android:name="com.google.android.gms.version"

android:value="@integer/google_play_services_version"/>
•구글맵 서비스 v2 키, 버젼 설정

8.그래들 파일 설정

build.gradle(Module:app) 에서 minSdkVersion 의 값을 11로 수정.새로운 구글맵 서비스가 일정 버전 이상에서 동작하므로, 이 속성값을 변경해야 오류가 나지 않음.

- 마커기능 사용하기 위해 compile 'com.android.support:multidex:1.0.1'
- 매니페스트 application android:name="android.support.multidex.MultiDexApplication" 추가할 것