# Addict — 마약 예방·상담 웹 서비스

> 마약 중독 예방 정보와 상담 챗봇, 자가진단, 감정 일기를 제공하는 모바일 웹 애플리케이션 (Vue 3)

산학협력 팀 프로젝트로 개발된, 중독 예방·회복을 돕는 정보형 웹 서비스.

## 주요 기능
- **상담 챗봇**: 버튼 선택 기반 시나리오형 챗봇으로 법적 정보·중독 증상·신고 방법·재활/치료 기관을 안내
- **자가진단**: 8문항 설문으로 중독 위험도(낮음/중간/높음) 진단
- **하루톡(감정 일기)**: IndexedDB 기반 로컬 저장 일기 기능
- **카드뉴스 / 응원 콘텐츠**: 예방 정보 카드 및 동기부여 콘텐츠

## 기술 스택
- **Framework**: Vue 3, Vue Router 4, Pinia
- **Build**: Vite
- **Styling**: Tailwind CSS 4
- **저장소**: IndexedDB (일기 로컬 저장)
- **기타**: html2canvas / html-to-image (이미지 내보내기), swiper, canvas-confetti

## 담당 (본인)
**상담 챗봇 프론트엔드 전담 설계 및 구현**
- 시나리오(결정 트리) 기반 챗봇 구조 및 `action` 기반 상태 전이 로직
- 지역 선택 흐름(권역 → 하위 지역 → 기관 안내) 구현
- 긴 답변 접기/펼치기·소제목별 부분 펼치기(`ExpandableText`) 등 가독성 컴포넌트
- `v-html` 동적 콘텐츠의 클릭을 이벤트 위임으로 처리
- 한글 조사 자동 처리, 모바일 우선 반응형 레이아웃

> 관련 컴포넌트: `src/components/chatbot/` · `src/services/chatbotService.js` · `src/constants/`

## 실행 방법
```bash
npm install
npm run dev      # 개발 서버
npm run build    # 프로덕션 빌드
```

## 개발
- 산학협력 팀 프로젝트
