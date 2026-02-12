# 계약서 문서 관리 & CSV 대용량 업로드 가이드

## 목차
1. [환경 설정](#1-환경-설정)
2. [MinIO (S3 호환 스토리지) 설정](#2-minio-설정)
3. [API 엔드포인트](#3-api-엔드포인트)
4. [CSV 대용량 업로드](#4-csv-대용량-업로드)
5. [트러블슈팅](#5-트러블슈팅)

---

## 1. 환경 설정

### 필요한 환경변수 (.env)

```env
# S3 / MinIO
S3_ENDPOINT=http://localhost:9000
S3_ACCESS_KEY=minioadmin
S3_SECRET_KEY=minioadmin
S3_BUCKET_NAME=contracts
S3_REGION=ap-northeast-2

# SMTP (이메일 - 계약서 업로드 시 고객에게 자동 발송) -> 아직 미구현
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your-email@gmail.com
SMTP_PASS=your-app-password
SMTP_FROM=your-email@gmail.com
```

> **참고:** SMTP 설정이 안 되어 있어도 파일 업로드는 정상 동작합니다. 이메일 발송만 실패하고 업로드는 성공합니다.

### 추가된 npm 패키지

```
@aws-sdk/client-s3         - S3/MinIO 파일 업로드/다운로드/삭제
@aws-sdk/s3-request-presigner - S3 presigned URL (현재 미사용, 향후 확장용)
csv-parser                 - CSV 파일 파싱
nodemailer                 - 이메일 발송
```

---

## 2. MinIO 설정

MinIO는 S3 호환 오브젝트 스토리지입니다. 로컬 개발환경에서 AWS S3 대신 사용합니다.

### Docker로 MinIO 실행

```bash
# 프로젝트 루트에서 실행
docker compose up -d
```

이 명령어로 MinIO 컨테이너가 실행됩니다:
- **API 포트**: `localhost:9000` (파일 업로드/다운로드용)
- **콘솔 포트**: `localhost:9001` (웹 UI)

### MinIO 웹 콘솔 접속

브라우저에서 `http://localhost:9001` 접속:
- **Username**: `minioadmin`
- **Password**: `minioadmin`

웹 콘솔에서 업로드된 파일을 직접 확인/관리할 수 있습니다.

### 버킷(Bucket) 자동 생성

첫 파일 업로드 시 `contracts` 버킷이 자동으로 생성됩니다.
수동으로 만들려면 MinIO 콘솔에서 `Create Bucket` > 이름: `contracts`

### MinIO 중지/재시작

```bash
# 중지
docker compose down

# 재시작 (데이터 유지)
docker compose up -d

# 데이터 포함 완전 삭제
docker compose down -v
```

### 파일 저장 경로 규칙

업로드된 파일은 S3에 다음 경로로 저장됩니다:
```
contracts/{contractId}/{timestamp}_{originalFileName}
```
예시: `contracts/1/1739350000000_계약서.pdf`

---

## 3. API 엔드포인트

> 모든 API는 JWT 인증이 필요합니다. `Authorization: Bearer {accessToken}` 헤더를 포함해주세요.

### 3-1. 계약서 문서 목록 조회

```
GET /contractDocuments?page=1&pageSize=10&searchBy=contractName&keyword=소나타
```

| 파라미터 | 타입 | 기본값 | 설명 |
|---------|------|--------|------|
| page | number | 1 | 페이지 번호 |
| pageSize | number | 10 | 페이지당 항목 수 |
| searchBy | string | - | 검색 기준 (`contractName` 또는 `userName`) |
| keyword | string | - | 검색어 |

**응답 예시:**
```json
{
  "currentPage": 1,
  "totalPages": 1,
  "totalItemCount": 2,
  "data": [
    {
      "id": 1,
      "contractName": "소나타 - 홍길동",
      "resolutionDate": "2026-03-01T00:00:00.000Z",
      "documentCount": 2,
      "userName": "김민기",
      "carNumber": "12가3456",
      "documents": [
        { "id": 1, "fileName": "계약서.pdf" },
        { "id": 2, "fileName": "견적서.pdf" }
      ]
    }
  ]
}
```

### 3-2. 계약서 추가 가능한 계약 목록 (드롭다운용)

```
GET /contractDocuments/draft
```

**응답 예시:**
```json
[
  { "id": 1, "data": "소나타 - 홍길동 고객님" },
  { "id": 2, "data": "아반떼 - 김철수 고객님" }
]
```

### 3-3. 계약서 문서 업로드

```
POST /contractDocuments/upload
Content-Type: multipart/form-data
```

| 필드 | 타입 | 설명 |
|------|------|------|
| contractDocument | file | 업로드할 파일 (최대 50MB) |
| contractId | number | 연결할 계약 ID |

**지원 파일 형식:** pdf, doc, docx, xls, xlsx, jpg, jpeg, png

**응답 예시:**
```json
{
  "contractDocumentId": 1
}
```

> 업로드 성공 시 해당 계약의 고객 이메일로 계약서가 자동 첨부 발송됩니다 (SMTP 설정 필요).

### 3-4. 계약서 문서 다운로드

```
GET /contractDocuments/{contractDocumentId}/download
```

파일이 직접 다운로드됩니다. 응답 헤더:
- `Content-Type`: 원본 파일의 MIME 타입
- `Content-Disposition`: `attachment; filename="원본파일명"`

### 3-5. 계약서 문서 삭제

```
DELETE /contractDocuments/{contractDocumentId}
```

**응답 예시:**
```json
{
  "message": "계약서 문서가 삭제되었습니다"
}
```

> S3의 파일과 DB의 메타데이터가 함께 삭제됩니다.

---

## 4. CSV 대용량 업로드

### 4-1. 고객 CSV 업로드

```
POST /customers/upload
Content-Type: multipart/form-data
```

| 필드 | 타입 | 설명 |
|------|------|------|
| file | file | CSV 파일 (최대 10MB, 최대 10,000행) |

**CSV 헤더 형식:**
```csv
name,email,gender,phoneNumber,region,ageGroup,memo
홍길동,hong@email.com,남성,010-1234-5678,서울,30대,VIP 고객
김영희,kim@email.com,여성,010-9876-5432,부산,20대,
```

| 필드 | 필수 | 설명 |
|------|------|------|
| name | O | 고객명 |
| email | O | 이메일 |
| gender | O | 성별 (남성/여성) |
| phoneNumber | O | 전화번호 |
| region | X | 지역 |
| ageGroup | X | 연령대 |
| memo | X | 메모 |

### 4-2. 차량 CSV 업로드

```
POST /cars/upload
Content-Type: multipart/form-data
```

| 필드 | 타입 | 설명 |
|------|------|------|
| file | file | CSV 파일 (최대 10MB, 최대 10,000행) |

**CSV 헤더 형식:**
```csv
carNumber,manufacturer,model,manufacturingYear,mileage,price,accidentCount,explanation,accidentDetails
12가3456,현대,소나타,2023,15000,25000000,0,,
34나5678,기아,K5,2022,30000,22000000,1,경미한 접촉사고,앞범퍼 교체
```

| 필드 | 필수 | 설명 |
|------|------|------|
| carNumber | O | 차량번호 |
| manufacturer | O | 제조사 |
| model | O | 모델명 |
| manufacturingYear | O | 제조연도 |
| mileage | O | 주행거리(km) |
| price | O | 가격(원) |
| accidentCount | X | 사고횟수 |
| explanation | X | 설명 |
| accidentDetails | X | 사고이력 상세 |

### CSV 업로드 응답

```json
{
  "message": "성공적으로 등록되었습니다"
}
```

---

## 5. 트러블슈팅

### Docker가 실행되지 않는 경우
```
Error: connect ECONNREFUSED 127.0.0.1:9000
```
-> Docker Desktop이 실행 중인지 확인 후 `docker compose up -d` 실행

### 포트 충돌 (3000번)
프론트엔드(Next.js)와 백엔드 모두 3000번 포트를 사용하면 충돌합니다.
-> `.env`에서 `PORT=4000` 등 다른 포트로 변경

### Prisma 스키마 변경 후 에러
```
Unknown field 'contractDocument' for include statement
```
-> `npx prisma generate` 실행하여 Prisma 클라이언트 재생성

### DB 스키마 동기화 (개발환경)
```bash
# 마이그레이션 생성 & 적용
npx prisma migrate dev

# 강제 리셋 (데이터 삭제됨!)
npx prisma db push --force-reset
npx prisma db seed
```

### 파일 업로드 시 413 에러
-> 계약서 파일: 최대 50MB / CSV 파일: 최대 10MB 제한

---

## 관련 파일 구조

```
src/
├── controllers/
│   ├── contractDocument.controller.ts   # 계약서 문서 HTTP 핸들러
│   └── bulkUpload.controller.ts         # CSV 업로드 HTTP 핸들러
├── services/
│   ├── contractDocument.service.ts      # 계약서 비즈니스 로직
│   └── bulkUpload.service.ts            # CSV 파싱 및 저장 로직
├── repositories/
│   ├── contractDocument.repository.ts   # 계약서 DB 접근
│   └── bulkUpload.repository.ts         # CSV 일괄 DB 저장
├── routes/
│   ├── contractDocument.route.ts        # 계약서 라우트 (/contractDocuments)
│   ├── customer.route.ts                # 고객 라우트 (POST /customers/upload)
│   └── car.route.ts                     # 차량 라우트 (POST /cars/upload)
├── middlewares/
│   └── fileUpload.middleware.ts         # multer 파일 업로드 미들웨어
├── utils/
│   ├── s3.util.ts                       # S3/MinIO 파일 관리
│   └── email.util.ts                    # 이메일 발송
├── types/
│   ├── contractDocument.type.ts         # 계약서 타입 정의
│   └── bulkUpload.type.ts              # CSV 업로드 타입 정의
├── docs/
│   └── contractDocument.yaml            # Swagger 문서
└── prisma/
    └── schema.prisma                    # ContractDocument 모델 포함
docker-compose.yml                       # MinIO Docker 설정
```
