# 메일계산서자동화킷 (MailTaxFlowKit) v1.0 — 52호

영세 사업자·경리·세무대리용 **국세청 전자세금계산서(.xml / 복호화 전·후 .html / .csv) 일괄 파싱 → 매출·매입 원장 · 현장·부서 자동 태깅 · 이상치 탐지 · 부가세·미결제 정산 · CSV 3종 · A4 보고서 · 메일 자동수집 연동** 단일 HTML 도구입니다. 메일 첨부 여러 개를 드래그 한 번으로 읽어 공급자·공급받는자·승인번호·작성일·품목·공급가액·세액·영수/청구를 자동 정리하고, 거래처명·품목 키워드 규칙으로 태그를 붙이며, 세액 10% 불일치·합계 불일치·품목 합계 불일치·음수 수정세금계산서·중복 승인번호를 자동 탐지합니다. 매출·매입 부가세와 거래처별 미수금·미지급금을 실시간 요약하고 매출장·매입장·거래처집계 CSV 3종, A4 부가세·미결제 정산 보고서·거래처별 정산서, JSON 백업, Python(IMAP)·Google Apps Script 메일 자동수집 스크립트까지 제공합니다 (설치 0 · 서버 전송 0 · 외부 CDN 0 · localStorage 저장).

| 항목 | 값 |
|---|---|
| 원본 | `src/template.html` + `src/style.css` + `src/body.html` + `src/app.js` + `src/assemble.py` → `src/index.html` (엘루 WebP 로고 data URI 주입, DEMO/PRO 섹션은 `<!--DEMO-ONLY-->` / `<!--PRO-ONLY-->`, `{{DEMO}}` 토큰, `src/samples/` 예시 계산서 5파일을 `/*__SAMPLE_FILES__*/[]`에 JSON 주입) |
| 빌드 | `python3 src/assemble.py && python3 build.py` → `dist/pro/index.html`(정식판) · `dist/demo/index.html`(체험판) / `--check` 정적 검사 (형제 링크 52) |
| 판매용 zip | `python3 tools/make_guide_pdf.py && python3 package.py` → `dist/판매용/MailTaxFlowKit_v1.0.zip` (index.html == dist/pro + 사용안내.txt + 사용안내.pdf + mail_autocollect.gs + mail_autocollect.py) |
| QA | `LD_LIBRARY_PATH=/workspace/.pwlibs python3 tests/qa.py` → 결과는 `tests/qa_report.json` |
| 실서버 | `LD_LIBRARY_PATH=/workspace/.pwlibs python3 tests/live_check.py` → https://lightpia74.github.io/mailtaxflow/ |
| 원고 | `listing/kmong.md` · `listing/markets.md` |
| 판매 패키지 | `docs/kmong_pack_20261219_mailtaxflow/` (`images/` · `_upload/` ASCII 사본 · `_build/desc.txt` · 캡처·슬라이드 스크립트) |
| 스크린샷 | `screens/` (pro_top·pro_ledger·pro_detail·pro_rules·pro_vat·pro_doc·pro_data·pro_sheet·pro_390·demo_top·demo_limit·demo_lock·demo_sheet_wm·demo_390) |
| 브랜드 로고 | 최종 확정 **시안 4(선명 글로시 3D 민트 엘루, 얼굴+두 손)** — `../assets/elloo_icon_b64.txt`(160×160 WebP data URI, 3,235자)를 **파비콘**(`rel=icon type=image/webp`)과 상단 흰색 라운드 배지(`border-radius:12px; background:#fff; padding:2px;` 안 `<img id="ellooImg">` 36×36, `aspect-ratio:1/1; object-fit:contain;`)에 인라인 data URI로 넣음 — 2D 인라인 SVG 아님, 외부 요청 0 |

