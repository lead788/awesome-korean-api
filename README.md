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

## 차량

| 패키지 | 설명 | 링크 |
| --- | --- | --- |
| [`korean-vehicle-history`](https://www.npmjs.com/package/korean-vehicle-history) | 차량 통합이력과 자동차등록원부를 조회하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-vehicle-history) · [사용법](https://apick.app/dev_guide/data_vehicle_history?utm_source=github&utm_medium=awesome&utm_campaign=korean-vehicle-history) |

## 문서·이미지 판독

| 패키지 | 설명 | 링크 |
| --- | --- | --- |
| [`korean-id-masking`](https://www.npmjs.com/package/korean-id-masking) | 신분증 이미지를 판독하고 주민번호를 가리는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-id-masking) · [사용법](https://apick.app/dev_guide/identity_document_id_card?utm_source=github&utm_medium=awesome&utm_campaign=korean-id-masking) |
| [`korean-ocr`](https://www.npmjs.com/package/korean-ocr) | 이미지 속 한글·영문 글자를 인식하는 OCR Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-ocr) · [사용법](https://apick.app/dev_guide/ocr?utm_source=github&utm_medium=awesome&utm_campaign=korean-ocr) |
| [`korean-id-ocr`](https://www.npmjs.com/package/korean-id-ocr) | 주민등록증·운전면허증 이미지에서 항목을 추출하는 OCR Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-id-ocr) · [사용법](https://apick.app/dev_guide/ocr_identi1?utm_source=github&utm_medium=awesome&utm_campaign=korean-id-ocr) |

## 업무 유틸리티

| 패키지 | 설명 | 링크 |
| --- | --- | --- |
| [`korean-phone-validator`](https://www.npmjs.com/package/korean-phone-validator) | 전화번호 유효성과 스팸 신고 여부를 확인하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-phone-validator) · [사용법](https://apick.app/dev_guide/check_phone_valid?utm_source=github&utm_medium=awesome&utm_campaign=korean-phone-validator) |
| [`korean-pccc`](https://www.npmjs.com/package/korean-pccc) | 본인 승인 후 개인통관고유부호를 조회하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-pccc) · [사용법](https://apick.app/dev_guide/req_pccc?utm_source=github&utm_medium=awesome&utm_campaign=korean-pccc) |
| [`korean-parcel-tracking`](https://www.npmjs.com/package/korean-parcel-tracking) | 택배사와 운송장번호로 배송 상태를 조회하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-parcel-tracking) · [사용법](https://apick.app/dev_guide/parcel_tracking?utm_source=github&utm_medium=awesome&utm_campaign=korean-parcel-tracking) |
| [`korean-geocode`](https://www.npmjs.com/package/korean-geocode) | 한국 주소를 좌표로 변환하는 지오코딩 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-geocode) · [사용법](https://apick.app/dev_guide/location?utm_source=github&utm_medium=awesome&utm_campaign=korean-geocode) |

## 웹·검색

| 패키지 | 설명 | 링크 |
| --- | --- | --- |
| [`korean-url-to-markdown`](https://www.npmjs.com/package/korean-url-to-markdown) | 웹페이지 주소를 마크다운 텍스트로 변환하는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-url-to-markdown) · [사용법](https://apick.app/dev_guide/url_to_markdown?utm_source=github&utm_medium=awesome&utm_campaign=korean-url-to-markdown) |
| [`korean-google-search`](https://www.npmjs.com/package/korean-google-search) | 키워드의 구글 검색 결과를 JSON 으로 받는 Node.js 라이브러리 | [GitHub](https://github.com/lead788/korean-google-search) · [사용법](https://apick.app/dev_guide/google_search?utm_source=github&utm_medium=awesome&utm_campaign=korean-google-search) |

## 한 번에 쓰고 싶다면

- 모든 기능을 한 패키지로: [`apick-api`](https://www.npmjs.com/package/apick-api)
- AI 도구(MCP)로 연결: [`apick-mcp`](https://www.npmjs.com/package/apick-mcp)

각 패키지는 MIT 라이선스입니다.
