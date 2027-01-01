# 탑히어로즈 웹쿠폰 보드 (GitHub Pages)

모바일에서 **코드 박스 한 번 탭 → 자동 복사 + 공식 스토어 열기**가 되도록 만든 정적 웹페이지입니다.
**웹쿠폰 전용** 페이지로, 인게임 쿠폰은 목록에서 제외했습니다.
GitHub Actions가 매일 **13:00 / 21:00 KST**에 `kupon.kr`의 **"사용 가능한 쿠폰" 섹션에서 오늘(KST) 이상 만료일이 있는 활성 웹쿠폰만** 확인해 `coupons.json`을 자동으로 갱신하고, `main`과 `gh-pages` 브랜치에 함께 푸시합니다. (만료·과거 코드는 수집하지 않습니다.)

## 파일 구성
- `index.html`: 고정 주소 메인 페이지 (모바일 최적화, KR/EN 전환)
- `coupons.json`: 쿠폰 목록 데이터 (웹쿠폰 30개, 인게임 쿠폰 제외)
- `scripts/update_coupons.py`: 자동 수집 스크립트 (추가 패키지 설치 불필요, 활성 웹쿠폰만 수집)
- `.github/workflows/update.yml`: 매일 2회 자동 실행 스케줄

## 올리는 방법 (무료 계정만 필요)
1. [GitHub](https://github.com/signup) 무료 계정 가입 (카드 등록 불필요)
2. 오른쪽 위 `+` → **New repository**
   - 이름 예: `topheroes-coupons`
   - **Public** 선택 (무료 계정 GitHub Pages용)
   - **Create repository**
3. 저장소에서 **uploading an existing file** 눌러 압축 푼 파일 전체 업로드 후 **Commit changes**
   - 숨김 폴더 `.github/workflows/update.yml`이 빠지지 않도록 확인하세요. (모바일 웹 업로드는 숨김 폴더가 안 올라갈 수 있어, `.github` 폴더는 PC에서 올리거나 GitHub **Add file → Create new file**로 경로에 `.github/workflows/update.yml` 입력 후 붙여넣기하면 됩니다.)
4. 저장소 상단 **Settings** → 왼쪽 **Pages**
   - Source: **Deploy from a branch**
   - Branch: `main` / `/ (root)` → **Save**
5. 1~2분 뒤 `https://<내아이디>.github.io/topheroes-coupons/` 접속!
6. **Actions** 탭 → **Update Top Heroes Coupons** → **Run workflow**로 첫 테스트 실행

## 참고
- 공식 사이트(`https://store.topheroes.com/`) 보안 정책(`x-frame-options: DENY`, `frame-ancestors 'none'`) 때문에 페이지 안에 로그인 창을 직접 끼워 넣는 것은 불가합니다.
- 대신 웹쿠폰 박스를 탭하면 **복사 + 새 탭으로 공식 스토어 열기**가 한 번에 동작합니다.
- 웹에서 입력이 안 될 경우를 대비해 화면 맨 아래에 인게임 입력 경로(`[프로필 → 설정 → 선물 코드]`) 안내 한 줄과 접이식 `💡 USE TIP` 메뉴(인게임 입력·개인별 사용/삭제 저장·아이폰 Safari/홈 화면 저장 분리)를 표시합니다.
