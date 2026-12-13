# awesome-korean-api

[![에이픽 API 기능별 라이브러리 모음](https://raw.githubusercontent.com/lead788/awesome-korean-api/main/assets/hero.png)](https://apick.app/?utm_source=github&utm_medium=awesome&utm_campaign=awesome-korean-api)

[![가입부터 첫 호출까지 4단계](https://raw.githubusercontent.com/lead788/awesome-korean-api/main/assets/flow.png)](https://apick.app/?utm_source=github&utm_medium=awesome&utm_campaign=awesome-korean-api)

[![무료 포인트와 무료 체험 안내](https://raw.githubusercontent.com/lead788/awesome-korean-api/main/assets/free-start.png)](https://apick.app/?utm_source=github&utm_medium=awesome&utm_campaign=awesome-korean-api)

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
| [`korean-qualification-verify`](https://www.npmjs.com/package/korean-qualification-verify) | 자격 확인서의 진위를 본인 승인으로 확인하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-qualification-verify) · [사용법](https://apick.app/dev_guide/data_confirm_verify?utm_source=github&utm_medium=awesome&utm_campaign=korean-qualification-verify) |
| [`korean-document-authenticity`](https://www.npmjs.com/package/korean-document-authenticity) | 주민등록등본과 외국인등록증 이미지·PDF의 진위를 확인하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-document-authenticity) · [사용법](https://apick.app/dev_guide/identi_card_image4?utm_source=github&utm_medium=awesome&utm_campaign=korean-document-authenticity) |
| [`korean-ekyc`](https://www.npmjs.com/package/korean-ekyc) | 신분증과 얼굴 촬영으로 비대면 본인확인을 하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-ekyc) · [사용법](https://apick.app/dev_guide/kyc_verify?utm_source=github&utm_medium=awesome&utm_campaign=korean-ekyc) |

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
| [`korean-business-search-pro`](https://www.npmjs.com/package/korean-business-search-pro) | 조건으로 사업자를 찾고, 재무·벤처·입찰 참여 기업과 시장 통계까지 조회하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-business-search-pro) · [사용법](https://apick.app/dev_guide/biz_search_pro?utm_source=github&utm_medium=awesome&utm_campaign=korean-business-search-pro) |
| [`korean-business-leads`](https://www.npmjs.com/package/korean-business-leads) | 마케팅 채널·휴대폰·이메일을 가진 사업자를 조건으로 찾는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-business-leads) · [사용법](https://apick.app/dev_guide/biz_search_marketing?utm_source=github&utm_medium=awesome&utm_campaign=korean-business-leads) |
| [`korean-online-seller-search`](https://www.npmjs.com/package/korean-online-seller-search) | 통신판매업을 하는 온라인 셀러·쇼핑몰 사업자를 조건으로 찾는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-online-seller-search) · [사용법](https://apick.app/dev_guide/biz_search_seller?utm_source=github&utm_medium=awesome&utm_campaign=korean-online-seller-search) |
| [`korean-new-closed-business`](https://www.npmjs.com/package/korean-new-closed-business) | 새로 생긴 사업자·법인과 휴업·폐업으로 바뀐 사업자를 찾는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-new-closed-business) · [사용법](https://apick.app/dev_guide/biz_search_fresh?utm_source=github&utm_medium=awesome&utm_campaign=korean-new-closed-business) |
| [`korean-industry-business-search`](https://www.npmjs.com/package/korean-industry-business-search) | 외식·카페·병원·뷰티·학원·공장·IT·건설·부동산 업종 사업자를 찾는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-industry-business-search) · [사용법](https://apick.app/dev_guide/biz_search_food?utm_source=github&utm_medium=awesome&utm_campaign=korean-industry-business-search) |
| [`korean-business-by-area`](https://www.npmjs.com/package/korean-business-by-area) | 지역, 위치 반경, 근로자 수 기준으로 사업자를 찾는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-business-by-area) · [사용법](https://apick.app/dev_guide/biz_search_region?utm_source=github&utm_medium=awesome&utm_campaign=korean-business-by-area) |
| [`korean-land-analysis`](https://www.npmjs.com/package/korean-land-analysis) | 지번이나 주소로 토지 정보와 필지 입지를 종합 분석하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-land-analysis) · [사용법](https://apick.app/dev_guide/land_info?utm_source=github&utm_medium=awesome&utm_campaign=korean-land-analysis) |
| [`korean-court-auction-docs`](https://www.npmjs.com/package/korean-court-auction-docs) | 법원 경매 물건의 문서를 조회하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-court-auction-docs) · [사용법](https://apick.app/dev_guide/court_auction_docs?utm_source=github&utm_medium=awesome&utm_campaign=korean-court-auction-docs) |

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
| [`korean-passport-ocr`](https://www.npmjs.com/package/korean-passport-ocr) | 여권 이미지에서 이름·번호·생년월일 같은 글자를 추출하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-passport-ocr) · [사용법](https://apick.app/dev_guide/ocr_identi3?utm_source=github&utm_medium=awesome&utm_campaign=korean-passport-ocr) |
| [`korean-foreigner-id-ocr`](https://www.npmjs.com/package/korean-foreigner-id-ocr) | 외국인등록증 이미지에서 글자를 추출하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-foreigner-id-ocr) · [사용법](https://apick.app/dev_guide/ocr_identi5?utm_source=github&utm_medium=awesome&utm_campaign=korean-foreigner-id-ocr) |
| [`korean-resident-register-ocr`](https://www.npmjs.com/package/korean-resident-register-ocr) | 주민등록등본 이미지에서 글자를 추출하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-resident-register-ocr) · [사용법](https://apick.app/dev_guide/ocr_identi4?utm_source=github&utm_medium=awesome&utm_campaign=korean-resident-register-ocr) |
| [`korean-excel-converter`](https://www.npmjs.com/package/korean-excel-converter) | JSON 데이터를 엑셀 파일로, base64 문자열을 이미지 파일로 바꾸는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-excel-converter) · [사용법](https://apick.app/dev_guide/json_to_excel?utm_source=github&utm_medium=awesome&utm_campaign=korean-excel-converter) |
| [`korean-video-tools`](https://www.npmjs.com/package/korean-video-tools) | 동영상에서 MP3와 미리보기 이미지를 뽑고 글에서 워드클라우드를 만드는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-video-tools) · [사용법](https://apick.app/dev_guide/video_to_mp3?utm_source=github&utm_medium=awesome&utm_campaign=korean-video-tools) |
| [`korean-watermark`](https://www.npmjs.com/package/korean-watermark) | 눈에 보이는 워터마크와 보이지 않는 워터마크를 이미지·PDF에 넣고 확인하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-watermark) · [사용법](https://apick.app/dev_guide/set_watermark?utm_source=github&utm_medium=awesome&utm_campaign=korean-watermark) |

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
| [`korean-registry-watch`](https://www.npmjs.com/package/korean-registry-watch) | 부동산 고유번호나 법인 번호를 등록해 두면 등기 변동을 자동으로 확인하고 알려 주는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-registry-watch) · [사용법](https://apick.app/dev_guide/registry_watch?utm_source=github&utm_medium=awesome&utm_campaign=korean-registry-watch) |
| [`korean-realestate-report`](https://www.npmjs.com/package/korean-realestate-report) | 지번 정보로 토지·건물 대장 정보와 도면을 모은 부동산종합보고서(PDF)를 만드는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-realestate-report) · [사용법](https://apick.app/dev_guide/realestate_report?utm_source=github&utm_medium=awesome&utm_campaign=korean-realestate-report) |
| [`korean-building-register-issue`](https://www.npmjs.com/package/korean-building-register-issue) | 본인 승인으로 건축물대장 초본을 발급받는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-building-register-issue) · [사용법](https://apick.app/dev_guide/data_building_register_cho?utm_source=github&utm_medium=awesome&utm_campaign=korean-building-register-issue) |
| [`korean-family-certificates`](https://www.npmjs.com/package/korean-family-certificates) | 기본·가족관계·혼인관계·입양관계 증명서를 본인 승인으로 조회하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-family-certificates) · [사용법](https://apick.app/dev_guide/data_family_cert_family_detail?utm_source=github&utm_medium=awesome&utm_campaign=korean-family-certificates) |
| [`korean-pension-certificates`](https://www.npmjs.com/package/korean-pension-certificates) | 연금 증명서 통합 발급과 개인회생용 연금 증빙, 연금보험료 소득세액 공제확인서를 본인 승인으로 받는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-pension-certificates) · [사용법](https://apick.app/dev_guide/data_nps_cert_bundle?utm_source=github&utm_medium=awesome&utm_campaign=korean-pension-certificates) |
| [`korean-tax-invoice-partners`](https://www.npmjs.com/package/korean-tax-invoice-partners) | 사업자의 전자세금계산서 거래처 목록과 품목 목록을 본인 승인으로 불러오는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-tax-invoice-partners) · [사용법](https://apick.app/dev_guide/data_etax_client_list?utm_source=github&utm_medium=awesome&utm_campaign=korean-tax-invoice-partners) |

## AI·LLM

| 패키지 | 설명 | 링크 |
| --- | --- | --- |
| [`korean-ai-narration`](https://www.npmjs.com/package/korean-ai-narration) | 한국어 글을 자연스러운 내레이션 음성(MP3)과 자막으로 만드는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-ai-narration) · [사용법](https://apick.app/dev_guide/ttsjobs?utm_source=github&utm_medium=awesome&utm_campaign=korean-ai-narration) |
| [`korean-ai-video`](https://www.npmjs.com/package/korean-ai-video) | 글과 이미지로 AI 영상을 만드는 Node.js 라이브러리(Seedance·Veo·Kling) | [GitHub](https://github.com/lead788/korean-ai-video) · [사용법](https://apick.app/dev_guide/seedancejobs?utm_source=github&utm_medium=awesome&utm_campaign=korean-ai-video) |
| [`korean-llm-chat`](https://www.npmjs.com/package/korean-llm-chat) | 여러 LLM 모델 목록을 조회하고 대화를 호출하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-llm-chat) · [사용법](https://apick.app/dev_guide/llm_chat?utm_source=github&utm_medium=awesome&utm_campaign=korean-llm-chat) |
| [`korean-chat-session`](https://www.npmjs.com/package/korean-chat-session) | 대화 맥락을 서버에 저장하며 이어가는 LLM 대화 세션을 관리하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-chat-session) · [사용법](https://apick.app/dev_guide/llm_sessions?utm_source=github&utm_medium=awesome&utm_campaign=korean-chat-session) |
| [`korean-text-normalize`](https://www.npmjs.com/package/korean-text-normalize) | 숫자·단위·영문이 섞인 글을 읽는 소리 그대로의 한글 표기로 바꾸는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-text-normalize) · [사용법](https://apick.app/dev_guide/text_pronunciation?utm_source=github&utm_medium=awesome&utm_campaign=korean-text-normalize) |
| [`korean-image-ai`](https://www.npmjs.com/package/korean-image-ai) | 글 설명으로 이미지를 만드는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-image-ai) · [사용법](https://apick.app/dev_guide/ai_image_generation?utm_source=github&utm_medium=awesome&utm_campaign=korean-image-ai) |
| [`korean-voice-change`](https://www.npmjs.com/package/korean-voice-change) | 음성 파일의 목소리를 바꾸는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-voice-change) · [사용법](https://apick.app/dev_guide/voice_change?utm_source=github&utm_medium=awesome&utm_campaign=korean-voice-change) |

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
| [`korean-address-tools`](https://www.npmjs.com/package/korean-address-tools) | 주소를 표준 형태로 바꾸고 검색·자동완성·동일성 판정·품질 진단까지 하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-address-tools) · [사용법](https://apick.app/dev_guide/geo_standardize?utm_source=github&utm_medium=awesome&utm_campaign=korean-address-tools) |
| [`korean-geocode-batch`](https://www.npmjs.com/package/korean-geocode-batch) | 주소를 좌표로 대량 변환하고 좌표를 주소로 되돌리며 장소를 거리순으로 찾는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-geocode-batch) · [사용법](https://apick.app/dev_guide/geo_batch_geocode?utm_source=github&utm_medium=awesome&utm_campaign=korean-geocode-batch) |
| [`korean-geo-measure`](https://www.npmjs.com/package/korean-geo-measure) | 좌표 간 거리·면적을 재고 GeoJSON을 분석하며 행정구역 경계와 면적을 구하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-geo-measure) · [사용법](https://apick.app/dev_guide/geo_measure?utm_source=github&utm_medium=awesome&utm_campaign=korean-geo-measure) |
| [`korean-location-score`](https://www.npmjs.com/package/korean-location-score) | 주소 주변의 생활시설을 분석하고 입지 종합 점수를 매기는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-location-score) · [사용법](https://apick.app/dev_guide/geo_site_score?utm_source=github&utm_medium=awesome&utm_campaign=korean-location-score) |
| [`korean-parcel-auto-tracking`](https://www.npmjs.com/package/korean-parcel-auto-tracking) | 운송장 번호만으로 운송사를 자동으로 찾아 배송 상태를 조회하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-parcel-auto-tracking) · [사용법](https://apick.app/dev_guide/parcel_tracking_auto?utm_source=github&utm_medium=awesome&utm_campaign=korean-parcel-auto-tracking) |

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
| [`korean-linkedin-company`](https://www.npmjs.com/package/korean-linkedin-company) | 링크드인 회사 정보와 채용공고를 조회하는 Node.js 라이브러리(링크드인과 제휴 관계 아님) | [GitHub](https://github.com/lead788/korean-linkedin-company) · [사용법](https://apick.app/dev_guide/linkedin_company?utm_source=github&utm_medium=awesome&utm_campaign=korean-linkedin-company) |
| [`korean-web-reader`](https://www.npmjs.com/package/korean-web-reader) | 한국어 사이트(EUC-KR·CP949)와 자바스크립트 페이지를 Markdown·텍스트·링크·메타·PDF 글로 바꾸는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-web-reader) · [사용법](https://apick.app/dev_guide/web_reader?utm_source=github&utm_medium=awesome&utm_campaign=korean-web-reader) |
| [`korean-web-search`](https://www.npmjs.com/package/korean-web-search) | 네이버·다음·구글을 한 번에 검색하고 사이트 안 검색까지 하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-web-search) · [사용법](https://apick.app/dev_guide/web_search?utm_source=github&utm_medium=awesome&utm_campaign=korean-web-search) |
| [`korean-web-crawl`](https://www.npmjs.com/package/korean-web-crawl) | robots.txt·sitemap 을 따라 URL 지도를 만들고, 사이트를 크롤하거나 최대 50개 URL 을 배치로 긁는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-web-crawl) · [사용법](https://apick.app/dev_guide/web_map?utm_source=github&utm_medium=awesome&utm_campaign=korean-web-crawl) |
| [`korean-web-extract`](https://www.npmjs.com/package/korean-web-extract) | CSS 선택자나 자연어로 원하는 값만 뽑고, 페이지 변경과 상품 가격 변동을 비교하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-web-extract) · [사용법](https://apick.app/dev_guide/web_extract?utm_source=github&utm_medium=awesome&utm_campaign=korean-web-extract) |
| [`korean-web-feeds`](https://www.npmjs.com/package/korean-web-feeds) | 정부 지원사업, 국내 채용공고·채용 신호, 기업·부동산 뉴스를 한 키로 모으는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-web-feeds) · [사용법](https://apick.app/dev_guide/subsidy_program?utm_source=github&utm_medium=awesome&utm_campaign=korean-web-feeds) |

## 에이픽이 지원하는 전체 상품 (399개)

에이픽의 모든 상품은 **같은 인증키 하나**로 쓸 수 있습니다. 상품마다 이용 방법은 세 가지입니다.

| 이용 방법 | 안내 |
| --- | --- |
| 기능별 패키지 | 아래 표의 "기능별 패키지"에 있는 상품은 `npm install <패키지>` 로 설치해 바로 씁니다. 저장소는 `https://github.com/lead788/<패키지>` 입니다. |
| 통합 SDK [`apick-api`](https://www.npmjs.com/package/apick-api) · AI 도구 [`apick-mcp`](https://www.npmjs.com/package/apick-mcp) | 별도 패키지가 없는 상품을 포함해 **모든 상품**을 쓸 수 있습니다. 코드에서는 `apick-api`, Claude·Cursor 같은 AI 에이전트에서는 `apick-mcp` 를 쓰세요. |
| REST API | 어떤 언어에서든 HTTP 로 **모든 상품**을 호출합니다. [REST 연동 가이드](https://apick.app/dev_guide/start?utm_source=github&utm_medium=awesome&utm_campaign=awesome-korean-api)와 [전체 상품 목록](https://apick.app/all_products_list?utm_source=github&utm_medium=awesome&utm_campaign=awesome-korean-api)에서 입력값과 응답을 확인하세요. |

기능별 패키지 118종을 한곳에 모은 목록은 [awesome-korean-api](https://github.com/lead788/awesome-korean-api) 에서도 볼 수 있습니다. 패키지가 없는 상품도 `apick-api`·`apick-mcp`·REST API 로 같은 요금에 쓸 수 있습니다.

### 계좌·본인 확인 (26개)

| 분류 | 기능별 패키지 (npm·GitHub) | 패키지 없이 `apick-api`·`apick-mcp`·REST API 로 쓰는 상품 |
| --- | --- | --- |
| 진위 확인 | [`korean-tax-verify`](https://www.npmjs.com/package/korean-tax-verify) — 전자세금계산서 발급사실 확인<br>[`korean-id-verify`](https://www.npmjs.com/package/korean-id-verify) — (텍스트) 주민등록증 진위 확인, (텍스트) 운전면허증 진위 확인, (텍스트) 여권 진위 확인, (텍스트) 주민등록등본 진위 확인, (텍스트) 외국인등록증 진위 확인<br>[`korean-id-image-verify`](https://www.npmjs.com/package/korean-id-image-verify) — (이미지·PDF) 주민등록증 진위 확인, (이미지·PDF) 운전면허증 진위 확인, (이미지·PDF) 여권 진위 확인<br>[`korean-document-authenticity`](https://www.npmjs.com/package/korean-document-authenticity) — (이미지·PDF) 주민등록등본 진위 확인, (이미지·PDF) 외국인등록증 진위 확인<br>[`korean-name-rrn-verify`](https://www.npmjs.com/package/korean-name-rrn-verify) — 성명/주민등록번호 실명확인 | - |
| 금융 | [`korean-transfer-1won`](https://www.npmjs.com/package/korean-transfer-1won) — 1원 인증<br>[`korean-interest-rate`](https://www.npmjs.com/package/korean-interest-rate) — 대출금리 조회, 국제금리 조회<br>[`korean-account-holder`](https://www.npmjs.com/package/korean-account-holder) — 계좌 예금주 실명 조회, 은행코드 조회 | - |
| 정보 조회 | [`korean-pccc`](https://www.npmjs.com/package/korean-pccc) — 개인통관고유부호, 개인통관고유부호 조회 | - |
| 유효성 검사 | [`korean-email-validator`](https://www.npmjs.com/package/korean-email-validator) — 이메일 유효성 검사, 이메일 위험도 일괄 검사<br>[`korean-phone-validator`](https://www.npmjs.com/package/korean-phone-validator) — 전화번호 유효성 검사, 스팸/광고/범죄 전화번호 조회 | - |
| 자격·진위확인 | [`korean-qualification-verify`](https://www.npmjs.com/package/korean-qualification-verify) — 자격 확인서 진위확인 조회 | - |
| 개인 검증·채용 | [`korean-verification-packages`](https://www.npmjs.com/package/korean-verification-packages) — 운전직 채용 패키지 조회, 경력 검증 패키지 조회 | - |

### 사업자·기업·입찰 (70개)

| 분류 | 기능별 패키지 (npm·GitHub) | 패키지 없이 `apick-api`·`apick-mcp`·REST API 로 쓰는 상품 |
| --- | --- | --- |
| 입찰·조달 | [`korean-bid-notice`](https://www.npmjs.com/package/korean-bid-notice) — 입찰 기회 분석, 낙찰 경쟁 분석<br>[`korean-debarred-company`](https://www.npmjs.com/package/korean-debarred-company) — 부정당제재 업체 조회 | - |
| 리스크·컴플라이언스 | - | AML 제재명단 조회 |
| 기업·공시 | [`korean-corp-disclosure`](https://www.npmjs.com/package/korean-corp-disclosure) — 공시 이벤트 분석, 기업 스냅샷, 재무 건전성 분석<br>[`korean-corp-finance`](https://www.npmjs.com/package/korean-corp-finance) — 기업 재무정보 | - |
| 부동산 | [`korean-real-estate-trade`](https://www.npmjs.com/package/korean-real-estate-trade) — 매매 시장 분석, 전월세 시장 분석<br>[`korean-public-price`](https://www.npmjs.com/package/korean-public-price) — 공시가격 추이 분석, 상가·오피스텔 기준시가<br>[`korean-land-analysis`](https://www.npmjs.com/package/korean-land-analysis) — 토지 종합 분석, 주소·필지 입지 분석<br>[`korean-building-register`](https://www.npmjs.com/package/korean-building-register) — 건축물대장 조회, 건축물대장 등본 발급 접수<br>[`korean-tax-verify`](https://www.npmjs.com/package/korean-tax-verify) — 등기·증명서 발급확인, 국세 증명서 원본 확인<br>[`korean-court-auction`](https://www.npmjs.com/package/korean-court-auction) — 법원 경매 사건 조회, 법원 경매 목록 검색, 법원 경매 물건 사진, 법원 경매 신규·변경 피드<br>[`korean-court-auction-docs`](https://www.npmjs.com/package/korean-court-auction-docs) — 법원 경매 문서<br>[`korean-building-register-issue`](https://www.npmjs.com/package/korean-building-register-issue) — 건축물대장 초본 발급 접수<br>[`korean-land-register`](https://www.npmjs.com/package/korean-land-register) — 토지(임야)대장 등본 발급 접수<br>[`korean-realestate-registry`](https://www.npmjs.com/package/korean-realestate-registry) — 부동산 등기 검색, 부동산 등기 열람·발급<br>[`korean-corp-registry`](https://www.npmjs.com/package/korean-corp-registry) — 법인 등기 검색, 법인 등기 열람·발급<br>[`korean-registry-watch`](https://www.npmjs.com/package/korean-registry-watch) — 등기 변동 모니터링<br>[`korean-realestate-report`](https://www.npmjs.com/package/korean-realestate-report) — 부동산종합보고서 | 등기신청사건 처리현황 1회 조회 |
| 정보 조회 | [`korean-real-estate-trade`](https://www.npmjs.com/package/korean-real-estate-trade) — 부동산 실거래가 조회 | - |
| 사업자 | [`korean-biz-detail`](https://www.npmjs.com/package/korean-biz-detail) — 사업자 정보 조회<br>[`korean-biz-search`](https://www.npmjs.com/package/korean-biz-search) — 사업자 통합 검색<br>[`korean-business-search-pro`](https://www.npmjs.com/package/korean-business-search-pro) — 사업자 통합 검색 Pro, 기업 재무·상장사 검색, 벤처기업·투자유치 기업 검색, 공공 입찰 참여 기업 검색, 사업자 통계·시장 분석 API<br>[`korean-business-leads`](https://www.npmjs.com/package/korean-business-leads) — 마케팅 채널 사업자 검색, 휴대폰 번호 보유 사업자 검색, 이메일 보유 사업자 검색<br>[`korean-online-seller-search`](https://www.npmjs.com/package/korean-online-seller-search) — 온라인 셀러·쇼핑몰 사업자 검색<br>[`korean-new-closed-business`](https://www.npmjs.com/package/korean-new-closed-business) — 신설 사업자·법인 검색, 휴·폐업 변동 사업자 검색<br>[`korean-industry-business-search`](https://www.npmjs.com/package/korean-industry-business-search) — 외식·요식업 사업자 검색, 카페·디저트 사업자 검색, 병원·약국·의료기관 검색, 뷰티·미용·헬스 사업자 검색, 교육·학원·교습소 검색, 전국 등록공장·제조업 검색, IT·소프트웨어·스타트업 검색, 건설·건축·인테리어 사업자 검색, 부동산·공인중개사 검색<br>[`korean-business-by-area`](https://www.npmjs.com/package/korean-business-by-area) — 지역별 사업자 검색, 위치 반경 기반 사업자 검색, 근로자수·기업 규모별 검색<br>[`korean-venture-check`](https://www.npmjs.com/package/korean-venture-check) — 벤처기업 정보조회<br>[`korean-ecommerce-registration`](https://www.npmjs.com/package/korean-ecommerce-registration) — 통신판매업 신고 조회 | B2B 영업 리드 패키지 API · 기업 종합 분석 패키지 API · 상권·지역 분석 패키지 API |
| 라이선스 정보 | - | 라이선스 정보 조회 |
| 기업·B2B | [`korean-verification-packages`](https://www.npmjs.com/package/korean-verification-packages) — 폐업 정리 패키지 조회 | - |
| B2B 리드 | [`korean-web-feeds`](https://www.npmjs.com/package/korean-web-feeds) — 채용공고 검색, 채용 증가 신호, 정부 지원사업 공고, 기업 뉴스 조회 | - |
| 부동산·자동차 | [`korean-web-feeds`](https://www.npmjs.com/package/korean-web-feeds) — 지역 부동산 뉴스 | - |

### 차량 (17개)

| 분류 | 기능별 패키지 (npm·GitHub) | 패키지 없이 `apick-api`·`apick-mcp`·REST API 로 쓰는 상품 |
| --- | --- | --- |
| 자동차 | [`korean-car-flooding-check`](https://www.npmjs.com/package/korean-car-flooding-check) — 차량 침수차 여부 조회, 차량 폐차사고처리 여부 조회<br>[`korean-vehicle-data`](https://www.npmjs.com/package/korean-vehicle-data) — 차종별 차량정보 조회, 차량목록 조회, 배출가스 인증정보 조회, 차량 부품정보 조회, 차량 부품 품번 조회<br>[`korean-vehicle-history`](https://www.npmjs.com/package/korean-vehicle-history) — 자동차등록원부 발급 접수, 차량 통합이력 조회<br>[`korean-driver-license-check`](https://www.npmjs.com/package/korean-driver-license-check) — 운전경력증명서 조회, 대여 자격 확인 패키지 조회, 교통사고 처리 패키지 조회<br>[`korean-vehicle-recall`](https://www.npmjs.com/package/korean-vehicle-recall) — 자동차 리콜 여부<br>[`korean-hipass-unpaid`](https://www.npmjs.com/package/korean-hipass-unpaid) — 하이패스 미납 여부<br>[`korean-vehicle-tax-calc`](https://www.npmjs.com/package/korean-vehicle-tax-calc) — 자동차세 계산 | 운전면허 벌점 조회 · 무인단속내역 조회 |

### 문서·서식·변환 (63개)

| 분류 | 기능별 패키지 (npm·GitHub) | 패키지 없이 `apick-api`·`apick-mcp`·REST API 로 쓰는 상품 |
| --- | --- | --- |
| 진위 확인 | [`korean-id-masking`](https://www.npmjs.com/package/korean-id-masking) — 개인정보 마스킹(주민등록번호), 외국인등록증 개인정보 마스킹, 여권 개인정보 마스킹, 주민등록증 개인정보 마스킹, 운전면허증 개인정보 마스킹 | - |
| OCR | [`korean-ocr`](https://www.npmjs.com/package/korean-ocr) — 이미지 텍스트 추출(OCR)<br>[`korean-card-ocr`](https://www.npmjs.com/package/korean-card-ocr) — 사업자 서류 판독(OCR), 결제카드 판독(OCR)<br>[`korean-id-ocr`](https://www.npmjs.com/package/korean-id-ocr) — 주민등록증 텍스트 추출(OCR), 운전면허증 텍스트 추출(OCR)<br>[`korean-passport-ocr`](https://www.npmjs.com/package/korean-passport-ocr) — 여권 텍스트 추출(OCR)<br>[`korean-resident-register-ocr`](https://www.npmjs.com/package/korean-resident-register-ocr) — 주민등록등본 텍스트 추출(OCR)<br>[`korean-foreigner-id-ocr`](https://www.npmjs.com/package/korean-foreigner-id-ocr) — 외국인등록증 텍스트 추출(OCR) | - |
| 파일 변환 | [`korean-face-compare`](https://www.npmjs.com/package/korean-face-compare) — 얼굴 모자이크 처리<br>[`korean-pdf-tools`](https://www.npmjs.com/package/korean-pdf-tools) — PDF 파일 DOCX 변환, PDF 파일 이미지 변환, PDF 파일 합치기, HTML PDF 변환, DOCX 파일을 PDF 파일로 변환<br>[`korean-excel-converter`](https://www.npmjs.com/package/korean-excel-converter) — JSON 데이터 EXCEL 파일 변환, base64 이미지 변환 | - |
| 파일 추출 | [`korean-image-moderation`](https://www.npmjs.com/package/korean-image-moderation) — 선정적인 컨텐츠(NSFW) 탐지, 이미지 유사도 비교<br>[`korean-video-tools`](https://www.npmjs.com/package/korean-video-tools) — 동영상 MP3 추출, 동영상 미리보기 이미지 추출, 워드클라우드 생성 | - |
| 워터마크 | [`korean-watermark`](https://www.npmjs.com/package/korean-watermark) — 비가시성 워터마크 삽입, 비가시성 워터마크 조회, PDF 워터마크 삽입, Image 워터마크 삽입 | - |
| 물체 인식 AI | [`korean-face-compare`](https://www.npmjs.com/package/korean-face-compare) — 이미지 얼굴 인식, 얼굴 유사도 비교<br>[`korean-ekyc`](https://www.npmjs.com/package/korean-ekyc) — eKYC 본인확인 | eKYC 촬영 세션 · eKYC 촬영 서명 |
| 문서 | [`korean-form-document`](https://www.npmjs.com/package/korean-form-document) — 서식 자동작성, 서식 AI 채우기 | 문서 만들기 · 내 문서 목록 · 내 문서 열기 · 문서 수정 · 문서 삭제 · AI 문서 작성 · 문서 다운로드 견적 · 문서 DOCX 다운로드 · 문서 AI 이용 기준 · 서식·판본 불러오기 · 핵심 문서 작성 기준 · 문서 작성 보조 · 문서 검토 · 문서 첨부 목록 · 문서 첨부 추가 · 문서 첨부 삭제 · 문서·첨부 ZIP 다운로드 · 문서 PDF 다운로드 · 문서 작성 단계 견적 · 대화 문서 작성 시작 · 문서 작성 상태 · 문서 작성 추가 답변 · 문서 초안 저장 · 문서 작성 취소 · 문서 자료·규칙 검증 · 문서 완성본 확정 |

### 생활·행정·세금·보험 증명서 (110개)

| 분류 | 기능별 패키지 (npm·GitHub) | 패키지 없이 `apick-api`·`apick-mcp`·REST API 로 쓰는 상품 |
| --- | --- | --- |
| 금융 | [`korean-crypto-market`](https://www.npmjs.com/package/korean-crypto-market) — 암호화폐 통합 시세·김치프리미엄<br>[`korean-exchange-rate`](https://www.npmjs.com/package/korean-exchange-rate) — 환율 조회(월평균·연평균·일별) | - |
| 사회보험 | [`korean-employment-cert`](https://www.npmjs.com/package/korean-employment-cert) — 재직·보험료 확인 조회<br>[`korean-pension-history`](https://www.npmjs.com/package/korean-pension-history) — 국민연금 가입내역 조회, 국민연금 경력 이력 조회, 국민연금 연금산정용 가입내역 확인서 조회, 국민연금 일시금 지급내역 조회, 국민연금 개인회생 신청용 확인서 조회, 국민연금 연금소득 원천징수영수증 조회, 국민연금 수급증명서 재 조회<br>[`korean-pension-cert`](https://www.npmjs.com/package/korean-pension-cert) — 국민연금 소득공제용 납부확인서 조회, 국민연금 가입자 가입증명 조회, 국민연금 가입자증명서 조회, 국민연금보험료 납부확인서 조회, 국민연금보험료 미납증명 조회, 국민연금 통합 조회<br>[`korean-insurance-premium-cert`](https://www.npmjs.com/package/korean-insurance-premium-cert) — 국가 건강검진 결과 조회, 사업장 4대 사회보험료 조회, 건강·연금보험료 납부 현황 조회<br>[`korean-pension-certificates`](https://www.npmjs.com/package/korean-pension-certificates) — 국민연금 증명서 통합 조회, 개인회생 국민연금 증빙 통합 조회 | - |
| 국세 | [`korean-personal-tax-records`](https://www.npmjs.com/package/korean-personal-tax-records) — 금융소득(이자·배당) 조회, 근로소득지급명세서 조회, 소득자료 확인 조회, 국세 신고내역 조회, 지급명세서 제출내역 조회, 국세 신고서 원본 PDF 조회, 소득 통합 조회, 국세 신고·납부 통합 조회<br>[`korean-cash-receipt`](https://www.npmjs.com/package/korean-cash-receipt) — 현금영수증 소득공제 내역 조회, 현금영수증 조회, 현금영수증 취소 조회, 현금영수증 정정 조회, 현금영수증 발급내역 조회<br>[`korean-income-cert`](https://www.npmjs.com/package/korean-income-cert) — 일용·간이·용역 소득내역 조회<br>[`korean-tax-cert`](https://www.npmjs.com/package/korean-tax-cert) — 국세 납부·환급·체납 조회<br>[`korean-business-sales-purchase`](https://www.npmjs.com/package/korean-business-sales-purchase) — 가맹점 매출내역 누계 조회, 사업자 매입내역 누계 조회, 소비자 사용내역 누계 조회, 사업자 매출 조회, 사업자 매입 조회, 사업자 증빙서류 통합 조회<br>[`korean-tax-clearance-cert`](https://www.npmjs.com/package/korean-tax-clearance-cert) — 소득금액증명 조회, 부가가치세 과세표준증명 조회, 표준재무제표증명 조회, 납부내역증명(납세사실증명) 조회, 납세증명서 조회, 폐업사실증명 조회<br>[`korean-pension-certificates`](https://www.npmjs.com/package/korean-pension-certificates) — 연금보험료등 소득세액 공제확인서 조회<br>[`korean-biz-registration-cert`](https://www.npmjs.com/package/korean-biz-registration-cert) — 사업자등록증명 조회<br>[`korean-etax-invoice`](https://www.npmjs.com/package/korean-etax-invoice) — 전자세금계산서 매출내역 조회, 전자세금계산서 매입내역 조회, 전자세금계산서 매출 합계표 조회, 전자세금계산서 매입 합계표 조회, 전자세금계산서 매입·매출 통계 조회, 전자세금계산서 조회, 수정세금계산서 조회, 전자세금계산서 전송 상태 조회<br>[`korean-tax-invoice-partners`](https://www.npmjs.com/package/korean-tax-invoice-partners) — 전자세금계산서 거래처 목록 조회, 전자세금계산서 내품목 목록 조회 | 소득 증빙서류 통합 조회 · 개인 국세 통합 조회 · 사업자 국세 통합 조회 |
| 증명서 | [`korean-family-cert`](https://www.npmjs.com/package/korean-family-cert) — 기본증명서 조회, 가족관계증명서 조회, 혼인관계증명서 조회, 가족관계 증명서 통합 조회<br>[`korean-family-certificates`](https://www.npmjs.com/package/korean-family-certificates) — 기본증명서(상세) 조회, 가족관계증명서(상세) 조회, 혼인관계증명서(상세) 조회, 입양관계증명서 조회, 입양관계증명서(상세) 조회, 친양자입양관계증명서 조회, 친양자입양관계증명서(상세) 조회<br>[`korean-insurance-premium-cert`](https://www.npmjs.com/package/korean-insurance-premium-cert) — 건강보험료 납부확인서 조회, 건강보험 증명 통합 조회 | 건강보험료 미납내역서 조회 |
| 운전면허·범칙금 | [`korean-driver-license-check`](https://www.npmjs.com/package/korean-driver-license-check) — 운전면허 조회, 기납 과태료·범칙금 조회, 7년 무사고 조회, 운전·차량 행정 통합 조회 | 운전면허 보유·상태 조회 · 운전면허 정지기간 조회 · 운전면허 결격기간 조회 · 국제운전면허 발급 조회 · 교통 미납과태료 조회 · 교통 기납과태료 조회 · 교통 미납범칙금 조회 · 교통 기납범칙금 조회 · 교통법규 위반 사실확인 요청 조회 · 교통사고 사실확인원 대상 조회 · 교통민원 통합 조회 |
| 지방세 | [`korean-life-records`](https://www.npmjs.com/package/korean-life-records) — 지방세 납부·환급 조회 | - |
| 주택금융 | [`korean-housing-finance`](https://www.npmjs.com/package/korean-housing-finance) — 주택담보대출 조회, 주택자금대출 보증료 미환급금 조회, 주택연금 보증잔액 조회, 주택금융 대출진행단계 조회, 모기지론 신청결과 조회, 주택금융 통합 조회 | - |
| 행정·과태료 | [`korean-life-records`](https://www.npmjs.com/package/korean-life-records) — 주정차 과태료 납부 대상 확인 조회, 국가기술자격증 진위확인 조회<br>[`korean-resident-registration`](https://www.npmjs.com/package/korean-resident-registration) — 주민등록표등본 조회, 주민등록표초본 조회 | - |
| 전력요금 | [`korean-life-records`](https://www.npmjs.com/package/korean-life-records) — 전기요금 납부내역 조회 | - |
| 세금 | [`korean-tax-clearance-cert`](https://www.npmjs.com/package/korean-tax-clearance-cert) — 지방세 납세증명서 조회 | - |
| 출입국 | [`korean-life-records`](https://www.npmjs.com/package/korean-life-records) — 출입국에 관한 사실증명 조회 | - |
| 민원서류 | - | 민원서류 통합 조회 |
| 금융·대출·보험·세무 | [`korean-verification-packages`](https://www.npmjs.com/package/korean-verification-packages) — 연말정산·종소세 패키지 조회, 개인회생·파산 신청 패키지 조회, 사업자 대출·정책자금 패키지 조회 | - |

### AI·LLM·생성 (19개)

| 분류 | 기능별 패키지 (npm·GitHub) | 패키지 없이 `apick-api`·`apick-mcp`·REST API 로 쓰는 상품 |
| --- | --- | --- |
| 파일 변환 | [`korean-stt`](https://www.npmjs.com/package/korean-stt) — 오디오 텍스트 변환(STT)<br>[`korean-voice-change`](https://www.npmjs.com/package/korean-voice-change) — 음성 변조 | - |
| AI | [`korean-llm-chat`](https://www.npmjs.com/package/korean-llm-chat) — LLM 모델 카탈로그·가격·컨텍스트, LLM 채팅 API 레퍼런스<br>[`korean-chat-session`](https://www.npmjs.com/package/korean-chat-session) — LLM 대화 세션 관리 API<br>[`korean-text-summary`](https://www.npmjs.com/package/korean-text-summary) — 텍스트 요약 AI, 텍스트 다듬기 AI<br>[`korean-text-normalize`](https://www.npmjs.com/package/korean-text-normalize) — 한글 표기 정규화 AI | LLM 단발 호출 가이드 · LLM 멀티챗 가이드 · LLM 챗봇 구축 가이드 · AI 에이전트(비서) 구축 가이드 · DeepSeek Flash·Pro 대화 API |
| AI•LLM | [`korean-ai-narration`](https://www.npmjs.com/package/korean-ai-narration) — 한국어 AI 내레이션 TTS<br>[`korean-image-ai`](https://www.npmjs.com/package/korean-image-ai) — 에이픽 이미지 AI<br>[`korean-ai-video`](https://www.npmjs.com/package/korean-ai-video) — Seedance 영상 생성 AI, Veo 영상 생성 AI, Kling 영상 생성 AI | Gemini Omni 영상 생성 AI |

### 업무 유틸리티 (50개)

| 분류 | 기능별 패키지 (npm·GitHub) | 패키지 없이 `apick-api`·`apick-mcp`·REST API 로 쓰는 상품 |
| --- | --- | --- |
| 배송 | [`korean-parcel-tracking`](https://www.npmjs.com/package/korean-parcel-tracking) — 택배 배송조회<br>[`korean-parcel-auto-tracking`](https://www.npmjs.com/package/korean-parcel-auto-tracking) — 택배 배송조회(자동) | - |
| 도메인·IP 정보 조회 | [`korean-domain-whois`](https://www.npmjs.com/package/korean-domain-whois) — 도메인으로 IP 조회, IP로 도메인 조회, IP 변경 이력 조회, WHOIS 조회<br>[`korean-geocode`](https://www.npmjs.com/package/korean-geocode) — 도메인/IP 위치 조회<br>[`korean-ip-intel`](https://www.npmjs.com/package/korean-ip-intel) — IP 평판 통합 조회 | - |
| 사이트 정보 | [`korean-url-screenshot`](https://www.npmjs.com/package/korean-url-screenshot) — URL HTML 추출, URL 화면캡처<br>[`korean-url-to-markdown`](https://www.npmjs.com/package/korean-url-to-markdown) — URL을 Markdown·JSON으로 변환<br>[`korean-web-reader`](https://www.npmjs.com/package/korean-web-reader) — 웹페이지 본문 추출(Markdown·JSON), URL 리더(Jina 호환), 페이지 링크 추출, 페이지 메타데이터, PDF 텍스트 추출<br>[`korean-web-crawl`](https://www.npmjs.com/package/korean-web-crawl) — 사이트 URL 지도, 사이트맵 URL 목록, 사이트 전체 페이지 탐색(비동기), 여러 URL 한 번에(비동기)<br>[`korean-web-extract`](https://www.npmjs.com/package/korean-web-extract) — 페이지 변경 감지, 구조화 데이터 추출<br>[`korean-web-search`](https://www.npmjs.com/package/korean-web-search) — 사이트 내 검색, 한국형 웹 검색 | 웹페이지 캡처+텍스트 좌표 · URL 유사도 비교 |
| 기타 | [`korean-holiday`](https://www.npmjs.com/package/korean-holiday) — 공휴일 조회<br>[`korean-address-search`](https://www.npmjs.com/package/korean-address-search) — 도로명주소 조회 | - |
| 공간정보 | [`korean-address-tools`](https://www.npmjs.com/package/korean-address-tools) — 주소 표준화·코드 변환, 주소 검색·정규화, 행정구역 코드 조회, 주소 동일성 판정, 주소 품질 진단, 주소 자동완성, 주소록 중복·권역 정비<br>[`korean-geocode-batch`](https://www.npmjs.com/package/korean-geocode-batch) — 대량 주소 좌표 변환, 좌표→주소·행정구역, 장소 검색·거리 정렬<br>[`korean-geo-measure`](https://www.npmjs.com/package/korean-geo-measure) — 좌표 거리·면적 측량, GeoJSON 면적·포함 분석, 행정구역 경계·면적 분석<br>[`korean-location-score`](https://www.npmjs.com/package/korean-location-score) — 주변 생활시설 분석, 입지 종합 점수 | - |
| 정보 조회 | [`korean-insurance-premium-cert`](https://www.npmjs.com/package/korean-insurance-premium-cert) — 고용·산재보험 사업장 부과내역 조회, 중소기업사업주 기준보수이력 조회<br>[`korean-life-records`](https://www.npmjs.com/package/korean-life-records) — 여권 발급 상태 조회, 여권 발급 이력 조회, 병적증명서 조회 | 광주 상수도요금 전자고지 신청 결과 조회 · 조회 API 공통 가이드 |

### 웹·검색·SNS (44개)

| 분류 | 기능별 패키지 (npm·GitHub) | 패키지 없이 `apick-api`·`apick-mcp`·REST API 로 쓰는 상품 |
| --- | --- | --- |
| 커머스 | [`korean-app-reviews`](https://www.npmjs.com/package/korean-app-reviews) — 앱 리뷰 조회<br>[`korean-amazon-product`](https://www.npmjs.com/package/korean-amazon-product) — 아마존 상품 정보 조회<br>[`korean-web-extract`](https://www.npmjs.com/package/korean-web-extract) — 가격 변동 감지 | 쿠팡 상품 조회 · 네이버 브랜드스토어 상품 조회 |
| SNS 조회 | [`korean-youtube-data`](https://www.npmjs.com/package/korean-youtube-data) — 유튜브 검색, 유튜브 재생목록 조회, 유튜브 채널 조회, 유튜브 해시태그 영상 조회, 유튜브 댓글 조회, 유튜브 영상 정보 조회, 유튜브 썸네일 다운로드, 유튜브 자막 목록 조회, 유튜브 자막 다운로드<br>[`korean-instagram-profile`](https://www.npmjs.com/package/korean-instagram-profile) — 인스타그램 프로필 조회, 인스타그램 게시물·릴스 조회<br>[`korean-x-profile`](https://www.npmjs.com/package/korean-x-profile) — X 프로필 조회, X 게시물 조회<br>[`korean-linkedin-company`](https://www.npmjs.com/package/korean-linkedin-company) — 링크드인 회사 조회, 링크드인 채용공고 조회 | 유튜브 계정 정보 조회 · 틱톡 프로필 조회 · 링크드인 프로필 조회 · Bluesky 프로필 조회 · Bluesky 게시물 조회 · Mastodon 프로필 조회 · Mastodon 게시물 조회 · Hacker News 인기글 조회 · GitHub 저장소 조회 · Steam 게임 정보 조회 · App Store 리뷰 조회 · 원티드 채용공고 검색 · Telegram 채널 조회 · Google Play 앱 정보 조회 · 네이버 블로그 글 목록 조회 · 네이버 지식iN 검색 · Twitch 라이브 방송 조회 |
| 구글 검색 | [`korean-google-search`](https://www.npmjs.com/package/korean-google-search) — 구글 키워드 검색<br>[`korean-google-media-search`](https://www.npmjs.com/package/korean-google-media-search) — 구글 이미지 검색(키워드로 검색), 구글 뉴스 검색, 구글 쇼핑 검색, 구글 지도 장소 검색, 구글 검색 순위 확인<br>[`korean-reverse-image-search`](https://www.npmjs.com/package/korean-reverse-image-search) — 구글 렌즈 검색(이미지로 검색) | - |

[![에이픽이 제공하는 API 분야](https://raw.githubusercontent.com/lead788/awesome-korean-api/main/assets/all-apis.png)](https://apick.app/?utm_source=github&utm_medium=awesome&utm_campaign=awesome-korean-api)

## 지금 무료로 시작하기 / Start free now

[에이픽 회원가입](https://apick.app/?utm_source=github&utm_medium=awesome&utm_campaign=awesome-korean-api) 한 번이면 무료 포인트로 모든 패키지를 바로 써 볼 수 있고, 더 쓰고 싶을 때만 충전하면 됩니다. 월 고정비 없이 쓴 만큼만 차감됩니다. / Sign up once, try every package with free points, and top up only when you need more.

## 한 번에 쓰고 싶다면

- 모든 기능을 한 패키지로: [`apick-api`](https://www.npmjs.com/package/apick-api)
- AI 도구(MCP)로 연결: [`apick-mcp`](https://www.npmjs.com/package/apick-mcp)

각 패키지는 MIT 라이선스입니다.
