# 📬 Step 완료 메일 생성 Tool

**REV · OPC · MTO** 3가지 공식 메일 양식을 엑셀 1개 파일로 통합 관리하고 자동 생성하는 도구입니다.

## 🚀 GitHub Pages 배포 방법

### 1단계 — 레포지토리 생성
```
GitHub에서 새 레포지토리 생성 (예: step-mail-tool)
Public으로 설정
```

### 2단계 — 파일 업로드
```
index.html          ← 메인 Tool 페이지
공통입력양식.xlsx   ← 입력 템플릿 (사용자가 다운로드)
README.md           ← 이 파일
```

### 3단계 — GitHub Pages 활성화
```
레포지토리 Settings → Pages
Source: Deploy from a branch
Branch: main / (root)
Save 클릭
```

### 4단계 — 접속 URL
```
https://{username}.github.io/{repository-name}/
```

---

## 📋 사용 방법

1. **템플릿 다운로드** — Tool 하단의 [템플릿 다운로드] 버튼으로 `공통입력양식.xlsx` 저장
2. **엑셀 작성** — 노란색 셀에 정보 입력 (1회 작성으로 3가지 양식에 공통 적용)
3. **파일 업로드** — Tool에 엑셀 파일 업로드 → 자동 파싱
4. **탭 선택** — REV / OPC / MTO 탭 선택
5. **메일 생성** — [메일 생성] 버튼 클릭 → 미리보기 확인
6. **복사** — [복사] 버튼으로 클립보드에 복사 후 메일에 붙여넣기

---

## 📊 엑셀 양식 구성 (공통입력양식.xlsx)

| 섹션 | 내용 | 적용 양식 |
|------|------|-----------|
| 공통 기본정보 | Device, Process, REV, 날짜 등 | REV · OPC · MTO |
| REV 전용 | Base/New lib, Stream 경로, VERIFY 경로, TEMP RUN | REV |
| OPC 전용 | Upload 사유, Step 정보, PSM, 설계, TEG | OPC |
| MTO Layer | Mask ID, Layer, Tooling 경로, SEEDS | REV · MTO |
| 공통 표준문구 | 인사말, 완료문구, 서명 등 | 전체 |

---

## ⚙ 기술 스택

- **순수 HTML/CSS/JS** — 별도 서버/빌드 불필요
- **SheetJS (xlsx.js)** — 엑셀 파일 파싱
- **GitHub Pages** — 무료 정적 호스팅
- 모든 데이터는 브라우저 내에서만 처리 (서버 전송 없음)
