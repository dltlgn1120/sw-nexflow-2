# 🚀 Nexflow - 실시간 프로젝트 협업 플랫폼 데모

Nexflow는 모바일 앱(Android/iOS)과 Web 관리자 대시보드가 실시간으로 유기적 동기화되는 프리미엄 프로젝트 협업 플랫폼 프로토타입입니다.

## 🔗 Live Demo (GitHub Pages)
*(GitHub Pages 설정 후 아래에 생성된 배포 주소를 입력하여 사용하실 수 있습니다)*
> **Live Demo Link:** `https://<YOUR_GITHUB_USERNAME>.github.io/<YOUR_REPO_NAME>/`

---

## 📱 주요 제공 기능 (PRD 반영)

1. **실시간 듀얼 연동 시뮬레이션**:
   - 좌측 **모바일 앱**에서 업무를 편집/추가하거나, 우측 **웹 칸반 보드**에서 카드를 드래그앤드롭하여 상태를 변경하면 실시간으로 두 플랫폼의 상태 데이터가 즉각 공유 및 렌더링됩니다.
2. **반응형 대시보드 통계**:
   - 업무 진행 및 완료율을 연동하는 **SVG 원형 차트**와 담당자별 업무 할당량을 표기하는 **CSS Flex 바 차트**가 역동적인 애니메이션 효과와 함께 자동 업데이트됩니다.
3. **가상 실시간 알림 & 푸시 토스트**:
   - 칸반 카드 이동 또는 신규 업무 생성 시, 모바일 기기 화면 상단에 3초간 부드럽게 내려오는 가상 푸시 알림 배너가 트리거됩니다.
4. **인터랙티브 모의 봇 채팅**:
   - 채팅 탭에서 "디자인", "QA", "마감일" 등 협업 키워드가 들어간 질문을 던지면, 1.2초 후 가상의 팀원이 컨텍스트를 인지하여 자연스러운 대답을 보냅니다.
5. **마감일 긴급 리마인더**:
   - 설정 탭의 리마인더 버튼을 누르면 마감일이 지연되거나 임박한 업무를 시스템이 찾아내 즉석에서 긴급 경보 알림을 전송합니다.

---

## 🛠️ 기술 스택 및 구조

- **Core**: HTML5, Vanilla JavaScript (ES6+ State Engine)
- **Styling**: Vanilla CSS (Cyber Dark Neon Glassmorphism Theme)
- **Persistence**: HTML5 LocalStorage (새로고침 시 데이터 유지)
- **Icons & Fonts**: FontAwesome v6, Google Fonts (Outfit, Inter)

---

## 📂 파일 구조

```bash
├── index.html     # 마크업 레이아웃 및 뷰 컨테이너
├── style.css      # 디자인 시스템, 글래스모피즘 테마 및 키프레임 애니메이션
├── app.js         # 가상 DB 상태 관리, 드래그앤드롭 및 봇 채팅 비즈니스 로직
├── deploy.bat     # 윈도우 환경용 깃허브 자동 배포 가이드 스크립트
└── README.md      # 프로젝트 리드미 (본 파일)
```