## 기능
1. **⓪ 사업자 정보 · 기준 기간** — 상호·대표자·사업자등록번호(필수, 숫자 10자리로 정규화)·연락처·이메일·기준 연도(YYYY)·기준 기간(월: 전체/01~12월). 사업자등록번호와 공급자/공급받는자를 비교해 **매출/매입 자동 판정**(불일치 시 '방향 미정' 경고). 기준 기간의 작성일자 계산서만 대장·부가세·CSV·보고서에 반영.
2. **① 메일 계산서 파일 일괄 파싱** — 드롭 영역(드래그&드롭)·[파일 선택](다중)·메일 본문/첨부 HTML·XML 붙여넣기 파싱. **국세청 표준 XML**(ExchangedDocument·TaxInvoiceDocument·InvoicerParty·InvoiceeParty·TaxInvoiceTradeLineItem·SpecifiedMonetarySummation + 간단한 TaxInvoice XML) · **홈택스 출력 HTML** · **일괄 CSV** · **base64 복호화 전 .html 자동 복호화**(파싱 로그 '복호화 base64'). 같은 승인번호(24자리, 대소문자 무시)는 **중복 자동 제외**(대장에 '제외'로 남김). KPI 4칸(인식 계산서·이번 기간 유효·중복 승인번호 제외·점검 필요) + 파일별 칩(파일명·건수·복호화).
3. **② 계산서 대장** — 작성일 순 정렬, 필터 [전체] [매출] [매입] [미결제] [확인 필요]. 행: 작성일·구분(매출/매입/미정)·거래처(사업자등록번호·승인번호)·공급가액·세액·합계금액·영수/청구·태그·정산(미결제/정산완료/제외)·점검 배지. 행 클릭 → ③ 선택. KPI 6칸(기간 내 유효·매출 합계금액·매입 합계금액·미수금·미지급금·확인 필요).
4. **③ 계산서 상세 · 정산** — 원본 파싱 필드(승인번호·작성일자·공급자·공급받는자·품목·금액·출처) 표시 전용 + **방향·영수/청구·과세구분(과세 10%/영세율/면세)·정산 상태(미결제/정산완료)·입금·결제일·태그(수동)·메모** 편집(즉시 반영). 영수로 파싱되면 기본 정산완료, 청구면 기본 미결제. [이 계산서 삭제] 2회 확인(삭제 시 같은 승인번호 중복 해제 재판정).
5. **④ 현장·부서 자동 태깅 · 이상치 점검** — 규칙(키워드·일치 대상(거래처명+품목/거래처명만/품목명만)·태그), 위쪽 규칙 우선·대소문자 무시, 수동 태그가 항상 우선, 규칙 [삭제] 2회 확인. **이상치 자동 탐지 8종**: 중복 승인번호 · 세액 10% 불일치(차이 금액) · 합계 불일치 · 품목 합계 불일치 · 음수 수정세금계산서(차감 반영) · 승인번호 24자리 형식 오류 · 작성일자 오류 · 매출/매입 미판정. 이슈 클릭 → 해당 계산서 선택.
6. **⑤ 부가세(VAT) 요약 · 거래처별 미결제** — KPI 6칸(매출 공급가액·매출 세액·매입 공급가액·매입 세액·납부(환급) 예상세액=매출세액−매입세액·미수금+미지급금) · 부가세 신고 요약 표 · 거래처별 표(건수·매출 합계·매입 합계·미수금·미지급금·미결제) · 월별 집계 · 현장·부서(태그)별 집계. 미수금=매출 청구&미결제, 미지급금=매입 청구&미결제.
7. **⑥ A4 보고서 인쇄** — **부가세·미결제 정산 보고서**(사업자 정보·기간 → 1. 부가가치세 신고 요약(일금 …원정) → 2. 영수·청구·미결제 요약 → 3. 월별 집계 → 4. 태그별 집계 → 5. 거래처별 미결제 정산 → 6. 이상치·중복 점검 요약) · **거래처별 정산서**(거래 내역·미결제 내역·공급자/거래처 확인란). A4 210×297mm, 예상 쪽수 표시.
8. **⑦ 저장 · CSV 3종 · JSON · 메일 자동수집 연동** — `MailTaxFlowKit_매출장_YYYY[-MM].csv`(19열+[요약] 3줄) · `MailTaxFlowKit_매입장_YYYY[-MM].csv`(19열+[요약] 3줄) · `MailTaxFlowKit_거래처집계_YYYY[-MM].csv`(거래처 14열+합계+[월별]+[부가세요약]) — **UTF-8 BOM·CRLF·수식 주입 방어**(= + @ 등은 ' 붙임, 음수 금액은 숫자 유지) · `MailTaxFlowKit_백업_YYYY-MM-DD.json` 백업/복원(다른 앱·버전·빈 자료·깨진 JSON 거부, 잘못된 값 정규화) · **Apps Script `mail_autocollect.gs`**(Gmail 검색→첨부 Drive 저장→Sheet 기록) · **Python `mail_autocollect.py`**(IMAP 첨부만 폴더 저장) + 화면 연동 가이드 — 정식판 버튼 6종.
9. **체험판 vs 정식판** — 체험판: **계산서 4건** 제한(파싱·JSON 복원·로드 절단) · CSV 3종·JSON·가이드 잠금 카드 5종(`data-lock` sales/purchase/clients/json/guide) · 인쇄 워터마크 “체험판 — 메일계산서자동화킷 정식판 아님” · 대기자 폼(`entry.1834814202`) · 형제 무료 도구 **52개**(1~51호 + Receipt2CSV · 51호는 `lecturefee/` 출강정산킷) · 배너·처음부터 시작. 정식판: 무제한 · 워터마크 0 · CSV 3종·JSON·스크립트 · 외부 링크 0.
10. **개인정보** — localStorage 키 `mailtaxflow_v1_settings`·`mailtaxflow_v1_invoices`·`mailtaxflow_v1_rules`·`mailtaxflow_v1_active` 4개. 서버 전송 0, fetch/XHR/sendBeacon 0, 외부 CDN·폰트 0.

## 파싱 · 계산 규칙 (JS `parseXmlText`/`parseHtmlText`/`parseCsvInvoices` ↔ Python 독립 모델)
- **승인번호**: 숫자·영문 대문자만 남겨 24자리로 정규화(작성연월일 8 + 표준인증번호 8 + 발급일련번호 8), 표시 8-8-8. 형식 검증 `/^[0-9]{8}[0-9A-Z]{16}$/`. 중복은 정규화 승인번호가 같은 첫 비중복 계산서 기준.
- **작성일자**: `YYYYMMDD…`·`YYYY-MM-DD`·`YYYY.MM.DD`·`YYYY년 M월 D일` → `YYYY-MM-DD`. 유효 날짜가 아니면 빈 값(작성일자 오류).
- **방향**: ⓪ 사업자등록번호(숫자 10) == 공급자 → sales, == 공급받는자 → purchase, 불일치 → ''(미정). CSV '유형' 열이 있으면 우선.
- **영수/청구**: XML PurposeCode 01=영수·02=청구, HTML은 ☑/✓ 표시 또는 `구분: 영수/청구`, CSV '영수/청구' 열. 기본 청구.
- **과세구분**: XML TaxTypeCode 01=과세·02=영세·03=면세, HTML `과세구분:` 또는 영세율/면세 표기, CSV '과세구분'. 기본 과세.
- **수정세금계산서**: XML TypeCode `02…` 또는 Remark에 '수정', 음수 금액 → `NEGATIVE` 참고 이슈(부가세 합계 차감 반영).
- **기대 세액**: 과세 → `jsRound(공급가액 × 0.10)`(JS Math.round = floor(x+0.5)), 영세·면세 → 0. 다르면 `TAX_MISMATCH`.
- **합계·품목**: 공급가액 + 세액 = 합계금액(`TOTAL_MISMATCH`), 품목 공급가액 합 = 공급가액(`ITEM_MISMATCH`).
- **태깅**: 거래처명(매출=공급받는자, 매입=공급자)/품목명/전체 텍스트에 키워드 부분 일치(소문자 비교), 위쪽 규칙 우선, 수동 태그 우선.
- **부가세 요약**: 기간 내 비중복·방향 판정 계산서만 합산 → 매출 공급가액/세액/합계, 매입 공급가액/세액/합계, 납부(환급) 예상세액 = 매출세액 − 매입세액. 미수금 = 매출 중 청구이고 미결제인 합계금액 합, 미지급금 = 매입 중 청구이고 미결제인 합계금액 합.
- **금액 파싱**: 쉼표·원·공백 제거, 괄호/△/−(음수) 지원, 반올림 정수. `toAmount`는 0과 -0을 0으로 통일.

## 예시 값 (2026-12-19 기준 — [예시 계산서 불러오기], `src/samples/` 5파일)
- 사업자: **늘봄테크(주)** · 정하늘 · 123-45-67890 · 02-1234-5678 · tax@neulbom.example · 기준 2026년 전체
- **inv1 `s1_sales_hanbit_20260115.xml`**(XML) — 매출 · (주)한빛전자(220-81-33380) · 2026-01-15 · 청구 · LED 패널 60W 100×10,000 + LED 컨버터 50×5,000 = 1,250,000 / 125,000 / 1,375,000 · 태그 강남 A현장 · 미결제
- **inv2 `s2_sales_daesung_20260203.html`**(HTML) — 매출 · 대성유통(134-55-77880) · 2026-02-03 · 영수 · LED 바 1200mm 80×8,000 = 640,000 / 64,000 / 704,000 · 온라인몰 · 정산완료
- **inv3 `s3_purchase_mirae_20260210.html`**(base64 복호화 전 → 자동 복호화) — 매입 · 미래조명공업사(312-40-55120) · 2026-02-10 · 청구 · LED 모듈 30W 150×10,000 = 1,500,000 / 150,000 / 1,650,000 · 강남 A현장(품목 LED) · 미결제(미지급금)
- **inv4~inv7 `s4_batch_202603.csv`**(CSV 4행) — inv4 매출 소울카페(310-22-33445) 2026-03-04 영수 카페 간판 조명 180,000/18,000/198,000 매장 · inv5 매출 (주)한빛전자 2026-03-20 청구 LED 센서등 300,000/30,000/330,000 강남 A현장 미결제 · **inv6** inv1과 같은 승인번호 **중복 → 자동 제외** · inv7 매입 한국사무용품(105-33-22110) 2026-03-28 청구 복합기 토너 500,000/**30,000(세액 불일치, 50,000이어야 함)**/530,000 본사·관리 미결제(미지급금)
- **inv8 `s5_sales_amend_20260322.xml`**(수정 XML) — 매출 · 대성유통 · 2026-03-22 · 영수 · 수정세금계산서(음수) LED 바 1200mm (수정·반품) −12.5×8,000 = -100,000 / -10,000 / -110,000 · 온라인몰 · 정산완료
- **2026년 전체(유효 7건 · 중복 1건 제외)**: 매출 5건 공급가액 2,270,000 / 세액 227,000 / 합계 2,497,000 · 매입 2건 2,000,000 / 180,000 / 2,180,000 · **납부(환급) 예상세액 47,000원** · 미수금 1,705,000원 · 미지급금 2,180,000원 · 영수 합계 792,000원(매출 3건) · 청구 합계 3,885,000원(매출 1,705,000 + 매입 2,180,000) · 미결제 4건
- **거래처별**: (주)한빛전자 2건 1,550,000/155,000/1,705,000 미수 1,705,000 · 미래조명공업사 1건 매입 1,500,000/150,000/1,650,000 미지급 1,650,000 · 대성유통 2건 540,000/54,000/594,000 · 한국사무용품 1건 매입 500,000/30,000/530,000 미지급 530,000 · 소울카페 1건 180,000/18,000/198,000
- **월별**: 2026-01 1건 125,000 · 2026-02 2건 −86,000(환급) · 2026-03 4건 8,000 → 합계 47,000
- **태그별**: 강남 A현장 3건(매출 1,550,000/155,000 + 매입 1,500,000/150,000, 미수 1,705,000) · 온라인몰 2건 540,000/54,000 · 본사·관리 1건 매입 500,000/30,000 · 매장 1건 180,000/18,000
- **이상치 3건**: inv6 중복 승인번호(warn, 자동 제외) · inv8 음수 수정세금계산서(info) · inv7 세액 10% 불일치(error: 30,000원 ≠ 50,000원, 차이 −20,000원)
- **체험판 예시 = inv1~inv4 4건**: 매출 3건 2,070,000/207,000/2,277,000 · 매입 1건 1,500,000/150,000/1,650,000 · 납부 57,000원 · 미수금 1,375,000원 · 미지급금 1,650,000원 · 거래처 미래조명공업사·(주)한빛전자·대성유통·소울카페

## 검증
- `build.py --check` OK (미치환 토큰 0 · 외부 리소스 0 · 네트워크 호출 코드 0 · 금지어 0 · pro 체험 요소/외부 URL 0 · demo 계산서 4건·잠금 5종·워터마크·대기자 폼·형제 52 · 엘루 WebP 파비콘+배지 2곳 · 정적 2D SVG 0)
- `tests/qa.py` — **134/134 통과**. 정적 검사 + 정식판(Python 독립 모델 대조: XML ElementTree·HTMLParser·csv·base64로 예시 5파일 파싱 → 8건×20필드 전수 일치 · vatSummary·clientStats·monthlyStats·tagStats·allIssues 일치 · CSV 3종 전문 일치·수식 주입·음수 · JSON 백업/복원/거부/정규화 · 파일 업로드·드래그&드롭·붙여넣기 · 기간(월) 필터 · 상세 편집·태깅 규칙 추가/삭제·삭제/초기화 2회 · A4 2종 PDF · 1440/390) + 체험판(배너·잠금 5종·대기자 폼·형제 52·예시 4건==Python·5번째 차단·워터마크 PDF·로드/JSON 절단·390). 결과는 `tests/qa_report.json`.
- `tests/live_check.py` — **28/28 통과**. 실서버 HTTP 200 · SHA-256 == dist/demo/index.html · 라이브 체험판 동작(예시 4건·vatSummary·필터·워터마크 PDF·잠금·차단·390). 결과 `tests/live_check.log`.
- 산출물 크기·해시: `dist/pro/index.html` 181,077B (SHA-256 `eac84ecb562463f7f81b6621c2d025118b3089a27e3fca2efdfd666b8373d141`) · `dist/demo/index.html` 198,863B (SHA-256 `1191ec6eb4f2b798156e474003c4142771e065df981fe568138c7d66bf87953c`) · `dist/판매용/MailTaxFlowKit_v1.0.zip` 180,765B (SHA-256 `9690c5ff0ed20354169773a3c470d8a682662caac3f8083578457855b88540db`) · 사용안내.txt 17,824B (`bf8aba81…`) · 사용안내.pdf 133,348B (`94822b2a…`) · 예시 파일 5개(`s1` XML · `s2` HTML · `s3` base64 HTML · `s4` CSV · `s5` 수정 XML).

## 공개 (GitHub Pages)
- **https://lightpia74.github.io/mailtaxflow/** — 저장소 `lightpia74/mailtaxflow` (공개 · main /(root) Pages · 커밋 `4dcce17` Upload MailTaxFlowKit demo (52nd kit)) · HTTP 200 · 198,863B · 데모 SHA-256 == `dist/demo/index.html` (`1191ec6e…7953c`) · 업로드 사본 `../publish_20261219aa/mailtaxflow/`
- `gh` 토큰 무효(403) → 브라우저 GitHub 세션 `/new`(Public + Add README, lightpia74/mailtaxflow) → `/upload/main`에 index.html·README.md 2개 연달아 첨부 → Commit → Settings > Pages main /(root) → 약 40초 뒤 200. (`browser_close` 호출 안 함)

## 증빙 (`../evidence_20261219/`)
- `v52_mailtaxflow_pro_{1440,390}.png` · `v52_mailtaxflow_demo_{1440,390}.png` · `v52_mailtaxflow_live_{1440,390}.png`
- `v52_mailtaxflow_pro_vat.pdf` · `v52_mailtaxflow_pro_partner.pdf` · `v52_mailtaxflow_demo_vat.pdf` · `v52_mailtaxflow_live_demo_vat.pdf`
- `v52_mailtaxflow_live_index.html` · `v52_mailtaxflow_live_sha256.txt`
- `tests/qa_report.json` · `tests/live_check.log` · `screens/`

## 가격 (등록 대기)
- **크몽 39,000원(싱글)** · **코드마켓 39,000원** 예정 · **크티 29,000원** 예정 — 원고·이미지·`_upload/` ASCII 패키지 준비 완료, **미등록** · 유료 광고·결제 0원
