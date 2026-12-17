# 로또 그리드 분석기 — 안드로이드 앱 만들기 (v14 기반)

이 프로젝트는 웹 분석기(`www/index.html`)를 안드로이드 앱(APK)으로 포장합니다.
**회차 데이터는 앱이 인터넷에서 직접 받아오므로 `lottoData.js`는 필요 없습니다.** (넣어도 되고, 있으면 더 최신 회차를 우선 사용합니다)

## 1. GitHub에서 자동 빌드 (설치 프로그램 불필요)

1. GitHub에서 **새 저장소(New repository)** 를 만듭니다. (Private 가능)
2. 이 폴더의 **모든 파일·폴더**를 저장소에 올립니다 (Add file → Upload files).
   - 올릴 것: `www/`, `assets/`, `package.json`, `capacitor.config.json`, `.gitignore`, `.github/`
3. **`.github` 폴더가 안 올라갔다면** (Actions 탭에 "Build Android APK"가 안 보임 · 대신 "Build and Deploy to GKE" 같은 추천 목록만 보임):
   - 저장소에서 **Add file → Create new file** 클릭
   - 파일 이름 칸에 `.github/workflows/build-apk.yml` 을 그대로 입력 (`/` 입력하면 폴더가 만들어집니다)
   - 이 폴더의 **`build-apk.yml.txt`** 내용을 전부 복사해 붙여넣고 **Commit changes**
4. 저장하면 자동으로 빌드가 시작됩니다. (또는 **Actions** 탭 → **Build Android APK** → **Run workflow**)
5. 5~10분 뒤 초록색 체크가 뜨면 그 실행 화면 맨 아래 **Artifacts → `lotto-grid-debug-apk`** 를 내려받아 압축을 풀면 `app-debug.apk` 가 나옵니다.
6. APK 를 폰으로 옮겨(카카오톡 나에게 보내기, 드라이브, USB 등) 눌러 설치합니다. "출처를 알 수 없는 앱" 허용 안내가 나오면 해당 앱(파일 앱·크롬 등)에 한해 허용하세요.

## 2. 앱 사용 중 알아둘 점

- **데이터**: 처음 실행하면 자동으로 전체 회차를 받아옵니다(인터넷 필요). 이후에는 작은 확인 요청만 합니다. ⚙ 버튼에서 데이터 주소(주 주소/보조 주소)를 바꿀 수 있고, 🩺 연결 진단이 있습니다.
- **저장 위치**: 저장 세트·생성 조건·설정은 앱 안에 저장됩니다. **앱을 삭제하면 사라지니** 가끔 백업하세요.
- **백업/공유**: "파일로 저장"과 "공유"는 폰의 **공유 창**을 엽니다(드라이브·카카오톡·파일 저장 등). 📋 복사도 됩니다.
- **QR**: 앱에서 만든 QR 은 기본이 **주소 없는 텍스트 QR** 입니다. 다른 폰에서 카메라로 스캔해 나온 글을 복사해 받는 쪽의 "붙여넣은 내용으로 가져오기"에 넣으세요.
- **debug APK** 는 개발용 서명으로 만든 설치 파일입니다. 개인 폰 설치용이며 플레이스토어 배포용은 아닙니다. 새 APK 를 설치할 때 같은 저장소에서 빌드한 것은 기존 앱 위에 덮어써지며 데이터가 유지되지만, 다른 저장소에서 새로 빌드한 APK 는 서명이 달라 덮어쓰기가 안 될 수 있으니 먼저 백업을 만들어 두세요.

## 3. PC에서 직접 빌드 (Android Studio)
Node.js 20 이상, JDK 17, Android Studio 가 필요합니다.
```
npm install
npx cap add android
npx @capacitor/assets generate --android --iconBackgroundColor "#0f172a" --iconBackgroundColorDark "#0f172a"
npx cap sync android
npx cap open android
```
Android Studio 에서 **Build → Build APK(s)**.

## 4. 선택: 공식 사이트 주소를 직접 쓰고 싶을 때
`capacitor.config.json` 에 아래를 추가하면 앱의 인터넷 요청이 브라우저 방식이 아닌 **네이티브 방식**으로 나가서 CORS 제한을 받지 않습니다. (공식 사이트가 앱의 요청을 받아 주는지는 별도 문제이며, 확인되지 않았습니다.)
```
"plugins": { "CapacitorHttp": { "enabled": true } }
```
그 뒤 앱의 ⚙ 에서 주소를 `https://www.dhlottery.co.kr/common.do?method=getLottoNumber&drwNo={n}` 로 바꿉니다.

## 5. 문제가 생기면
- Actions 실행이 빨간색(실패)이면 **실패한 단계의 로그 마지막 20줄**을 복사해서 알려 주세요.
- 앱 이름·아이콘·패키지 이름(`com.lottogrid.analyzer`)은 `capacitor.config.json` 과 `assets/` 에서 바꿀 수 있습니다.
