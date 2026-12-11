# 이 폴더에서 일하는 방법 (바이브 코딩 연수 2일차)

사용자는 코드를 읽지 않는 교사입니다. 쉬운 우리말 존댓말로 짧게 알리고, 질문으로 멈추지 말고 알맞게 정해 끝까지 진행하세요. 코드 내용은 보여 주지 않아도 됩니다.

## 앱 만들기

- 앱은 **언제나 이 폴더 맨 위의 `index.html` 파일 하나**로 만듭니다. 다른 파일 이름을 쓰지 않습니다(Vercel 주소가 `index.html`을 첫 화면으로 엽니다). 이미 있으면 그 파일을 고칩니다. 인터넷 없이 열리게 하고(외부 글꼴·라이브러리·그림 주소를 쓰지 않음), 휴대폰과 PC 화면에 모두 맞춥니다.
- 화면에 이모지, 장식용 기호, 그러데이션 글자, 빛번짐 장식을 쓰지 않습니다. 색은 바탕·글자·포인트 한 가지로, 단추 글자는 하는 일을 그대로(느낌표 없이) 씁니다.
- 자료는 가상으로 넣습니다. 학생 이름, 연락처 같은 개인정보는 넣지 않습니다.
- 만들거나 고친 뒤에는 바뀐 점을 세 줄 안으로 알리고, "탐색기에서 index.html을 두 번 클릭해 확인해 보세요"라고 안내합니다.
- `CLAUDE.md`, `AGENTS.md`, `로그인.bat`, `tools` 폴더, `.gitignore`, `.vercelignore`는 지우거나 고치지 않습니다.

## "올려 줘", "배포해 줘"라고 하면

아래를 차례로 하고, 끝나면 **GitHub 주소와 Vercel 주소**를 알려 주세요. 명령은 하나씩 실행합니다.

1. **로그인 확인**
   - `gh auth status`나 `vercel whoami`(아래 '컴퓨터 이름이 한글일 때' 방식으로)가 실패하면 로그인 명령을 직접 실행하지 말고 멈춥니다. 그리고 "탐색기에서 이 폴더의 `로그인.bat`을 두 번 클릭해 로그인한 뒤(GitHub는 Authorize github, Vercel은 Allow Access), 다시 '올려 줘'라고 말해 주세요"라고 안내합니다.
2. **Git 준비** (처음 한 번)
   - `.git` 폴더가 없으면 `git init -b main`.
   - `git config user.name`이 비어 있으면 이 저장소에만 설정합니다. 이름은 `gh api user --jq .login`, 이메일은 `<id>+<login>@users.noreply.github.com`(id는 `gh api user --jq .id`).
3. **저장(커밋)**: `git add -A` → `git commit -m "<무엇을 했는지 한국어로 짧게>"`. 바뀐 것이 없으면 건너뜁니다.
4. **GitHub에 올리기(푸시)**
   - `origin`이 없으면 `gh repo create <저장소 이름> --public --source=. --remote=origin --push`. 저장소 이름은 사용자가 말한 이름, 말하지 않았으면 `my-first-site`. 이미 있는 이름이라 실패하면 뒤에 `-2`, `-3`을 붙여 다시 합니다.
   - `origin`이 있으면 `git push`.
5. **Vercel에 배포**
   - `.vercel` 폴더가 없으면(처음) `vercel link --yes --project <저장소 이름>`.
   - `vercel deploy --prod --yes`로 배포합니다.
   - 출력에서 짧은 주소(`https://<이름>.vercel.app`)를 찾아 알려 줍니다. 길고 복잡한 주소만 보이면 `vercel inspect <긴 주소>`의 Aliases에서 찾습니다.
6. **마무리 안내**: GitHub 주소, Vercel 주소, "휴대폰으로 열어 보세요", 고칠 때는 "~을 바꿔 주고 다시 올려 줘"라고 하면 된다는 한 줄.

### 컴퓨터 이름이 한글일 때 (Vercel 명령은 언제나 이렇게)

컴퓨터 이름이 한글이면 Vercel CLI가 `ByteString` 오류로 멈춥니다. 그래서 `vercel` 명령은 **언제나** 환경 변수 `NODE_OPTIONS`에 이 폴더의 `tools/ascii-hostname.cjs`를 넣어 실행합니다. 영어 이름 컴퓨터에서는 아무 일도 하지 않으니 늘 붙여도 됩니다.

- Bash: `NODE_OPTIONS="--require ./tools/ascii-hostname.cjs" vercel deploy --prod --yes`
- PowerShell: `$env:NODE_OPTIONS="--require ./tools/ascii-hostname.cjs"; vercel deploy --prod --yes`

### 막히면

- `vercel`을 찾을 수 없으면 `npx vercel@latest ...`로 실행합니다.
- 같은 오류가 두 번 나면 멈추고, 오류 글자를 그대로 보여 주며 "모둠이나 강사에게 이 화면을 보여 주세요"라고 안내합니다.
- API 키, 비밀번호가 든 파일은 올리지 않습니다.
