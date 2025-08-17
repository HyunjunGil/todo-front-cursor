# Frontend Project

이 프로젝트는 React 기반의 프론트엔드 애플리케이션입니다.

## 기술 스택

- React
- Node.js
- pnpm (패키지 매니저)

## 설치 및 실행

### 필수 요구사항
- Node.js (v16 이상)
- pnpm

### 설치
```bash
# 의존성 설치
pnpm install
```

### 개발 서버 실행
```bash
# 개발 모드로 실행
pnpm start
```

### 빌드
```bash
# 프로덕션 빌드
pnpm build
```

### 테스트
```bash
# 테스트 실행
pnpm test
```

## 프로젝트 구조

```
src/
├── components/     # 재사용 가능한 컴포넌트
├── pages/         # 페이지 컴포넌트
├── hooks/         # 커스텀 훅
├── utils/         # 유틸리티 함수
├── styles/        # 스타일 파일
└── App.js         # 메인 앱 컴포넌트
```

## 환경 변수

프로젝트 루트에 `.env` 파일을 생성하고 필요한 환경 변수를 설정하세요:

```env
REACT_APP_API_URL=http://localhost:8080
REACT_APP_ENV=development
```

## 배포

이 프로젝트는 `build` 폴더에 정적 파일을 생성합니다. 이를 웹 서버에 배포할 수 있습니다.

## 기여

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 라이선스

이 프로젝트는 MIT 라이선스 하에 배포됩니다.
