# 개발 계획서 (Development Plan)

> 기준 문서: PRD.md  
> 작성일: 2026-04-08

---

## 1. 프로젝트 개요

인스타그램을 클론한 개인 SNS 채널 웹서비스.  
조용한 럭셔리 미학과 WebGL 인터랙션을 결합한 고품질 UX를 목표로 한다.

---

## 2. 기술 스택 및 아키텍처

### 레포지토리 구조
```
Project01/
├── frontend/   # React + Vite (Vercel Project A)
├── backend/    # Python + FastAPI (Vercel Project B)
└── docs/       # 설계 문서
```

### Frontend
| 항목 | 선택 |
|------|------|
| 프레임워크 | React 18 + Vite |
| 라우팅 | React Router v6 |
| 상태 관리 | Zustand (전역) + React Query (서버 상태) |
| 스타일링 | Tailwind CSS + CSS Variables (디자인 토큰) |
| WebGL | Three.js / React Three Fiber |
| 폰트 | Variable Font (키네틱 타이포그래피 지원) |
| 배포 | Vercel |

### Backend
| 항목 | 선택 |
|------|------|
| 언어 / 프레임워크 | Python 3.11 + FastAPI |
| API 문서 | Swagger UI (자동 생성) |
| 인증 검증 | Supabase JWT 검증 |
| 파일 업로드 | Supabase Storage |
| 배포 | Vercel (Serverless Functions) |

### 데이터베이스 / 인프라
| 항목 | 선택 |
|------|------|
| DB | Supabase (PostgreSQL) |
| 인증 | Supabase Authentication (Email) |
| 파일 스토리지 | Supabase Storage |
| 코드 관리 | GitHub |

---

## 3. 데이터베이스 스키마 설계

### `profiles` (사용자 프로필)
```sql
id          uuid PRIMARY KEY  -- Supabase auth.users 참조
username    text UNIQUE NOT NULL
bio         text
avatar_url  text
created_at  timestamptz DEFAULT now()
```

### `posts` (피드 게시물)
```sql
id          uuid PRIMARY KEY DEFAULT gen_random_uuid()
user_id     uuid REFERENCES profiles(id) ON DELETE CASCADE
caption     text
image_urls  text[]          -- Supabase Storage URL 배열
created_at  timestamptz DEFAULT now()
```

### `comments` (댓글)
```sql
id          uuid PRIMARY KEY DEFAULT gen_random_uuid()
post_id     uuid REFERENCES posts(id) ON DELETE CASCADE
user_id     uuid REFERENCES profiles(id) ON DELETE CASCADE
content     text NOT NULL
created_at  timestamptz DEFAULT now()
```

### `likes` (좋아요)
```sql
post_id     uuid REFERENCES posts(id) ON DELETE CASCADE
user_id     uuid REFERENCES profiles(id) ON DELETE CASCADE
PRIMARY KEY (post_id, user_id)
```

### `follows` (팔로우)
```sql
follower_id  uuid REFERENCES profiles(id) ON DELETE CASCADE
followee_id  uuid REFERENCES profiles(id) ON DELETE CASCADE
PRIMARY KEY (follower_id, followee_id)
```

---

## 4. API 설계 (FastAPI)

### 인증
| Method | Endpoint | 설명 |
|--------|----------|------|
| POST | `/auth/signup` | 회원가입 (Supabase 위임) |
| POST | `/auth/login` | 로그인 (Supabase 위임) |
| POST | `/auth/logout` | 로그아웃 |

### 피드
| Method | Endpoint | 설명 |
|--------|----------|------|
| GET | `/feed/me` | 내 피드 목록 |
| GET | `/feed/explore` | 전체 탐색 피드 |
| GET | `/feed/{post_id}` | 단일 게시물 조회 |
| POST | `/feed` | 새 게시물 작성 (이미지 포함) |
| DELETE | `/feed/{post_id}` | 게시물 삭제 |

### 댓글
| Method | Endpoint | 설명 |
|--------|----------|------|
| GET | `/posts/{post_id}/comments` | 댓글 목록 |
| POST | `/posts/{post_id}/comments` | 댓글 작성 |
| DELETE | `/comments/{comment_id}` | 댓글 삭제 |

### 좋아요 / 팔로우
| Method | Endpoint | 설명 |
|--------|----------|------|
| POST | `/posts/{post_id}/like` | 좋아요 토글 |
| POST | `/users/{user_id}/follow` | 팔로우 토글 |
| GET | `/users/{user_id}/profile` | 사용자 프로필 조회 |

---

## 5. 화면 구성 (Frontend Routes)

| 경로 | 컴포넌트 | 설명 |
|------|----------|------|
| `/` | `LandingPage` | WebGL 인터랙티브 랜딩 (미로그인 시) |
| `/login` | `LoginPage` | 이메일 로그인 |
| `/signup` | `SignupPage` | 회원가입 |
| `/home` | `HomePage` | 팔로우 피드 홈 |
| `/explore` | `ExplorePage` | 전체 탐색 피드 |
| `/post/new` | `NewPostPage` | 새 게시물 작성 |
| `/post/:id` | `PostDetailPage` | 게시물 상세 + 댓글 |
| `/profile/:username` | `ProfilePage` | 사용자 프로필 + 내 피드 |

---

## 6. 디자인 시스템

