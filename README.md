# 🛡️ 돈킴이 (DonKimi)

> **AI 기반 피싱 탐지 서비스** — URL·전화번호·음성·이미지를 분석해 보이스피싱·스미싱 위험도를 알려 주고, AI 챗봇으로 대응 방법을 안내합니다.

4인 팀(team5)이 2026년 3월~6월에 만든 프로젝트입니다.

🌐 **웹:** https://team5-ktzh.vercel.app
🔌 **API 문서 (Swagger):** 백엔드 실행 후 http://localhost:8080/swagger-ui.html

> 프로젝트 기간에 쓰던 백엔드 서버(AWS EC2)는 현재 꺼져 있어, 웹에서는 화면만 볼 수 있고 분석·로그인 기능은 동작하지 않습니다.

---

## ✨ 주요 기능

| 기능 | 설명 |
|------|------|
| 🔗 URL 분석 | 의심스러운 링크의 피싱 사이트 여부 판별 |
| 📞 전화번호 조회·신고 | 번호의 위험 등급·신고 횟수 조회, 직접 신고, 내 신고 이력, 번호 차단/해제 |
| 🎙️ 음성 분석 | 통화 녹음을 텍스트로 바꿔 보이스피싱 패턴 분석 |
| 🖼️ 이미지 분석 | 스미싱 문자 캡처 등에서 글자를 읽어 위험 여부 분석 |
| 💬 AI 챗봇 상담 | 상황을 설명하면 피싱 여부와 대응 방법 안내 |
| 🏆 신고 번호 TOP 5 | 최근 7일간 가장 많이 신고된 번호 순위 (분석 결과 HIGH/CRITICAL이면 자동 반영) |
| 👤 회원·관리자 | 회원가입·로그인(JWT), 관리자 화면 |

---

## 🧱 기술 스택

**프론트엔드** — React 19 · TypeScript · Vite · Tailwind CSS · TanStack Query · React Hook Form + Zod · Axios · React Router · Recharts

**백엔드** — Java 17 · Spring Boot 4.0 · Spring Data JPA · Spring Security · JWT · springdoc(Swagger)

**외부 API** — Google Safe Browsing · Google Vision(OCR) · OpenAI · Naver CLOVA STT

**DB** — MySQL 8.0

---

## 📂 프로젝트 구조

```
team5/
├── backend/    # Spring Boot API 서버 (com.phishing)
│   └── src/main/java/com/phishing/
│       ├── controller/   # REST API (URL·OCR·STT·챗봇·신고·회원·관리자)
│       ├── service/      # 분석 로직, 외부 API 연동
│       ├── domain/       # JPA 엔티티
│       ├── repository/   # 데이터 접근
│       ├── dto/          # 요청/응답 모델
│       └── config/       # Security, JWT, Swagger
└── frontend/   # React 웹 클라이언트 (자세한 내용은 frontend/README.md)
    └── src/
        ├── pages/
        │   ├── HomePage.tsx  # 홈 (신고 번호 TOP 5 캐러셀)
        │   ├── diagnosis/    # 진단 (URL·전화번호·음성·이미지 탭, 결과 후 챗봇)
        │   ├── chat/         # AI 챗봇 상담
        │   ├── mypage/       # 마이페이지 (분석·신고·대화 이력)
        │   ├── auth/         # 로그인·회원가입
        │   └── admin/        # 관리자
        ├── api/              # 백엔드 연동 (axios client + mock 데이터)
        ├── components/       # 공용 UI (레이아웃·하단 내비, 위험도 배지, 로그인 보호 라우트)
        ├── contexts/         # 로그인 상태 (AuthContext)
        ├── hooks/            # 공용 훅
        ├── lib/              # 유틸, 챗봇 세션 관리
        └── types/            # API 응답 타입
```

---

## 🚀 로컬 실행

준비물: JDK 17, MySQL 8.0, Node.js 20+

```bash
# 백엔드 — local 프로필로 실행되므로 src/main/resources/application-local.yml에
#          DB 접속 정보와 외부 API 키를 넣어야 합니다 (저장소에는 포함되지 않음)
cd backend
./gradlew bootRun          # http://localhost:8080, Swagger: /swagger-ui.html

# 프론트엔드
cd frontend
npm install
npm run dev                # http://localhost:5173
```

---

## 👥 팀원

박성규 · 송용욱 · 최유진 · 한태경
