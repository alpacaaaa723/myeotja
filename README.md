# 몇 자예요? 공모전 글자 수 비교기

빌드할 필요가 없는 정적 사이트입니다. 이 `myeotja` 폴더를 그대로 Vercel에 올리면 됩니다.

| 파일 | 용도 |
|---|---|
| `index.html` | 서비스 페이지 전체 (HTML·CSS·JS 한 파일) |
| `vercel.json` | 깔끔한 주소, 보안 헤더, 아이콘 캐시 설정 |
| `favicon.svg`, `apple-touch-icon.png` | 브라우저 탭과 홈 화면 아이콘 |
| `og.png` | 카톡·SNS에 링크를 붙였을 때 뜨는 미리보기 이미지 (1200×630) |

## 방법 A: 터미널 (가장 빠름, 약 2분)

이 폴더에서 아래를 실행합니다.

```bash
npx vercel login      # 처음 한 번만: 브라우저에서 로그인
npx vercel --prod     # 배포
```

처음 실행하면 몇 가지를 물어봅니다.

- Set up and deploy? → **Y**
- Which scope? → 본인 계정 선택
- Link to existing project? → **N**
- Project name? → `myeotja` (Enter). 이 이름이 주소가 됩니다: `https://myeotja.vercel.app`
  (이미 쓰이는 이름이면 `myeotja-글자수`처럼 영문·숫자·하이픈으로 바꾸세요)
- In which directory is your code located? → `./` (Enter)
- 설정 변경 여부 → **N** (Framework: Other, 빌드 명령 없음)

끝나면 `Production: https://….vercel.app` 주소가 나옵니다. 이 주소를 공모전 신청서에 넣으면 됩니다.
수정한 뒤 다시 올릴 때도 `npx vercel --prod` 한 줄이면 됩니다.

## 방법 B: GitHub 연결 (수정할 때마다 자동 배포)

1. GitHub에 새 저장소를 만들고 이 폴더 안의 파일들을 올립니다.
2. https://vercel.com/new → 그 저장소 **Import**
3. Framework Preset: **Other**, Build Command·Output Directory는 비워 두고 **Deploy**

## 배포 후 확인

- 주소를 열어 후보 입력, 제한 변경, 표 행 클릭, 결과 복사가 되는지 확인
- 카카오톡 미리보기가 안 바뀌면: https://developers.kakao.com/tool/debugger/sharing 에서 주소 입력 후 캐시 초기화
