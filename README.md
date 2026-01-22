# Travel Agent (종합선물세트) - n8n Multi-Tool Workflow

## 개요

**여행 통합 AI 어시스턴트** - Google SerpAPI를 활용한 항공편 및 호텔 검색 에이전트

사용자가 자연어로 여행 계획을 요청하면, AI 에이전트가 의도를 파악하고 적절한 도구를 자동으로 선택하여 항공편과 호텔을 검색합니다.

---

## 주요 기능

- ✈️ **항공편 검색**: Google Flights 데이터 (via SerpAPI)
- 🏨 **호텔 검색**: Google Hotels 데이터 (via SerpAPI)
- 🤖 **자연어 처리**: 한국어 및 영어 지원
- 🔄 **다중 요청 처리**: 한 번의 대화에서 항공편 + 호텔 동시 검색
- 📅 **스마트 날짜 인식**: "오늘", "내일", "다음주 월요일" 등 자동 변환

---

## 기술 스택

| 구성 요소 | 기술 |
|----------|------|
| **Workflow Engine** | n8n |
| **AI Model** | OpenRouter (Claude, GPT 등) |
| **Search API** | Google SerpAPI |
| **데이터 소스** | Google Flights, Google Hotels |

---

## 사용 시나리오

### 1. 단일 항공편 검색
```
사용자: "서울에서 도쿄 내일 항공편 알려줘"
에이전트:
  → 출발지: ICN (인천)
  → 도착지: NRT (나리타)
  → 날짜: 2026-01-23
  → Google Flights 검색 실행
```

### 2. 호텔만 검색
```
사용자: "파리 호텔 1월 25일부터 3일간"
에이전트:
  → 도시: Paris
  → 체크인: 2026-01-25
  → 체크아웃: 2026-01-28
  → Google Hotels 검색 실행
```

### 3. 다중 요청 (항공편 + 호텔)
```
사용자: "다음주 뉴욕 가는데 항공편이랑 호텔도 찾아줘"
에이전트:
  → Step 1: 출발지 확인 (필요 시 질문)
  → Step 2: Google Flights 검색 (ICN → JFK)
  → Step 3: Google Hotels 검색 (New York hotels)
  → Step 4: 통합 결과 제공
```

### 4. 상대적 날짜 처리
```
사용자: "모레 부산에서 제주도"
에이전트:
  → "모레" = 오늘 + 2일 = 2026-01-24
  → 부산 (PUS) → 제주 (CJU) 검색
```

---

## 설정 방법

### 전제 조건

1. **n8n 설치** (Self-hosted 또는 Cloud)
2. **SerpAPI 계정** 및 API 키
3. **OpenRouter 계정** 및 API 키

### Step 1: SerpAPI 설정

