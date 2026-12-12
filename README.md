# Astral Harmony — 갤럭시 탭 + MIDI 건반 설정

## 구성

```
index.html             앱 본체
manifest.webmanifest   홈 화면 설치 정보
sw.js                  오프라인 캐시
icons/                 앱 아이콘
songs.js               (선택) start.py로 만든 기본 곡 목록 — 있으면 같은 폴더에 두기
serve.js               노트북 테스트용 서버 (태블릿에는 필요 없음)
```

## 왜 "인터넷 주소(HTTPS)"에 올려야 하나

- 안드로이드 Chrome에서 MIDI 건반을 받으려면(Web MIDI) 페이지가 **https://** 로 열려야 합니다.
  태블릿에서 html 파일을 직접 여는 방식으로는 MIDI가 동작하지 않습니다.
- 앱 안의 웹뷰(카톡 등에서 링크를 열 때)도 MIDI를 지원하지 않습니다. **반드시 Chrome**으로 여세요.

## 1. 무료로 올리기 (GitHub Pages)

1. github.com 가입 → New repository (예: `astral-harmony`, Public)
2. "uploading an existing file" → 이 폴더의 파일을 모두 끌어다 놓고 Commit
3. 저장소 Settings → Pages → Branch: `main` / `(root)` → Save
4. 1~2분 뒤 `https://<아이디>.github.io/astral-harmony/` 주소가 생깁니다

곡이나 코드를 고친 뒤 다시 올리면 태블릿은 다음 실행 때 새 버전을 받습니다.
확실히 반영하려면 `sw.js`의 `VERSION` 값을 바꿔서 같이 올리세요.

## 2. 태블릿 준비

1. 건반을 **USB OTG 젠더(USB-C)** 로 탭에 연결 (건반이 USB-B 포트면 USB-B ↔ USB-C 케이블)
2. Chrome으로 위 주소 열기 → 화면을 한 번 터치 → **"MIDI 기기 사용" 허용**
3. 건반을 눌러 하단 건반에 불빛이 들어오는지 확인
4. 왼쪽 ☰ → 「홈 화면에 앱 설치」 (또는 Chrome 메뉴 ⋮ → 홈 화면에 추가)
   → 이후로는 아이콘으로 바로 전체화면 실행, 인터넷 없이도 동작

## 3. 곡 넣기

- **기본 곡**: 노트북에서 start.py로 만든 `songs.js`를 함께 올리기
- **태블릿에서 직접**: ☰ → 「곡 추가 (.mid)」 → 파일 선택. 태블릿 안에 저장되어 계속 남습니다 (MY 표시, × 로 삭제)

## 참고

- 소리: 건반 자체 스피커로 들립니다. 건반 없이 화면 건반을 누르면 태블릿에서 소리가 납니다.
- 다른 앱으로 넘어가면 자동 일시정지, 연습 중에는 화면이 꺼지지 않습니다.
- 노트북 테스트: `node serve.js` 실행 후 http://localhost:8080