### 컬러 토큰 (Cloud Dancer / 어스 팔레트)
```css
--color-bg-primary:    #F5F0EB;   /* Cloud Dancer (배경) */
--color-bg-secondary:  #EDE8E3;   /* 카드 배경 */
--color-surface:       #D9D0C7;   /* 구분선, 서피스 */
--color-text-primary:  #2C2723;   /* 메인 텍스트 */
--color-text-muted:    #7A706A;   /* 보조 텍스트 */
--color-accent:        #8B6F5E;   /* 어스 브라운 액센트 */
--color-accent-light:  #C4A99A;   /* 밝은 액센트 */
```

### 타이포그래피
- 헤드라인: Variable font (weight 100–900 애니메이션)
- 본문: 가독성 중심 sans-serif
- 키네틱 효과: 스크롤 또는 hover 시 font-weight/stretch 변화

### WebGL 인터랙션
- 랜딩 페이지: Three.js 기반 3D 인터랙티브 오브젝트
- 조건: `prefers-reduced-motion` 감지 시 정적 대체 렌더링 (접근성)
- 이미지 최적화: WebP 포맷, Lazy Loading, 적절한 해상도로 탄소발자국 최소화

---

## 7. 개발 단계 (Milestone)

### Phase 1 — 기반 구축 (1~2주)
- [ ] GitHub 레포 생성 및 `frontend/`, `backend/` 폴더 분리
- [ ] Supabase 프로젝트 생성 (DB 스키마, Storage 버킷 설정)
- [ ] Frontend: Vite + React 초기 설정, 라우팅, 디자인 토큰 정의
- [ ] Backend: FastAPI 프로젝트 초기 설정, Swagger 문서 확인
- [ ] Vercel에 Frontend / Backend 각각 배포 파이프라인 구성

### Phase 2 — 인증 및 프로필 (1주)
- [ ] Supabase Email 회원가입 / 로그인 구현
- [ ] JWT 토큰 기반 FastAPI 인증 미들웨어
- [ ] 프로필 페이지 (아바타 업로드 포함)

### Phase 3 — 피드 핵심 기능 (2주)
- [ ] 게시물 작성 (텍스트 + 이미지 멀티업로드)
- [ ] 내 피드 보기 (`/home`)
- [ ] 탐색 피드 (`/explore`)
- [ ] 좋아요 기능

### Phase 4 — 소셜 기능 (1주)
- [ ] 댓글 작성 / 삭제
- [ ] 팔로우 / 언팔로우
- [ ] 팔로우 기반 홈 피드 필터링

### Phase 5 — 디자인 완성 및 최적화 (1~2주)
- [ ] WebGL 랜딩 페이지 (Three.js)
- [ ] 키네틱 타이포그래피 적용
- [ ] 이미지 WebP 변환 + Lazy Loading
- [ ] 접근성 감사 (WCAG 2.1 AA) 및 `prefers-reduced-motion` 대응
- [ ] 성능 최적화 (Lighthouse 점수 개선)

### Phase 6 — QA 및 출시 (1주)
- [ ] 크로스 브라우저 테스트
- [ ] 모바일 반응형 점검
- [ ] Vercel 프로덕션 배포 최종 확인
- [ ] 도메인 연결 (선택)

---

## 8. 폴더 구조 (예정)

```
frontend/
├── public/
├── src/
│   ├── assets/          # 정적 리소스
│   ├── components/      # 공통 UI 컴포넌트
│   ├── features/        # 도메인별 기능 모듈
│   │   ├── auth/
│   │   ├── feed/
│   │   ├── post/
│   │   └── profile/
│   ├── hooks/           # 커스텀 훅
│   ├── lib/             # Supabase 클라이언트, API 클라이언트
│   ├── pages/           # 라우트별 페이지
│   ├── store/           # Zustand 전역 상태
│   └── styles/          # 디자인 토큰, 글로벌 CSS
└── vite.config.ts

backend/
├── app/
│   ├── api/             # 라우터 (auth, feed, comments, users)
│   ├── core/            # 설정, 미들웨어, 의존성
│   ├── models/          # Pydantic 스키마
│   └── services/        # 비즈니스 로직 (Supabase 연동)
├── main.py
└── requirements.txt
```

---

## 9. 환경 변수 관리

### Frontend (`.env`)
```
VITE_SUPABASE_URL=
VITE_SUPABASE_ANON_KEY=
VITE_API_BASE_URL=        # FastAPI 배포 URL
```

### Backend (`.env`)
```
SUPABASE_URL=
SUPABASE_SERVICE_ROLE_KEY=
SUPABASE_JWT_SECRET=
```

> Vercel 대시보드의 Environment Variables에 동일하게 등록 필요

---

## 10. 주요 리스크 및 대응

| 리스크 | 대응 방안 |
|--------|----------|
| Vercel Serverless의 콜드 스타트 지연 | FastAPI 경량 엔드포인트 유지, 불필요한 의존성 제거 |
| Supabase 무료 플랜 제한 (스토리지, Row 수) | 이미지 WebP 압축, 오래된 게시물 아카이브 정책 고려 |
| WebGL 미지원 브라우저 | `WebGLRenderingContext` 감지 후 정적 Fallback 렌더링 |
| CORS 이슈 (분리 배포) | FastAPI `CORSMiddleware`로 Frontend 도메인 명시적 허용 |