1. [SerpAPI](https://serpapi.com/) 가입
2. Dashboard에서 API Key 복사
3. n8n Credentials에 추가:
   - Credential Type: `SerpAPI`
   - Name: `SerpAPI account`
   - API Key: `[your-api-key]`

**무료 티어 한도**: 월 100회 검색

### Step 2: OpenRouter 설정

1. [OpenRouter](https://openrouter.ai/) 가입
2. API Key 발급
3. n8n Credentials에 추가:
   - Credential Type: `OpenRouter API`
   - Name: `OpenRouter account`
   - API Key: `[your-api-key]`

### Step 3: 워크플로우 임포트

1. n8n 대시보드에서 "Import from File" 클릭
2. `src/종합선물세트.json` 파일 선택
3. 임포트 완료 후 Credentials 연결 확인:
   - `Google_flights search in SerpApi` → SerpAPI account
   - `Google_hotels search in SerpApi` → SerpAPI account
   - `OpenRouter Chat Model` → OpenRouter account

### Step 4: 워크플로우 활성화

1. 워크플로우 우측 상단 "Inactive" 토글 클릭
2. "Active" 상태로 변경
3. Chat URL 복사하여 테스트

---

## 워크플로우 구조

```
[When chat message received]
          ↓
[Intent Analyzer Agent] ← [OpenRouter Chat Model]
          ↓
    ┌─────┴─────┐
    ↓           ↓
[Google Flights] [Google Hotels]
  (SerpAPI)       (SerpAPI)
```

### 노드 설명

1. **When chat message received**
   - 트리거: 사용자 메시지 수신
   - 웹훅 기반 채팅 인터페이스

2. **Intent Analyzer Agent**
   - 역할: AI 에이전트 (의도 분석 및 도구 선택)
   - 시스템 프롬프트: 여행 어시스턴트 역할 정의
   - 도구: Google Flights, Google Hotels

3. **OpenRouter Chat Model**
   - AI 모델: Claude/GPT 등
   - 에이전트와 연결되어 자연어 이해 수행

4. **Google_flights search in SerpApi**
   - 파라미터:
     - `departure_id`: 출발 공항 코드
     - `arrival_id`: 도착 공항 코드
     - `outbound_date`: 출발 날짜 (YYYY-MM-DD)
     - `return_date`: 귀국 날짜 (선택)

5. **Google_hotels search in SerpApi**
   - 파라미터:
     - `q`: 검색 쿼리 (예: "Paris hotels")
     - `check_in_date`: 체크인 날짜 (YYYY-MM-DD)
     - `check_out_date`: 체크아웃 날짜 (YYYY-MM-DD)

---

## API 레퍼런스

### 공항 코드 (IATA)

#### 한국
- **ICN** - 인천국제공항 (Seoul/Incheon)
- **GMP** - 김포국제공항 (Seoul/Gimpo)
- **PUS** - 김해국제공항 (Busan)
- **CJU** - 제주국제공항 (Jeju)

#### 아시아 주요 도시
- **NRT** - 나리타 (Tokyo, Japan)
- **HND** - 하네다 (Tokyo, Japan)
- **PVG** - 푸둥 (Shanghai, China)
- **BKK** - 수완나품 (Bangkok, Thailand)
- **SIN** - 창이 (Singapore)
- **HKG** - 홍콩국제공항 (Hong Kong)
- **TPE** - 타오위안 (Taipei, Taiwan)
- **SGN** - 떤선녓 (Ho Chi Minh, Vietnam)
- **HAN** - 노이바이 (Hanoi, Vietnam)
- **MNL** - 니노이 아키노 (Manila, Philippines)
- **DPS** - 응우라라이 (Bali, Indonesia)

#### 유럽
- **CDG** - 샤를드골 (Paris, France)
- **LHR** - 히드로 (London, UK)
- **FRA** - 프랑크푸르트 (Frankfurt, Germany)
- **AMS** - 스키폴 (Amsterdam, Netherlands)

#### 미주
- **JFK** - 존 F. 케네디 (New York, USA)
- **LAX** - LA 국제공항 (Los Angeles, USA)
- **SFO** - 샌프란시스코 국제공항 (San Francisco, USA)
- **ORD** - 오헤어 (Chicago, USA)
- **SEA** - 시애틀-타코마 (Seattle, USA)

### 호텔 검색 쿼리 예시

- `"Paris hotels"` - 파리 호텔
- `"Tokyo hotels"` - 도쿄 호텔
- `"Seoul hotels"` - 서울 호텔
- `"New York hotels"` - 뉴욕 호텔
- `"Bangkok hotels"` - 방콕 호텔

**중요**: 호텔 검색 시 영어 도시명 사용 필수

---

## 날짜 처리

### 상대적 날짜 키워드

| 한국어 | English | 변환 규칙 |
|-------|---------|---------|
| 오늘 | today | 현재 날짜 |
| 내일 | tomorrow | 오늘 + 1일 |
| 모레 | day after tomorrow | 오늘 + 2일 |
| 다음주 월요일 | next Monday | 다음 월요일 계산 |
| 크리스마스 | Christmas | 현재 연도 12월 25일 |

### 날짜 형식

- **입력**: 자연어 ("내일", "1월 25일", "다음주")
- **내부 처리**: YYYY-MM-DD (예: 2026-01-22)
- **제약**: 과거 날짜 검색 불가 (오늘 이후만 가능)

---

## 응답 형식

### 항공편 검색 결과 예시

```markdown
### ✈️ 항공편 검색 결과

📍 경로: 서울 (ICN) → 도쿄 (NRT)
📅 날짜: 2026-01-23

**추천 옵션:**

1. Korean Air
   - 출발: 09:00 (인천국제공항)
   - 도착: 11:30 (나리타공항)
   - 소요시간: 2시간 30분
   - 가격: $350 (약 ₩455,000)
   - 경유: 직항

2. Asiana Airlines
   - 출발: 14:00 (인천국제공항)
   - 도착: 16:30 (나리타공항)
   - 소요시간: 2시간 30분
   - 가격: $320 (약 ₩416,000)
   - 경유: 직항

💡 가격은 참고용이며 실시간으로 변동될 수 있습니다.
```

### 호텔 검색 결과 예시

```markdown
### 🏨 호텔 검색 결과

📍 위치: Paris
📅 기간: 2026-01-25 ~ 2026-01-28 (3박)

**추천 숙소:**

1. Hotel Plaza Athénée
   - 위치: 25 Avenue Montaigne, 8th arr., 75008 Paris
   - 가격: $450/박 (약 ₩652,500)
   - 평점: 4.8/5 ⭐
   - 특징: 에펠탑 전망, 5성급, 무료 Wi-Fi

2. Hotel Le Marais
   - 위치: 36 Rue du Roi de Sicile, 4th arr., 75004 Paris
   - 가격: $180/박 (약 ₩261,000)
   - 평점: 4.5/5 ⭐
   - 특징: 마레 지구, 부티크 호텔, 조식 포함

💡 가격은 1박 기준이며 세금/수수료가 추가될 수 있습니다.
```

---

## 에러 처리

### 일반적인 오류 및 해결

| 오류 상황 | 에이전트 응답 |
|----------|-------------|
| 출발지 미지정 | "출발지를 알려주세요" |
| 날짜 미지정 | "정확한 날짜를 알려주세요 (예: 내일, 1월 25일)" |
| 과거 날짜 지정 | "과거 날짜는 검색할 수 없습니다. 오늘 이후의 날짜를 지정해주세요." |
| 공항 코드 모호 | "도쿄에는 나리타(NRT)와 하네다(HND) 공항이 있습니다. 어느 공항을 선호하시나요?" |
| API 오류 | "현재 항공편 검색 서비스에 일시적인 문제가 있습니다. 잠시 후 다시 시도해주세요." |
| 검색 결과 없음 | "조건에 맞는 항공편을 찾을 수 없습니다. 날짜나 공항을 변경해보세요." |

---

## 제약사항

- ⚠️ **정보 제공만 가능**: 예약 기능 없음 (사용자가 별도로 예약 필요)
- ⚠️ **가격 변동**: 표시된 가격은 참고용 (실시간 변동 가능)
- ⚠️ **실시간 재고 미제공**: 예약 가능 여부는 공식 사이트에서 확인 필요
- ⚠️ **과거 날짜 제한**: 오늘 이전 날짜는 검색 불가
- ⚠️ **SerpAPI 무료 한도**: 월 100회 검색 제한 (유료 플랜 필요 시 업그레이드)

---

## 통화 변환 기준

| 통화 | 원화 환율 (근사치) |
|-----|-----------------|
| 1 USD | ₩1,300 |
| 1 EUR | ₩1,450 |
| 1 JPY | ₩9 |
| 1 CNY | ₩180 |

**참고**: 환율은 근사치이며 실제 환율과 다를 수 있습니다.

---

## 트러블슈팅

### 1. SerpAPI 오류 발생

**증상**: "API 오류" 메시지 표시

**해결 방법**:
- SerpAPI 크레덴셜이 올바르게 설정되었는지 확인
- SerpAPI 대시보드에서 API 키 유효성 확인
- 무료 티어 한도 (월 100회) 초과 여부 확인
- [SerpAPI Status](https://serpapi.com/status) 페이지에서 서비스 상태 확인

### 2. 날짜 인식 오류

**증상**: 과거 날짜로 검색 시도

**해결 방법**:
- 시스템 프롬프트에서 현재 연도 확인 (2026)
- "오늘" 대신 구체적인 날짜 지정 (예: "2026-01-25")
- AI 모델이 날짜 계산을 제대로 하는지 테스트

### 3. 공항 코드 인식 실패

**증상**: "출발지를 더 구체적으로 알려주세요" 메시지

**해결 방법**:
- 도시명 대신 공항 코드 직접 사용 (예: "서울" → "ICN")
- 시스템 프롬프트의 공항 코드 리스트에 추가
- 미국 주(state) 이름만 제공 시 구체적인 도시명 요청

### 4. OpenRouter 연결 오류

**증상**: AI 응답 없음

**해결 방법**:
- OpenRouter 크레덴셜 확인
- OpenRouter 계정 잔액 확인
- 모델 선택 확인 (Claude, GPT 등)

### 5. 워크플로우 활성화 실패

**증상**: "Credential not found" 오류

**해결 방법**:
1. 모든 노드의 크레덴셜 재연결
2. n8n 워크플로우 저장 후 재활성화
3. 크레덴셜 이름이 정확히 일치하는지 확인:
   - SerpAPI: `SerpAPI account`
   - OpenRouter: `OpenRouter account`

---

## 개선 가능한 부분

### 향후 추가 기능 제안

1. **렌터카 검색**: SerpAPI Google Car Rental API 통합
2. **환율 실시간 조회**: Exchange Rate API 추가
3. **날씨 정보**: Weather API로 목적지 날씨 제공
4. **여행지 추천**: AI 기반 개인화 추천 시스템
5. **가격 알림**: 특정 가격 이하일 때 알림 (Webhook)
6. **여행 일정표 생성**: 항공편/호텔 정보를 PDF로 출력
7. **다국어 지원 확대**: 일본어, 중국어 등

---

## 비교: SerpAPI vs Amadeus API

| 기준 | SerpAPI | Amadeus API |
|------|---------|-------------|
| 데이터 소스 | Google Flights/Hotels | Amadeus 항공 네트워크 |
| 정확도 | 높음 (실제 Google 결과) | 높음 (업계 표준) |
| 무료 티어 | 월 100회 | 월 2,000회 (개발자) |
| 설정 난이도 | 쉬움 | 중간 (OAuth 필요) |
| 실시간 가격 | 지원 | 지원 |
| 예약 기능 | 미지원 | 지원 (추가 설정) |
| 보안 | API Key | OAuth 2.0 |

**선택 이유**: SerpAPI는 설정이 간단하고 Google 데이터에 직접 접근 가능하여 프로토타입 및 정보 제공형 에이전트에 적합합니다.

---

## 라이선스

이 워크플로우는 학습 및 개인 프로젝트 용도로 제공됩니다.

**사용 제한**:
- ✅ 개인 사용 및 학습 목적
- ✅ 비상업적 프로젝트
- ❌ 상업적 서비스 운영 (SerpAPI 및 OpenRouter 라이선스 확인 필요)

---

## 기여

개선 사항이나 버그 리포트는 환영합니다!

---

## 참고 자료

- [SerpAPI Documentation](https://serpapi.com/docs)
- [n8n Documentation](https://docs.n8n.io/)
- [OpenRouter Documentation](https://openrouter.ai/docs)
- [Google Flights API (via SerpAPI)](https://serpapi.com/google-flights-api)
- [Google Hotels API (via SerpAPI)](https://serpapi.com/google-hotels-api)

---

**마지막 업데이트**: 2026-01-22
**버전**: 2.0 (SerpAPI 기반, 여행 전용)
