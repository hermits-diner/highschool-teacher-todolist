# 🏫 고등학교 교사용 업무 플래너 & 투두리스트 (EduTask High)

고등학교 교원의 복잡하고 특화된 교무·학급·입시·수업 업무를 한눈에 관리할 수 있는 단일 HTML 기반의 올인원 웹 애플리케이션입니다. 별도의 백엔드나 서버 설치 없이 브라우저에서 즉시 실행되며, 데이터는 로컬 스토리지(`localStorage`)에 안전하게 저장됩니다.

![EduTask High Preview](https://img.shields.io/badge/EduTask-High%20School%20Teacher%20Planner-blue?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)
![Single File](https://img.shields.io/badge/Standalone-HTML5%20Single%20File-orange?style=for-the-badge)

---

## 🌟 주요 기능 및 고등학교 교사 특화 특징

### 1. 📋 교원 업무 영역별 맞춤 카테고리
- **🏫 학급 경영 / 담임 업무**: 조·종례, 출결 확인, 1인 1역, 자리배치, 학급비 등
- **📚 교과 수업 / 진도**: 수업 지도안 작성, 교재 연구, 실험/실습 준비
- **📝 평가 / 성적 / 세특**: 지필평가(중간/기말고사) 출제 및 이원목적분류표 작성, 수행평가 채점
- **📋 생활기록부**: 창체활동(자율/동아리/진로), 행동특성 및 종합의견 기재
- **🎓 진학 / 입시 지도 (고교 특화)**: 고3 수시/정시 상담, 모의고사 성적 분석, 학생부 종합 전형 관리
- **📑 행정 / 공문**: K-에듀파인 품의 및 결재 상신, 공문 처리, 위원회 회의
- **☕ 기타 / 교직 생활**: 교원 연수, 학부모 상담 주간 등

### 2. ⏳ 학사 일정 & 나이스(NEIS) 마감 D-Day 배너
- 시험 출제 마감, 모의평가(3·6·9·11월), 수시 원서접수, 생기부 마감 카운트다운
- 마감 임박(D-3, D-Day) 시각적 하이라이트 및 사용자 정의 D-Day 추가

### 3. ✍️ 나이스(NEIS) 세특 바이트 & 글자수 계산기 위젯
- 과목별 세특(1,500 Byte / 500자), 진로활동(2,100 Byte / 700자), 행발(1,500 Byte / 500자)
- 한글 3바이트, 영문/숫자 1바이트, 줄바꿈 2바이트 처리(나이스 기준) 실시간 계산

### 4. 🕒 교무 시간표 & 일일 루틴 체크리스트
- 1~7교시 오늘 수업 과목 및 교실 실시간 확인 & 시간표 편집 모달
- 출결 체크, 급식 지도, 종례 및 청소 지도 일일 루틴 체크박스

### 5. 🎲 수업 발표자 학생 번호 랜덤 추첨기
- 수업 중 즉석으로 학생 번호(예: 1~30번)를 무작위로 추첨하는 인터랙티브 룰렛 위젯

### 6. 🖨️ A4 인쇄 / PDF 출력 최적화
- 주간 업무 보고 및 교무 수첩 바인더 출력을 위한 전용 인쇄 스타일시트 내장 (`Ctrl + P` 또는 인쇄 버튼)

### 7. 🔒 로컬 저장소 & 데이터 백업/복원
- 브라우저 로컬 저장소(`localStorage`) 자동 저장 (외부 서버 전송 없음)
- JSON 파일로 백업 내보내기 / 불러오기 지원

### 8. 🌙 다크 모드 & 키보드 단축키 지원
- `N`: 새 할 일 등록
- `/`: 업무 검색
- `D`: 다크 모드 토글
- `P`: 인쇄 모드
- `ESC`: 모달 닫기

---

## 🚀 시작하기

`todolist.html` 파일 하나만 있으면 어디서든 더블 클릭하여 바로 사용할 수 있습니다.

```bash
# 로컬에서 실행 (브라우저로 열기)
# Chrome, Edge, Safari, Firefox 등 모든 최신 웹 브라우저 완벽 지원
```

---

## 🛠️ 기술 스택

- **HTML5** (Semantic `<dialog>`, `<section>`, Accessible Forms)
- **Vanilla CSS3** (CSS Variables, Flexbox/Grid, Dark/Light Mode, Print CSS)
- **Vanilla JavaScript (ES6+)** (Zero Dependencies, Offline-First)
- **Pretendard & JetBrains Mono Fonts**

---

## 📄 라이선스

MIT License
