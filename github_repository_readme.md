# FocusFlow — 대학생을 위한 스마트 학습 플래너

**Data Literacy Foundations (2026 Fall Semester) · Assignment 4**

FocusFlow는 대학생들이 여러 과목의 과제, 시험 준비, 팀 프로젝트 일정을 한곳에서 직관적으로 관리하고 실시간 학습 진행률을 확인할 수 있는 경량 웹 학습 플래너입니다.

## 주요 기능
- **학습 대시보드:** 전체 학습 과제 수, 완료한 과제 수, 달성률(%) 및 진행률 바를 실시간으로 표시합니다.
- **학습 과제 추가/관리:** 제목, 과목 카테고리(전공/교양/팀플/기타), 마감일, 우선순위를 입력해 추가하고 완료 체크 및 삭제할 수 있습니다.
- **상태 및 과목별 필터:** 전체/진행 중/완료 상태와 과목별 필터를 조합해 필요한 과제만 모아볼 수 있습니다.
- **브라우저 자동 저장:** `localStorage`를 사용하여 별도 로그인이나 백엔드 서버 없이 새로고침 후에도 데이터가 유지됩니다.
- **마감 임박 알림:** 마감일이 지난 미완료 항목을 붉은색 텍스트로 강조합니다.

## 프로젝트 구조
```text
focusflow-planner/
├── index.html          # 메인 웹 애플리케이션 (HTML, CSS, JS 포함)
└── README.md           # 프로젝트 안내 문서
```

## 로컬에서 실행하는 방법
1. 이 저장소를 클론하거나 ZIP 파일로 다운로드합니다.
   ```bash
   git clone https://github.com/[your-username]/focusflow-planner.git
   ```
2. 폴더 내의 `index.html` 파일을 Chrome, Edge, Safari 등 웹 브라우저에서 바로 열어 실행합니다. (별도 패키지 설치 불필요)

## 배포 URL
- **Vercel Deployment:** `https://[your-project-name].vercel.app` *(Vercel 배포 후 실제 URL로 업데이트하세요)*
- **GitHub Repository:** `https://github.com/[your-username]/focusflow-planner`