제품 인증 관리 – Android APK 만들기
===================================

이 폴더는 Android 앱 프로젝트입니다. 아래 방법 중 하나로 APK를 만드세요.
만들어진 APK는 바로 휴대폰에 설치할 수 있습니다. (서명 포함)


[방법 1] GitHub에서 자동으로 만들기 – 프로그램 설치 필요 없음 (추천)
-------------------------------------------------------------------
1) github.com 가입/로그인 → 오른쪽 위 + → New repository
   → 이름 입력(예: cert-app) → Private 선택 → Create repository
2) "uploading an existing file" 링크 클릭
   → 압축을 푼 CertManager 폴더 "안의" 파일/폴더를 모두 끌어다 놓기
   ※ .github 폴더는 숨김 폴더라 안 보일 수 있습니다.
     Windows 탐색기 [보기] → [숨긴 항목] 체크 후 함께 올리세요.
     (빠뜨렸다면: Add file → Create new file → 파일 이름에
      .github/workflows/build-apk.yml 입력 후 같은 내용을 붙여넣기)
3) Commit changes 클릭 → 상단 [Actions] 탭 → "Build APK"가 실행됨 (약 3~5분)
4) 완료(초록 체크)된 항목 클릭 → 아래 Artifacts의 "CertManager-apk" 다운로드
   → 압축을 풀면 app-release.apk


[방법 2] Android Studio로 만들기
--------------------------------
1) Android Studio 설치 (developer.android.com/studio, 무료)
2) File → Open → CertManager 폴더 선택 → 동기화(Sync)가 끝날 때까지 대기
3) Build → Build App Bundle(s) / APK(s) → Build APK(s)
4) 완료 알림의 "locate" 클릭 → app-debug.apk


휴대폰에 설치하기
-----------------
1) APK 파일을 휴대폰으로 전송 (카카오톡 나와의 채팅, 메일, USB 등)
2) 휴대폰에서 APK 파일을 눌러 설치
   → "출처를 알 수 없는 앱" 경고가 나오면 [설정] → [이 출처 허용] 후 설치
3) 홈 화면의 "인증관리" 아이콘 실행
   로그인: camera / qwe123  (잊었으면 로그인 화면 "비밀번호 초기화")


앱 기능 메모
------------
- 인터넷 없이 동작합니다. 데이터는 휴대폰 안에 저장됩니다.
- 엑셀·백업 파일 출력: [다운로드] 폴더에 저장되고 공유 창(카톡/메일)이 열립니다.
- 백업 복원: [더보기 → 엑셀 출력·백업 → 백업 파일 복원]에서 .json 파일 선택
- 메일 알림: 휴대폰 메일 앱이 열립니다.
- 뒤로가기 버튼: 창 닫기 → 진행 현황 → 앱 종료 순으로 동작합니다.
- 앱 내용을 수정하려면 app/src/main/assets/www/index.html 을 바꾸고 다시 빌드하세요.
