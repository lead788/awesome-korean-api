# awesome-korean-api

한국 서비스에 자주 쓰는 확인·조회 기능을 기능 하나당 패키지 하나로 나눈 Node.js 라이브러리 모음입니다.
**에이픽(APICK) 인증키 하나로 이 목록의 모든 기능은 물론 계좌·신분증·사업자·등기·차량·부동산·택배·OCR·AI 생성까지 에이픽의 모든 API를 쓸 수 있습니다.** 승인·심사·계약 없이 회원가입만으로 시작하고, 쓴 만큼만 결제하며, 가격은 모두 공개입니다.

모든 패키지는 의존성이 없고(Node 18+), 같은 인증키 하나로 동작합니다. 키는 [apick.app](https://apick.app/?utm_source=github&utm_medium=awesome&utm_campaign=awesome-korean-api) 에서 회원가입만으로 발급받고, 먼저 `test: true` 옵션으로 요금 없이 응답 형식을 확인할 수 있습니다.

```js
const { lookupAccountHolder } = require('korean-account-holder');
const result = await lookupAccountHolder({ bank: '004', account_num: '123456789012' }, { test: true });
```

## 계좌·본인 확인

| 패키지 | 설명 | 링크 |
| --- | --- | --- |
| [`korean-account-holder`](https://www.npmjs.com/package/korean-account-holder) | 은행과 계좌번호로 예금주명을 확인하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-account-holder) · [사용법](https://apick.app/dev_guide/account_realname?utm_source=github&utm_medium=awesome&utm_campaign=korean-account-holder) |
| [`korean-id-verify`](https://www.npmjs.com/package/korean-id-verify) | 주민등록증·운전면허증·여권·외국인등록증 진위를 확인하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-id-verify) · [사용법](https://apick.app/dev_guide/identi_card1?utm_source=github&utm_medium=awesome&utm_campaign=korean-id-verify) |
| [`korean-transfer-1won`](https://www.npmjs.com/package/korean-transfer-1won) | 1원을 보내 계좌 소유를 확인하는 1원 인증 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-transfer-1won) · [사용법](https://apick.app/dev_guide/transfer_1won?utm_source=github&utm_medium=awesome&utm_campaign=korean-transfer-1won) |
| [`korean-name-rrn-verify`](https://www.npmjs.com/package/korean-name-rrn-verify) | 이름과 주민등록번호가 일치하는지 확인하는 실명 확인 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-name-rrn-verify) · [사용법](https://apick.app/dev_guide/name_rrn_auth?utm_source=github&utm_medium=awesome&utm_campaign=korean-name-rrn-verify) |
| [`korean-id-image-verify`](https://www.npmjs.com/package/korean-id-image-verify) | 신분증 사진을 올리면 판독 후 진위를 확인하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-id-image-verify) · [사용법](https://apick.app/dev_guide/identi_card_image1?utm_source=github&utm_medium=awesome&utm_campaign=korean-id-image-verify) |
| [`korean-employment-cert`](https://www.npmjs.com/package/korean-employment-cert) | 본인 승인 후 고용보험 기반 재직·고용 이력을 조회하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-employment-cert) · [사용법](https://apick.app/dev_guide/data_employment?utm_source=github&utm_medium=awesome&utm_campaign=korean-employment-cert) |
| [`korean-tax-cert`](https://www.npmjs.com/package/korean-tax-cert) | 본인 승인 후 납세·납부 이력을 조회하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-tax-cert) · [사용법](https://apick.app/dev_guide/data_tax_payment_history?utm_source=github&utm_medium=awesome&utm_campaign=korean-tax-cert) |
| [`korean-income-cert`](https://www.npmjs.com/package/korean-income-cert) | 본인 승인 후 일용·간이·용역 소득 내역을 조회하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-income-cert) · [사용법](https://apick.app/dev_guide/data_income_by_payer?utm_source=github&utm_medium=awesome&utm_campaign=korean-income-cert) |
| [`korean-verification-packages`](https://www.npmjs.com/package/korean-verification-packages) | 경력 검증, 운전직 채용, 사업자 대출, 개인회생, 연말정산, 폐업 정리용 묶음 조회를 본인 승인으로 받아오는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-verification-packages) · [사용법](https://apick.app/dev_guide/data_pkg_career_verification?utm_source=github&utm_medium=awesome&utm_campaign=korean-verification-packages) |

## 사업자·기업·부동산

| 패키지 | 설명 | 링크 |
| --- | --- | --- |
| [`korean-corp-registry`](https://www.npmjs.com/package/korean-corp-registry) | 법인등기부등본을 검색하고 열람·발급(PDF)하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-corp-registry) · [사용법](https://apick.app/dev_guide/registry_corporate_search?utm_source=github&utm_medium=awesome&utm_campaign=korean-corp-registry) |
| [`korean-realestate-registry`](https://www.npmjs.com/package/korean-realestate-registry) | 부동산 등기부등본을 검색하고 열람·발급(PDF)하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-realestate-registry) · [사용법](https://apick.app/dev_guide/registry_realestate_search?utm_source=github&utm_medium=awesome&utm_campaign=korean-realestate-registry) |
| [`korean-biz-detail`](https://www.npmjs.com/package/korean-biz-detail) | 사업자등록번호로 사업자 상태·상세 정보를 조회하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-biz-detail) · [사용법](https://apick.app/dev_guide/biz_detail?utm_source=github&utm_medium=awesome&utm_campaign=korean-biz-detail) |
| [`korean-venture-check`](https://www.npmjs.com/package/korean-venture-check) | 사업자번호로 벤처기업 인증 여부를 확인하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-venture-check) · [사용법](https://apick.app/dev_guide/venture_biz_info?utm_source=github&utm_medium=awesome&utm_campaign=korean-venture-check) |
| [`korean-building-register`](https://www.npmjs.com/package/korean-building-register) | 건축물대장을 조회하는 Node.js 라이브러리(요청→결과 방식과 즉시 조회 지원) | [GitHub](https://github.com/lead788/korean-building-register) · [사용법](https://apick.app/dev_guide/data_building_register?utm_source=github&utm_medium=awesome&utm_campaign=korean-building-register) |
| [`korean-biz-registration-cert`](https://www.npmjs.com/package/korean-biz-registration-cert) | 사업자등록증명을 발급받는 Node.js 라이브러리(요청→승인→결과) | [GitHub](https://github.com/lead788/korean-biz-registration-cert) · [사용법](https://apick.app/dev_guide/data_business_registration_cert?utm_source=github&utm_medium=awesome&utm_campaign=korean-biz-registration-cert) |
| [`korean-corp-finance`](https://www.npmjs.com/package/korean-corp-finance) | 법인등록번호로 기업 재무정보를 조회하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-corp-finance) · [사용법](https://apick.app/dev_guide/corp_finance?utm_source=github&utm_medium=awesome&utm_campaign=korean-corp-finance) |
| [`korean-land-register`](https://www.npmjs.com/package/korean-land-register) | 토지대장을 조회하는 Node.js 라이브러리(요청→결과 방식) | [GitHub](https://github.com/lead788/korean-land-register) · [사용법](https://apick.app/dev_guide/data_land_register?utm_source=github&utm_medium=awesome&utm_campaign=korean-land-register) |
| [`korean-ecommerce-registration`](https://www.npmjs.com/package/korean-ecommerce-registration) | 쇼핑몰·온라인 판매자의 통신판매업 신고 여부를 확인하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-ecommerce-registration) · [사용법](https://apick.app/dev_guide/ecommerce_registration?utm_source=github&utm_medium=awesome&utm_campaign=korean-ecommerce-registration) |
| [`korean-debarred-company`](https://www.npmjs.com/package/korean-debarred-company) | 거래·계약 전에 부정당제재(입찰 참가 제한) 업체인지 확인하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-debarred-company) · [사용법](https://apick.app/dev_guide/debarred_company?utm_source=github&utm_medium=awesome&utm_campaign=korean-debarred-company) |
| [`korean-corp-disclosure`](https://www.npmjs.com/package/korean-corp-disclosure) | 상장·외감 기업의 기업 스냅샷, 공시 이벤트, 재무 건전성을 분석하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-corp-disclosure) · [사용법](https://apick.app/dev_guide/dart_company?utm_source=github&utm_medium=awesome&utm_campaign=korean-corp-disclosure) |
| [`korean-bid-notice`](https://www.npmjs.com/package/korean-bid-notice) | 공공 입찰 기회와 낙찰 경쟁 상황을 분석하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-bid-notice) · [사용법](https://apick.app/dev_guide/bid_notice?utm_source=github&utm_medium=awesome&utm_campaign=korean-bid-notice) |
| [`korean-tax-clearance-cert`](https://www.npmjs.com/package/korean-tax-clearance-cert) | 납세증명서, 납부내역증명, 소득금액증명, 표준재무제표증명, 폐업사실증명을 본인 승인으로 받아오는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-tax-clearance-cert) · [사용법](https://apick.app/dev_guide/data_tax_clearance_cert?utm_source=github&utm_medium=awesome&utm_campaign=korean-tax-clearance-cert) |
| [`korean-cash-receipt`](https://www.npmjs.com/package/korean-cash-receipt) | 현금영수증 발급내역, 소득공제 내역, 정정·취소 내역을 본인 승인으로 받아오는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-cash-receipt) · [사용법](https://apick.app/dev_guide/data_cash_receipt_deduction?utm_source=github&utm_medium=awesome&utm_campaign=korean-cash-receipt) |
| [`korean-etax-invoice`](https://www.npmjs.com/package/korean-etax-invoice) | 전자세금계산서 매입·매출 내역과 합계표, 거래처·품목, 전송 상태를 본인 승인으로 받아오는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-etax-invoice) · [사용법](https://apick.app/dev_guide/data_etax_sales_list?utm_source=github&utm_medium=awesome&utm_campaign=korean-etax-invoice) |
| [`korean-business-sales-purchase`](https://www.npmjs.com/package/korean-business-sales-purchase) | 사업자의 매출·매입 내역과 누계, 가맹점·소비자 사용 내역, 증빙서류 묶음을 본인 승인으로 받아오는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-business-sales-purchase) · [사용법](https://apick.app/dev_guide/data_business_sales?utm_source=github&utm_medium=awesome&utm_campaign=korean-business-sales-purchase) |
| [`korean-biz-search`](https://www.npmjs.com/package/korean-biz-search) | 업종·지역·키워드로 사업자를 찾는 통합 검색 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-biz-search) · [사용법](https://apick.app/dev_guide/biz_search?utm_source=github&utm_medium=awesome&utm_campaign=korean-biz-search) |
| [`korean-tax-verify`](https://www.npmjs.com/package/korean-tax-verify) | 세금 증명서 원본, 전자세금계산서 발급 사실, 등기·증명서 발급확인번호를 확인하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-tax-verify) · [사용법](https://apick.app/dev_guide/tax_cert_verify?utm_source=github&utm_medium=awesome&utm_campaign=korean-tax-verify) |

## 차량

| 패키지 | 설명 | 링크 |
| --- | --- | --- |
| [`korean-vehicle-history`](https://www.npmjs.com/package/korean-vehicle-history) | 차량 통합이력과 자동차등록원부를 조회하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-vehicle-history) · [사용법](https://apick.app/dev_guide/data_vehicle_history?utm_source=github&utm_medium=awesome&utm_campaign=korean-vehicle-history) |
| [`korean-vehicle-recall`](https://www.npmjs.com/package/korean-vehicle-recall) | 차량의 리콜 대상 여부를 확인하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-vehicle-recall) · [사용법](https://apick.app/dev_guide/vehicle_recall?utm_source=github&utm_medium=awesome&utm_campaign=korean-vehicle-recall) |
| [`korean-vehicle-tax-calc`](https://www.npmjs.com/package/korean-vehicle-tax-calc) | 배기량과 차령으로 자동차세를 계산하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-vehicle-tax-calc) · [사용법](https://apick.app/dev_guide/vehicle_tax_calc?utm_source=github&utm_medium=awesome&utm_campaign=korean-vehicle-tax-calc) |
| [`korean-car-flooding-check`](https://www.npmjs.com/package/korean-car-flooding-check) | 차량의 침수차 여부와 폐차·사고 처리 여부를 확인하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-car-flooding-check) · [사용법](https://apick.app/dev_guide/get_car_flooding?utm_source=github&utm_medium=awesome&utm_campaign=korean-car-flooding-check) |
| [`korean-vehicle-data`](https://www.npmjs.com/package/korean-vehicle-data) | 차량 목록, 차종별 정보, 배출가스 인증, 부품 품번을 조회하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-vehicle-data) · [사용법](https://apick.app/dev_guide/vehicle_catalog?utm_source=github&utm_medium=awesome&utm_campaign=korean-vehicle-data) |
| [`korean-hipass-unpaid`](https://www.npmjs.com/package/korean-hipass-unpaid) | 하이패스 통행료 미납 여부를 확인하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-hipass-unpaid) · [사용법](https://apick.app/dev_guide/hipass_unpaid?utm_source=github&utm_medium=awesome&utm_campaign=korean-hipass-unpaid) |
| [`korean-driver-license-check`](https://www.npmjs.com/package/korean-driver-license-check) | 운전면허 보유 상태, 7년 무사고, 기납 과태료·범칙금, 운전경력증명을 본인 승인으로 받아오는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-driver-license-check) · [사용법](https://apick.app/dev_guide/data_driving_license?utm_source=github&utm_medium=awesome&utm_campaign=korean-driver-license-check) |

## 문서·이미지 판독

| 패키지 | 설명 | 링크 |
| --- | --- | --- |
| [`korean-id-masking`](https://www.npmjs.com/package/korean-id-masking) | 신분증 이미지를 판독하고 주민번호를 가리는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-id-masking) · [사용법](https://apick.app/dev_guide/identity_document_id_card?utm_source=github&utm_medium=awesome&utm_campaign=korean-id-masking) |
| [`korean-ocr`](https://www.npmjs.com/package/korean-ocr) | 이미지 속 한글·영문 글자를 인식하는 OCR Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-ocr) · [사용법](https://apick.app/dev_guide/ocr?utm_source=github&utm_medium=awesome&utm_campaign=korean-ocr) |
| [`korean-id-ocr`](https://www.npmjs.com/package/korean-id-ocr) | 주민등록증·운전면허증 이미지에서 항목을 추출하는 OCR Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-id-ocr) · [사용법](https://apick.app/dev_guide/ocr_identi1?utm_source=github&utm_medium=awesome&utm_campaign=korean-id-ocr) |
| [`korean-pdf-tools`](https://www.npmjs.com/package/korean-pdf-tools) | HTML·DOCX를 PDF로, PDF를 DOCX·이미지로 바꾸고 PDF를 합치는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-pdf-tools) · [사용법](https://apick.app/dev_guide/html_to_pdf?utm_source=github&utm_medium=awesome&utm_campaign=korean-pdf-tools) |
| [`korean-face-compare`](https://www.npmjs.com/package/korean-face-compare) | 이미지 속 얼굴을 인식하고 두 얼굴의 유사도를 비교하며 모자이크 처리하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-face-compare) · [사용법](https://apick.app/dev_guide/face_similarity?utm_source=github&utm_medium=awesome&utm_campaign=korean-face-compare) |
| [`korean-card-ocr`](https://www.npmjs.com/package/korean-card-ocr) | 결제카드와 사업자 서류 이미지를 판독하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-card-ocr) · [사용법](https://apick.app/dev_guide/payment_card_ocr?utm_source=github&utm_medium=awesome&utm_campaign=korean-card-ocr) |
| [`korean-image-moderation`](https://www.npmjs.com/package/korean-image-moderation) | 이미지의 선정적 콘텐츠 여부를 탐지하고 두 이미지의 유사도를 비교하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-image-moderation) · [사용법](https://apick.app/dev_guide/nsfw_detection?utm_source=github&utm_medium=awesome&utm_campaign=korean-image-moderation) |
| [`korean-form-document`](https://www.npmjs.com/package/korean-form-document) | 각종 서식을 입력값으로 자동 작성하고 AI 로 빈칸을 채우는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-form-document) · [사용법](https://apick.app/dev_guide/form_document?utm_source=github&utm_medium=awesome&utm_campaign=korean-form-document) |

## 부동산·경매

| 패키지 | 설명 | 링크 |
| --- | --- | --- |
| [`korean-real-estate-trade`](https://www.npmjs.com/package/korean-real-estate-trade) | 부동산 매매 실거래가와 전월세 시장을 분석하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-real-estate-trade) · [사용법](https://apick.app/dev_guide/rtms_trade?utm_source=github&utm_medium=awesome&utm_campaign=korean-real-estate-trade) |
| [`korean-public-price`](https://www.npmjs.com/package/korean-public-price) | 공시가격 추이와 상가·오피스텔 기준시가를 조회하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-public-price) · [사용법](https://apick.app/dev_guide/public_price?utm_source=github&utm_medium=awesome&utm_campaign=korean-public-price) |
| [`korean-court-auction`](https://www.npmjs.com/package/korean-court-auction) | 법원 경매 목록 검색, 사건 조회, 물건 사진, 신규·변경 피드를 제공하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-court-auction) · [사용법](https://apick.app/dev_guide/court_auction_search?utm_source=github&utm_medium=awesome&utm_campaign=korean-court-auction) |
| [`korean-address-search`](https://www.npmjs.com/package/korean-address-search) | 키워드로 도로명주소를 검색하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-address-search) · [사용법](https://apick.app/dev_guide/search_juso?utm_source=github&utm_medium=awesome&utm_campaign=korean-address-search) |

## 금융·시세

| 패키지 | 설명 | 링크 |
| --- | --- | --- |
| [`korean-exchange-rate`](https://www.npmjs.com/package/korean-exchange-rate) | 월평균·연평균·일별 환율을 조회하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-exchange-rate) · [사용법](https://apick.app/dev_guide/exchange_rate?utm_source=github&utm_medium=awesome&utm_campaign=korean-exchange-rate) |
| [`korean-interest-rate`](https://www.npmjs.com/package/korean-interest-rate) | 대출금리와 국제 금리를 조회하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-interest-rate) · [사용법](https://apick.app/dev_guide/loan_interest_rate?utm_source=github&utm_medium=awesome&utm_campaign=korean-interest-rate) |
| [`korean-crypto-market`](https://www.npmjs.com/package/korean-crypto-market) | 암호화폐 통합 시세와 김치프리미엄을 조회하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-crypto-market) · [사용법](https://apick.app/dev_guide/crypto_market?utm_source=github&utm_medium=awesome&utm_campaign=korean-crypto-market) |
| [`korean-housing-finance`](https://www.npmjs.com/package/korean-housing-finance) | 주택담보대출, 주택연금 보증잔액, 보증료 미환급금, 대출 진행 단계를 본인 승인으로 받아오는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-housing-finance) · [사용법](https://apick.app/dev_guide/data_housing_bundle?utm_source=github&utm_medium=awesome&utm_campaign=korean-housing-finance) |

## 생활·행정 증명서

| 패키지 | 설명 | 링크 |
| --- | --- | --- |
| [`korean-pension-cert`](https://www.npmjs.com/package/korean-pension-cert) | 연금 가입증명·납부확인서·미납증명을 본인 승인으로 받아오는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-pension-cert) · [사용법](https://apick.app/dev_guide/data_nps_bundle?utm_source=github&utm_medium=awesome&utm_campaign=korean-pension-cert) |
| [`korean-pension-history`](https://www.npmjs.com/package/korean-pension-history) | 연금 가입내역·경력·일시금·수급 내역과 개인회생용 확인서를 본인 승인으로 받아오는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-pension-history) · [사용법](https://apick.app/dev_guide/data_nps_join_history?utm_source=github&utm_medium=awesome&utm_campaign=korean-pension-history) |
| [`korean-insurance-premium-cert`](https://www.npmjs.com/package/korean-insurance-premium-cert) | 건강·연금보험료 납부 현황, 사업장 사회보험료, 건강검진 결과를 본인 승인으로 받아오는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-insurance-premium-cert) · [사용법](https://apick.app/dev_guide/data_nhis_payment_certificate?utm_source=github&utm_medium=awesome&utm_campaign=korean-insurance-premium-cert) |
| [`korean-personal-tax-records`](https://www.npmjs.com/package/korean-personal-tax-records) | 근로소득지급명세서, 금융소득, 신고내역과 신고서 PDF, 소득 통합 조회를 본인 승인으로 받아오는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-personal-tax-records) · [사용법](https://apick.app/dev_guide/data_tax_bundle?utm_source=github&utm_medium=awesome&utm_campaign=korean-personal-tax-records) |
| [`korean-family-cert`](https://www.npmjs.com/package/korean-family-cert) | 기본증명서, 가족관계증명서, 혼인관계증명서를 본인 승인으로 받아오는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-family-cert) · [사용법](https://apick.app/dev_guide/data_family_cert_family?utm_source=github&utm_medium=awesome&utm_campaign=korean-family-cert) |
| [`korean-resident-registration`](https://www.npmjs.com/package/korean-resident-registration) | 주민등록표 등본·초본을 본인 승인으로 받아오는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-resident-registration) · [사용법](https://apick.app/dev_guide/data_resident_registration?utm_source=github&utm_medium=awesome&utm_campaign=korean-resident-registration) |
| [`korean-life-records`](https://www.npmjs.com/package/korean-life-records) | 병적증명, 여권 발급 이력·상태, 출입국 사실증명, 지방세·전기요금 납부 내역을 본인 승인으로 받아오는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-life-records) · [사용법](https://apick.app/dev_guide/data_military_service_cert?utm_source=github&utm_medium=awesome&utm_campaign=korean-life-records) |

## AI·LLM

| 패키지 | 설명 | 링크 |
| --- | --- | --- |
| [`korean-ai-narration`](https://www.npmjs.com/package/korean-ai-narration) | 한국어 글을 자연스러운 내레이션 음성(MP3)과 자막으로 만드는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-ai-narration) · [사용법](https://apick.app/dev_guide/ttsjobs?utm_source=github&utm_medium=awesome&utm_campaign=korean-ai-narration) |
| [`korean-ai-video`](https://www.npmjs.com/package/korean-ai-video) | 글과 이미지로 AI 영상을 만드는 Node.js 라이브러리(Seedance·Veo·Kling) | [GitHub](https://github.com/lead788/korean-ai-video) · [사용법](https://apick.app/dev_guide/seedancejobs?utm_source=github&utm_medium=awesome&utm_campaign=korean-ai-video) |

## 업무 유틸리티

| 패키지 | 설명 | 링크 |
| --- | --- | --- |
| [`korean-phone-validator`](https://www.npmjs.com/package/korean-phone-validator) | 전화번호 유효성과 스팸 신고 여부를 확인하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-phone-validator) · [사용법](https://apick.app/dev_guide/check_phone_valid?utm_source=github&utm_medium=awesome&utm_campaign=korean-phone-validator) |
| [`korean-pccc`](https://www.npmjs.com/package/korean-pccc) | 본인 승인 후 개인통관고유부호를 조회하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-pccc) · [사용법](https://apick.app/dev_guide/req_pccc?utm_source=github&utm_medium=awesome&utm_campaign=korean-pccc) |
| [`korean-parcel-tracking`](https://www.npmjs.com/package/korean-parcel-tracking) | 택배사와 운송장번호로 배송 상태를 조회하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-parcel-tracking) · [사용법](https://apick.app/dev_guide/parcel_tracking?utm_source=github&utm_medium=awesome&utm_campaign=korean-parcel-tracking) |
| [`korean-geocode`](https://www.npmjs.com/package/korean-geocode) | 한국 주소를 좌표로 변환하는 지오코딩 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-geocode) · [사용법](https://apick.app/dev_guide/location?utm_source=github&utm_medium=awesome&utm_campaign=korean-geocode) |
| [`korean-holiday`](https://www.npmjs.com/package/korean-holiday) | 대한민국 공휴일과 특일 정보를 조회하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-holiday) · [사용법](https://apick.app/dev_guide/holiday_info?utm_source=github&utm_medium=awesome&utm_campaign=korean-holiday) |
| [`korean-email-validator`](https://www.npmjs.com/package/korean-email-validator) | 이메일 주소의 유효성과 위험도를 검사하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-email-validator) · [사용법](https://apick.app/dev_guide/check_email_valid?utm_source=github&utm_medium=awesome&utm_campaign=korean-email-validator) |
| [`korean-domain-whois`](https://www.npmjs.com/package/korean-domain-whois) | 도메인 WHOIS, 도메인↔IP 조회와 IP 변경 이력을 제공하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-domain-whois) · [사용법](https://apick.app/dev_guide/whois?utm_source=github&utm_medium=awesome&utm_campaign=korean-domain-whois) |
| [`korean-ip-intel`](https://www.npmjs.com/package/korean-ip-intel) | IP 주소의 평판과 위험 신호를 통합 조회하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-ip-intel) · [사용법](https://apick.app/dev_guide/ip_intel?utm_source=github&utm_medium=awesome&utm_campaign=korean-ip-intel) |
| [`korean-stt`](https://www.npmjs.com/package/korean-stt) | 오디오 파일을 텍스트로 변환하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-stt) · [사용법](https://apick.app/dev_guide/stt?utm_source=github&utm_medium=awesome&utm_campaign=korean-stt) |
| [`korean-text-summary`](https://www.npmjs.com/package/korean-text-summary) | 긴 글을 요약하고 문장을 다듬는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-text-summary) · [사용법](https://apick.app/dev_guide/text_summary?utm_source=github&utm_medium=awesome&utm_campaign=korean-text-summary) |

## 웹·검색

| 패키지 | 설명 | 링크 |
| --- | --- | --- |
| [`korean-url-to-markdown`](https://www.npmjs.com/package/korean-url-to-markdown) | 웹페이지 주소를 마크다운 텍스트로 변환하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-url-to-markdown) · [사용법](https://apick.app/dev_guide/url_to_markdown?utm_source=github&utm_medium=awesome&utm_campaign=korean-url-to-markdown) |
| [`korean-google-search`](https://www.npmjs.com/package/korean-google-search) | 키워드의 구글 검색 결과를 JSON 으로 받는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-google-search) · [사용법](https://apick.app/dev_guide/google_search?utm_source=github&utm_medium=awesome&utm_campaign=korean-google-search) |
| [`korean-url-screenshot`](https://www.npmjs.com/package/korean-url-screenshot) | 웹 페이지의 화면 캡처와 HTML을 가져오는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-url-screenshot) · [사용법](https://apick.app/dev_guide/url_screenshot?utm_source=github&utm_medium=awesome&utm_campaign=korean-url-screenshot) |
| [`korean-youtube-data`](https://www.npmjs.com/package/korean-youtube-data) | 유튜브 영상·채널·검색·댓글·자막·썸네일 정보를 조회하는 Node.js 라이브러리(비공식) | [GitHub](https://github.com/lead788/korean-youtube-data) · [사용법](https://apick.app/dev_guide/youtube_search?utm_source=github&utm_medium=awesome&utm_campaign=korean-youtube-data) |
| [`korean-instagram-profile`](https://www.npmjs.com/package/korean-instagram-profile) | 인스타그램 공개 프로필과 게시물·릴스 정보를 조회하는 Node.js 라이브러리(비공식) | [GitHub](https://github.com/lead788/korean-instagram-profile) · [사용법](https://apick.app/dev_guide/instagram_profile?utm_source=github&utm_medium=awesome&utm_campaign=korean-instagram-profile) |
| [`korean-x-profile`](https://www.npmjs.com/package/korean-x-profile) | X(구 트위터) 공개 프로필과 게시물 정보를 조회하는 Node.js 라이브러리(비공식) | [GitHub](https://github.com/lead788/korean-x-profile) · [사용법](https://apick.app/dev_guide/x_profile?utm_source=github&utm_medium=awesome&utm_campaign=korean-x-profile) |
| [`korean-amazon-product`](https://www.npmjs.com/package/korean-amazon-product) | 아마존 상품의 제목·가격·평점 등 정보를 조회하는 Node.js 라이브러리(비공식) | [GitHub](https://github.com/lead788/korean-amazon-product) · [사용법](https://apick.app/dev_guide/amazon_product?utm_source=github&utm_medium=awesome&utm_campaign=korean-amazon-product) |
| [`korean-google-media-search`](https://www.npmjs.com/package/korean-google-media-search) | 키워드로 이미지·뉴스·쇼핑·지도 장소를 검색하고 검색 순위를 확인하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-google-media-search) · [사용법](https://apick.app/dev_guide/google_image_search?utm_source=github&utm_medium=awesome&utm_campaign=korean-google-media-search) |
| [`korean-reverse-image-search`](https://www.npmjs.com/package/korean-reverse-image-search) | 이미지를 보내 같은 이미지·유사 이미지가 올라온 곳을 찾는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-reverse-image-search) · [사용법](https://apick.app/dev_guide/google_lens_search?utm_source=github&utm_medium=awesome&utm_campaign=korean-reverse-image-search) |
| [`korean-app-reviews`](https://www.npmjs.com/package/korean-app-reviews) | 앱의 사용자 리뷰와 평점을 조회하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-app-reviews) · [사용법](https://apick.app/dev_guide/app_reviews?utm_source=github&utm_medium=awesome&utm_campaign=korean-app-reviews) |

## 한 번에 쓰고 싶다면

- 모든 기능을 한 패키지로: [`apick-api`](https://www.npmjs.com/package/apick-api)
- AI 도구(MCP)로 연결: [`apick-mcp`](https://www.npmjs.com/package/apick-mcp)

각 패키지는 MIT 라이선스입니다.
