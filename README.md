# 모이소 홈페이지 PayPal QR 코드 결제 안내 시스템

IMWEB 기반 모이소 쇼핑몰의 국제 결제(PayPal QR 코드) 시스템 구현 예시

---

## 📋 프로젝트 개요

모이소의 글로벌 고객 접근성 향상을 위해, 외국인 고객이 PayPal을 통해 상품 결제를 원활하게 진행할 수 있도록 QR 코드 기반 결제 안내 시스템을 구축합니다.

### 주요 배경
- **플랫폼**: IMWEB 기반 쇼핑몰
- **제약 사항**: '구매하기' 버튼 밑 섹션에 직접 QR 코드 삽입 불가
- **해결 방안**: 상품 상세 설명글 하단에 결제 안내 페이지 링크 삽입

---

## 🎯 구현 방식

### 1. 위치 및 방법
- **위치**: 상품 상세 페이지 내 설명글 하단 (IMWEB 수정 가능 영역)
- **방법**: QR 코드가 포함된 별도 결제 안내 페이지로 연결하는 링크 버튼

### 2. 장점
- 다수 상품 구매 시 개별 QR 코드 스캔의 비효율성 해소
- 일괄 등록 및 관리 용이
- 사용자 경험 개선

---

## 📁 파일 구조

```
Paypal결제랜딩페이지/
│
├── 요구사항.txt                    # 프로젝트 요구사항 정리
├── README.md                       # 이 문서
│
├── moiso_qr_code.png              # PayPal QR 코드 이미지
├── QR코드이미지_모이소Paypal결제.jpg
├── 모이소Paypal결제QR코드.jpg
│
├── paypal_section.html            # IMWEB 삽입용 PayPal 안내 섹션 코드
├── product_detail_example.html    # 상품 상세 페이지 전체 예시
└── payment_guide.html             # PayPal QR 코드 결제 안내 페이지
```

---

## 🚀 사용 방법

### 1. IMWEB에 PayPal 안내 섹션 삽입

#### 방법 A: HTML 직접 삽입
1. IMWEB 관리자 페이지 접속
2. 상품 관리 > 상품 상세 페이지 편집
3. 상세 설명글 하단에 `paypal_section.html` 코드 복사 & 붙여넣기

#### 방법 B: 맞춤 레이아웃 사용
1. IMWEB 디자인 모드 진입
2. "맞춤 레이아웃" 또는 "HTML/CSS 편집" 기능 사용
3. 상품 상세 페이지 템플릿에 `paypal_section.html` 코드 추가

### 2. 결제 안내 페이지 설정
1. `payment_guide.html` 파일을 IMWEB 게시판 또는 페이지로 등록
2. 또는 별도 호스팅 후 URL 연결
3. `paypal_section.html`의 링크 URL을 실제 안내 페이지 주소로 변경

```html
<!-- paypal_section.html 내부 -->
<a href="실제_결제안내페이지_URL" class="...">
  View PayPal QR Code
</a>
```

### 3. QR 코드 이미지 업로드
1. `moiso_qr_code.png` 파일을 IMWEB 파일 관리자에 업로드
2. `payment_guide.html`의 이미지 경로를 업로드된 URL로 변경

```html
<!-- payment_guide.html 내부 -->
<img src="업로드된_QR코드_이미지_URL" alt="PayPal QR Code">
```

---

## 🎨 디자인 특징

### Tailwind CSS 기반
- **스타일**: '오브젝트 쇼핑몰' 스타일의 깔끔하고 감성적인 디자인
- **반응형**: 모바일/태블릿/데스크톱 모든 디바이스 지원
- **색상**: 블루/인디고 그라디언트 계열 (신뢰성 강조)

### UI/UX 고려사항
- 명확한 시각적 구분 (그라디언트 배경, 테두리)
- 직관적인 아이콘 사용
- 영어/한국어 이중 언어 지원
- 호버 애니메이션으로 인터랙티브한 경험 제공

---

## 📱 예시 화면 미리보기

### 1. 상품 상세 페이지 (product_detail_example.html)
상품 정보, 이미지, 구매 버튼과 함께 하단에 PayPal 결제 안내 섹션이 자연스럽게 통합된 전체 페이지 예시

**주요 구성 요소:**
- 상품 이미지 갤러리
- 상품 정보 및 가격
- 옵션/수량 선택
- 구매 버튼
- 상세 설명 이미지
- **PayPal 결제 안내 섹션** ⭐

### 2. PayPal 안내 섹션 (paypal_section.html)
IMWEB에 직접 삽입할 수 있는 독립적인 섹션 코드

