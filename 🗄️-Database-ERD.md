
살인청부업자 전용 쇼핑몰 및 실시간 문의 플랫폼 **MurderHelp**의 관계형 데이터베이스(RDB) 설계도입니다.

---

## 📌 ERD 다이어그램

<!-- 아래에 ERD 이미지를 드래그 앤 드롭해서 업로드하세요 -->
![MurderHelp ERD](https://github.com/user-attachments/assets/264c0901-046f-4288-8a29-91cb17f8934d)

---

## 📋 핵심 도메인 및 테이블 구조

| 도메인 | 테이블명 | 설명 |
| :--- | :--- | :--- |
| **회원 (Member)** | `members`, `member_spending`, `refresh_tokens` | 회원 기본 정보, 등급별 누적 결제액, 리프레시 토큰 관리 |
| **상품 (Product)** | `products`, `product_specs`, `categories` | 무기 및 서비스 상품 정보, 상품 상세 스펙, 카테고리 분류 |
| **주문 (Order)** | `orders`, `order_items`, `cart_items` | 장바구니 및 주문 내역, 주문 상품 상세 |
| **결제/환불 (Payment)** | `payments`, `refunds`, `refund_items`, `webhook_events` | 포트원(PortOne) 결제/웹훅 이력 및 환불 처리 정보 |
| **채팅/챗봇 (Chat)** | `chat_rooms`, `chat_messages` | 1:1 상담 및 챗봇 인터랙션을 위한 채팅방/메시지 내역 |
| **리뷰 (Review)** | `reviews` | 구매 완료된 상품에 대한 별점 및 리뷰 내역 |