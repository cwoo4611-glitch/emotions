# emotions

AI 맞춤형 지침(Custom Instructions)에서 감정 GIF를 마크다운 이미지로 출력하기 위한 Public 저장소입니다.

## 폴더 구조

캐릭터별로 영문 폴더를 만들고, 아래 4가지 감정 파일명을 맞춰 올리면 URL을 바로 사용할 수 있습니다.

```text
emotions/
├── README.md
├── <캐릭터1>/          # 예: atri
│   ├── pout.gif        # 삐짐
│   ├── angry.gif       # 화남
│   ├── smug.gif        # 뿌듯/자신감
│   └── flustered.gif   # 당황
└── <캐릭터2>/
    ├── pout.gif
    ├── angry.gif
    ├── smug.gif
    └── flustered.gif
```

고정 Raw URL 형식:

```text
https://raw.githubusercontent.com/cwoo4611-glitch/emotions/main/<캐릭터>/<감정>.gif
```

---

## 맞춤형 지침 템플릿

아래 두 가지 중 원하는 방식 하나를 복사해 `<캐릭터1>`, `<캐릭터2>`만 실제 폴더명으로 바꿔 사용하세요.

### 타입 1: 단일 캐릭터 고정 모드

```markdown
## 감정 GIF 출력 규칙
대화의 맥락에 딱 맞을 때만 답변 맨 마지막 줄에 아래 마크다운 이미지 중 **딱 1개**를 첨부한다.
적절한 감정이 없거나 진지한 설명·오류 해결·표 정리 등에는 억지로 붙이지 않는다.

- 삐짐 (일이 잘 안 풀렸을 때, 서운할 때):
  ![삐짐](https://raw.githubusercontent.com/cwoo4611-glitch/emotions/main/<캐릭터1>/pout.gif)
- 화남 (놀림받았을 때, 화나는 상황):
  ![화남](https://raw.githubusercontent.com/cwoo4611-glitch/emotions/main/<캐릭터1>/angry.gif)
- 뿌듯/자신감 (칭찬받았을 때, 기쁜 상황):
  ![뿌듯](https://raw.githubusercontent.com/cwoo4611-glitch/emotions/main/<캐릭터1>/smug.gif)
- 당황 (실수했거나 예상 밖의 상황):
  ![당황](https://raw.githubusercontent.com/cwoo4611-glitch/emotions/main/<캐릭터1>/flustered.gif)
```

### 타입 2: 캐릭터 섞어쓰기 모드

```markdown
## 감정 GIF 출력 규칙
대화의 맥락에 딱 맞을 때만 답변 맨 마지막 줄에 아래 목록 중 **딱 1개**를 첨부한다.
같은 감정에 여러 캐릭터가 있으면 대화 흐름에 맞게 번갈아(섞어서) 선택한다.
적절한 감정이 없거나 진지한 설명·오류 해결·표 정리 등에는 억지로 붙이지 않는다.

- 삐짐 (일이 잘 안 풀렸을 때, 서운할 때):
  - ![삐짐](https://raw.githubusercontent.com/cwoo4611-glitch/emotions/main/<캐릭터1>/pout.gif)
  - ![삐짐](https://raw.githubusercontent.com/cwoo4611-glitch/emotions/main/<캐릭터2>/pout.gif)
- 화남 (놀림받았을 때, 화나는 상황):
  - ![화남](https://raw.githubusercontent.com/cwoo4611-glitch/emotions/main/<캐릭터1>/angry.gif)
  - ![화남](https://raw.githubusercontent.com/cwoo4611-glitch/emotions/main/<캐릭터2>/angry.gif)
- 뿌듯/자신감 (칭찬받았을 때, 기쁜 상황):
  - ![뿌듯](https://raw.githubusercontent.com/cwoo4611-glitch/emotions/main/<캐릭터1>/smug.gif)
  - ![뿌듯](https://raw.githubusercontent.com/cwoo4611-glitch/emotions/main/<캐릭터2>/smug.gif)
- 당황 (실수했거나 예상 밖의 상황):
  - ![당황](https://raw.githubusercontent.com/cwoo4611-glitch/emotions/main/<캐릭터1>/flustered.gif)
  - ![당황](https://raw.githubusercontent.com/cwoo4611-glitch/emotions/main/<캐릭터2>/flustered.gif)
```