**주요 기능:**
- 결제 안내 문구 (영어/한국어)
- "View PayPal QR Code" 버튼 (결제 안내 페이지로 이동)
- FAQ 링크
- 추가 안내 메시지

### 3. 결제 안내 페이지 (payment_guide.html)
QR 코드를 실제로 스캔할 수 있는 독립 페이지

**주요 구성 요소:**
- PayPal QR 코드 이미지 (큰 사이즈, 중앙 배치)
- 결제 방법 단계별 안내 (1-4단계)
- FAQ 섹션
- 고객 지원 정보
- 안전한 결제 보증 표시

---

## 🔧 커스터마이징 가이드

### 1. 색상 변경
Tailwind CSS 클래스를 수정하여 브랜드 색상에 맞게 조정

```html
<!-- 블루 계열 → 그린 계열 변경 예시 -->
from-blue-600 to-indigo-600
→ from-green-600 to-emerald-600
```

### 2. 텍스트 수정
영어/한국어 텍스트를 브랜드 톤에 맞게 수정

```html
<p>For international customers, we offer PayPal QR code payment.</p>
→ <p>Overseas customers can easily pay with PayPal.</p>
```

### 3. 버튼 링크 변경
실제 환경에 맞게 URL 수정

```html
<a href="/payment-guide">  ← 이 부분을 실제 URL로 변경
```

### 4. 추가 언어 지원
필요시 중국어, 일본어 등 추가 언어 삽입

```html
<p class="text-sm text-gray-700 mt-2">
  <span class="font-semibold">海外のお客様へ</span>
  PayPal QRコード決済サービスを提供しています。
</p>
```

---

## ⚠️ 중요 안내사항

### 현재 방식의 제약
- **다수 상품 구매 시**: 각 상품마다 개별 QR 코드 스캔 필요
- **자동화 부족**: 장바구니 일괄 결제 불가

### 향후 계획
- 정식 PayPal PG 시스템 연동 검토
- 장바구니 통합 결제 기능
- 자동 환율 계산 및 표시

> 정식 국제 PG 시스템 연동은 별도 계약 및 비용 협의가 필요합니다.

---

## 📞 지원 및 문의

### 기술 문의
- **IMWEB 솔루션 관련**: 보구정(임은영 대리)
- **결제 시스템 관련**: 모이소 고객센터

### 고객 문의
- **이메일**: support@moiso.com
- **전화**: 1588-0000

---

## 📝 버전 정보

**버전**: 1.0
**최종 수정일**: 2025.11.10
**기반 미팅**: 2025.11.06 임은영 대리님과의 협의

---

## 🎬 빠른 시작 가이드

### 1단계: 파일 확인
```bash
# 필요한 파일이 모두 있는지 확인
- paypal_section.html ✓
- payment_guide.html ✓
- moiso_qr_code.png ✓
```

### 2단계: 브라우저에서 예시 확인
```
product_detail_example.html 파일을 더블클릭하여 브라우저에서 열기
→ 전체 페이지 레이아웃과 PayPal 안내 섹션 위치 확인
```

### 3단계: IMWEB에 적용
```
1. paypal_section.html 코드 복사
2. IMWEB 상품 상세 페이지 편집기 열기
3. 상세 설명글 하단에 HTML 모드로 붙여넣기
4. 저장 및 미리보기
```

### 4단계: 결제 안내 페이지 연결
```
1. payment_guide.html을 IMWEB 게시판/페이지로 등록
2. 등록된 페이지의 URL 복사
3. paypal_section.html의 버튼 링크 URL 변경
4. 저장 및 테스트
```

---

## 🛠️ 기술 스택

- **HTML5**: 시맨틱 마크업
- **Tailwind CSS**: 유틸리티 우선 CSS 프레임워크
- **SVG Icons**: 확장 가능한 벡터 아이콘
- **Responsive Design**: 모바일 퍼스트 반응형 디자인

---

## 📊 브라우저 호환성

| 브라우저 | 버전 | 지원 |
|---------|------|------|
| Chrome | 90+ | ✅ |
| Firefox | 88+ | ✅ |
| Safari | 14+ | ✅ |
| Edge | 90+ | ✅ |
| Mobile Safari | iOS 14+ | ✅ |
| Chrome Mobile | Android 5+ | ✅ |

---

## 📖 참고 자료

- [IMWEB 도움말 센터](https://help.imweb.me/)
- [PayPal 개발자 문서](https://developer.paypal.com/)
- [Tailwind CSS 공식 문서](https://tailwindcss.com/)

---

## 라이선스

© 2025 MOISO. All rights reserved.

이 프로젝트는 모이소 내부 사용을 위해 제작되었습니다.
