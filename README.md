# crm-platform

### 프로젝트 개요


### 커밋 메시지 규칙 (Commit Message)
- `feat`: 새로운 기능 추가
- `fix`: 버그 수정
- `refactor`: 기능 변화 없이 코드 구조 개선
- `style`: 코드 포맷팅 및 스타일 변경 (로직 변경 없음)
- `design`: UI / CSS 변경
- `docs`: 문서 수정 (README, 주석 등)
- `chore`: 기타 작업 (설정, 초기 세팅, 패키지 관리 등)
- `test`: 테스트 코드 추가 및 수정
- `build`: 빌드 시스템 또는 의존성 관련 변경
- `ci`: CI/CD 설정 및 관련 변경
- `perf`: 성능 개선

---

### 로컬 실행 방법 (How to Run)

이 프로젝트는 백엔드(`api`), 프론트엔드 웹(`front`), 관리자 웹(`admin`) 3개의 독립적인 애플리케이션으로 구성되어 있습니다. 각각의 디렉토리에서 개별적으로 의존성을 설치하고 서버를 실행해야 합니다. 패키지 매니저는 **yarn** 사용을 권장합니다.

#### 1. 백엔드 API 서버 (`/api`)

가장 먼저 데이터베이스를 세팅하고 서버를 실행해야 전체 기능이 정상적으로 연동됩니다.

```bash
cd api
yarn install
```

**✅ 옵션: 데이터베이스 셋업 (최초 1회)**
DB 접속 정보(`dbconfig.js` 또는 `.env`)가 설정되어 있다면, 아래 명령어로 빈 DB와 기초 테이블을 뼈대부터 생성할 수 있습니다.
```bash
npm run create-db    # 빈 데이터베이스 생성
npm run mig-all      # 작성된 스키마에 따라 테이블 마이그레이션 진행
```

**🚀 서버 구동**
```bash
yarn dev
```
> - `nodemon`을 통해 실행되며 소스 코드가 변경되면 자동으로 재시작됩니다.
> - **API 서버 주소**: `http://localhost:4100`
> - 📄 **API 문서(Swagger) 확인**: `http://localhost:4100/api-docs` (기본 주소 대신 `/api-docs`를 붙여 접속하셔야 명세서를 열람할 수 있습니다.)

#### 2. 프론트엔드 서비스 웹 (`/front`)
```bash
cd front
yarn install
yarn dev
```
> - Vite 개발 서버 기반입니다.
> - 🌐 **웹 접속 주소**: `http://localhost:4131`

#### 3. 관리자 백오피스 웹 (`/admin`)
```bash
cd admin
yarn install
yarn dev
```
> - Vite 개발 서버 기반입니다.
> - 🎛️ **관리자 접속 주소**: `http://localhost:4930`