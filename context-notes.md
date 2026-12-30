# Context Notes — 전체 코드 점검 개선 1~4절 적용 (2026-09-27)

- 사용자 지시: 점검 보고서(ipcs-control·ipcs-material 형식) "전부 적용". UI 언어는 영어로 통일(한국어 토스트·업로드·Print·Sync 문구 교체).
- 4절 ⑤ ipcs-control 연계·⑥ ipcs-material 연계는 **보류(사용자 확인 대기)**. control(ognhvfvlboqblueuldlm)·material은 별도 Supabase 프로젝트라 drawing 앱에 그 키를 새로 넣어야 하는 "외부 서비스 새 접근"이다.
- ⑤ 쓰기 보호는 `WRITE_PASSWORD` 환경변수가 있을 때만 켜진다(없으면 지금과 같음). 모든 POST에 `X-Write-Password` 헤더가 필요하고, 화면은 401이 나면 한 번 묻고 sessionStorage에 기억한다. **Render 환경변수 설정은 사용자 몫**이며, 설정 전까지 접근 제어는 바뀌지 않는다.

## 구조
- `CATS`(app.py)에 6개 도면 종류의 테이블/VIEW/키/검색 칸/필터/Excel 칸을 모았다. 목록·Export·Print·통계·업로드·Sync·이력·발행 대장이 모두 `/api/<cat>/...` 공용 라우트를 쓴다. 예전 ISO 경로(`/api/drawings`, `/api/export`, `/api/print`, `/api/stats`, `/api/upload`, `/api/drawings/sync-links`)도 그대로 받는다(`redirect_defaults=False`, `_cat("drawings")→iso`).
- Revision을 고르면 최신 VIEW 대신 이력 테이블에서 찾는다. ISO는 예전처럼 `status` 파라미터, Support는 `revision` 파라미터를 쓴다.

## 결정·근거 (실측)
- 헤더 통계: 예전에는 dwg_iso(이력 포함)를 셌다(TOTAL 6,249 / C01 269 / C01A 3,629). 목록과 같은 dwg_latest 기준으로 바꿨다(4,026, C01 196 / C01A 1,665 / C01B 1,767 / C01C 86 / C03 259 / VOID 53). PDF 연결률은 VOID를 뺀 기준이다(ISO 100%, Support 5.2% = 1,102/21,204).
- 검색어: `\,` 이스케이프는 PostgREST에서 먹히지 않아 쉼표가 들어가면 `PGRST100` 500 오류가 났다. `_q()`로 값을 큰따옴표로 감싸고 `\`·`"`를 이스케이프해 쉼표·괄호·따옴표 모두 통과한다.
- 업로드: 값이 있는 칸만 보내고, 칸 구성이 같은 행끼리 묶어 upsert한다(`_upsert_partial`, ipcs-control과 같은 이유 — postgrest가 키 합집합으로 빠진 칸을 NULL로 덮음). Support 업로드가 매번 `file_link`를 NULL로 지우던 문제도 없어졌다. 대신 **엑셀로 값을 지우는 것은 불가**하다(빈 칸 = 유지).
- 업로드는 먼저 dry-run(`?dry_run=1`)으로 신규/개정/변경/변경없음을 보여주고, Confirm 때 신규·변경 행만 쓴다. id는 전 종류 모두 기존 행 매칭 + max(id)+1이고, upsert는 `on_conflict=id`다. 6개 테이블 모두 같은 값으로 1행 upsert를 시험해 허용·무변경을 확인했다. 예전 PID/Valve/Speciality의 엑셀 `No`→id 방식은 버렸다.
- 신규 도면 issued_date가 비어 있으면 등록일(오늘)로 넣는다(메모리 규칙).
- pandas 제거: 업로드는 openpyxl(read_only), Export는 xlsxwriter(`strings_to_formulas=False`). openpyxl은 정수를 `350`으로 읽어 DB 기존 값 형식(`'350'`)과 같다(pandas는 `350.0`이 될 수 있었음). `.xls`는 원래도 xlrd가 없어 안 됐으므로 `.xlsx`만 받는다. 로컬 전용 `fill_missing_iso_from_report.py`는 여전히 pandas를 쓴다(Render 불필요).
- Sync Links: 전체 NULL 초기화를 없애고, 값이 바뀌는 행만 보낸다. Cloudinary가 0건을 돌려주면 아무것도 바꾸지 않고 오류를 낸다. Revision 없는 파일명(`{dwg}`)은 최신 Revision이면서 VOID가 아닌 행에만 연결한다. dry-run 결과로 ISO 49건·Marked PID 6건이 "updated"로 나왔는데, 모두 Cloudinary에 파일이 다시 올라가 버전 경로(`v178…`→`v178…`)만 바뀐 것이다. 예전 Sync도 같은 결과를 냈을 정상 동작이다.
- 캐시: 링크 동기화는 필터 목록 캐시를 비우지 않는다(`filters=False`). 시작 시 백그라운드로 ISO 필터·통계·Support 필터를 미리 계산한다. `POST /api/cache/clear`를 추가했고, 보조 스크립트 3개는 DB 반영 뒤 `cache_notify.clear_app_cache()`로 운영 앱 캐시를 비운다(`IPCS_DRAWING_URL`, `WRITE_PASSWORD` 환경변수 사용).
- Support Type 필터: `GS`는 `(GS-%` 또는 `GS-%`로 찾는다. 여는 괄호가 빠진 값이 11건 있다(`GS-183)` 등).
- Data Health(`/api/health`, 5분 캐시, 약 5초): ISO PDF 없음 0 / VOID인데 PDF 0 / 뒤 Revision 발행일이 앞보다 빠름 4(BWF-404-1 계열 4건, C01 2026-05-15 → C01A 2025-12-30) / Support→없는 ISO 34 / Support→VOID ISO 14 / Support Type 형식 21(SPEICAL 4, SPECAIL 3, DETAIL 3, 괄호 누락 11) / 미등록 System 0(Support `ALL`은 공통 도면 P02라 제외) / P&ID 등 PDF 없음 4(Marked PID) / Support PDF 없음 20,102. 데이터 자체는 고치지 않았다.
- 발행 대장(`/api/<cat>/issue-register?from=&to=`, ISO·Support): 기간 안의 행을 New(이전 Rev 없음)/Revised/VOID로 나누고 이전 Rev를 같이 적는다. 2026-09 ISO 153건 전부 Revised.
- 수정 이력(4절 ⑦): 테이블에 `updated_at`/`updated_by` 칸이 있을 때만 기록한다(`_audit`, 칸 유무는 테이블별 1회 확인). 공용 계정이라 사람 이름은 남지 않고 `web upload`/`web sync-links`로 남는다. 칸 추가는 사용자가 SQL Editor에서 실행해야 한다 — 아래 SQL. 실행 후 앱 재시작(재배포) 전까지는 이전 판정(칸 없음)이 유지된다.

```sql
ALTER TABLE drawing.dwg_iso            ADD COLUMN IF NOT EXISTS updated_at timestamptz, ADD COLUMN IF NOT EXISTS updated_by text;
ALTER TABLE drawing.support_master     ADD COLUMN IF NOT EXISTS updated_at timestamptz, ADD COLUMN IF NOT EXISTS updated_by text;
ALTER TABLE drawing.pid_master         ADD COLUMN IF NOT EXISTS updated_at timestamptz, ADD COLUMN IF NOT EXISTS updated_by text;
ALTER TABLE drawing.valve_master       ADD COLUMN IF NOT EXISTS updated_at timestamptz, ADD COLUMN IF NOT EXISTS updated_by text;
ALTER TABLE drawing.speciality_master  ADD COLUMN IF NOT EXISTS updated_at timestamptz, ADD COLUMN IF NOT EXISTS updated_by text;
ALTER TABLE drawing.marked_pid_master  ADD COLUMN IF NOT EXISTS updated_at timestamptz, ADD COLUMN IF NOT EXISTS updated_by text;
```

## 검증
- Flask test client: 6개 종류 목록·통계·Export(머리글·행 수)·Print, 옛 ISO 경로, 특수문자 검색, Support Revision/Type 필터, 이력, Data Health·Export, 발행 대장.
- 업로드 dry-run: ISO(변경 1·개정 1·신규 1·변경없음 49로 정확히 분류), Support 50·PID 24·Marked PID 23건은 전부 변경없음. Sync dry-run 6종 모두 200. 쓰기 보호(비밀번호 없음/틀림 401, 맞음 200, GET 영향 없음).
- 브라우저(로컬 5100): 6개 탭 + Data Health 전환, Revision 이력 창, 업로드 미리보기(Confirm은 누르지 않음), 발행 대장 모달. 콘솔 오류·경고 0(favicon 404는 `data:` 아이콘으로 제거).
- 운영 DB에 실제로 쓴 것: 6개 테이블 각 1행에 기존과 같은 값으로 upsert(무변경 확인). 그 밖의 쓰기는 없다.

---

# Context Notes — 해상도 대응 (2026-09-27, ipcs-control 101ac7a와 같은 방식)

- 원인: 칸마다 큰 min-width(ISO 합계 약 1,520px, PID DWG 420px 등)를 둬서 1366px 화면에서 제목·REV·날짜가 가로 스크롤 밖으로 밀렸다.
- 실측(가로 스크롤 px, 수정 전 → 후): 1366px ISO 458→0, Support 274→0, Valve 116→0, PID 125→0. 1024px에서는 전 탭이 넘쳤으나(ISO 801, Support 617 등) 모두 0이 됐다. 1920px에서는 ISO 행 높이가 54→40으로 줄었다(제목이 한 줄에 들어감).
- 칸 폭: 번호·날짜·REV처럼 짧은 칸은 좁게 고정하고, 도면·라인 번호는 한 줄로 유지한다. 제목·비고·설명은 남는 폭에서 줄을 바꾸고, 머리글은 단어 단위로 줄바꿈한다(`word-break: keep-all`).
- 단계별 조정
  - 1600px 이하: 여백·셀 패딩 축소.
  - 1440px 이하: 사이드바를 200px로 줄이고, 보조 버튼(Export/Print/Issue Register)은 아이콘만 남긴다(`title` 속성으로 이름 표시).
  - 1280px 이하: 부제를 숨기고, Support LINE NO를 하이픈에서 줄바꿈한다.
  - 1100px 이하: 사이드바를 아이콘만 남긴 60px로 줄이고 Revision 칩을 숨긴다. Support ISO 번호도 줄바꿈한다.
- 헤더: Support의 Revision 칩 9개가 여러 줄이 되면 고정 높이(56px) 밖으로 넘쳐 TOTAL 숫자가 잘렸다. 헤더 높이를 `min-height`로 바꿔 내용에 맞춰 늘어나게 했다.
- 남은 것: 1024~1280px에서 Support 공통 도면(System ALL) 8행은 ISO DRAWING 칸의 긴 설명 때문에 행이 여러 줄로 높아진다(가로 넘침은 없음).
- 균등 배분(2026-09-28, 사용자 지적 "한쪽으로 치우침"): 짧은 칸만 px로 고정하자, 폭이 정해지지 않은 제목 칸 하나가 남는 폭을 전부 가져갔다(Valve에서 TITLE이 화면 절반, REV·DATE는 오른쪽 끝에 몰림). 모든 칸에 비율(%)을 주었다. 예) Valve·PID = NO 6 / ITEM·SYSTEM 16 / DWG 24 / TITLE 30 / REV 12 / DATE 12. 한 줄 유지 칸은 좁은 화면에서 비율보다 넓어질 수 있어, 1920/1366/1024px 모두 가로 넘침 0을 유지한다.
- Data Health 삭제(2026-09-28, 사용자 지시 "quality section은 삭제"): 사이드바 QUALITY 메뉴, 화면 코드, `/api/health`·`/api/health/export`를 모두 제거했다. 위 Data Health 실측 수치(Support→없는 ISO 34건 등)는 기록으로만 남긴다.
- Issue Register(발행 대장) 삭제(2026-09-28, 사용자 지시 "iso drawing에 issue register도 삭제"): ISO·Support가 같은 버튼·서버 코드를 썼으므로 기능 전체(툴바 버튼, 기간 모달, `/api/<cat>/issue-register`)를 제거했다.

---

# Context Notes — 최적화 6단계 (2026-09-28)

- 1) 임시 코드: 추적 파일에 debug print·TODO 없음(남은 print는 의도한 로그). gitignore된 `.playwright-mcp` 시험 파일 32개 삭제.
- 2) 코드 정리: 쓰지 않는 CSS 18규칙 제거(group-* 옛 그룹 헤더, pdf-btn, btn-danger/success, drop-zone-sub, hstat 색 3종). ISO STATUS 목록을 고정값 대신 DB 실제 값(`_safe_distinct("dwg_iso","revision")`)에서 추출 — 현재 값은 같음(C01/C01A/C01B/C01C/C03/VOID). `traceback` import를 상단으로 옮김.
- 3) 기능: 6개 종류 × 목록/통계/Export/Print + 필터 6종 + init + 특수문자 검색 + 이력 + 옛 ISO 경로 + 업로드 dry-run + Sync dry-run 6종을 호출, 실패 0.
- 4) 성능: 캐시 적중 0.00s, 캐시가 빈 첫 호출도 대부분 1초 이하(Support 통계 2.9s, Support Export 21,204행 5.3s). HTML·JSON gzip 확인. Sync는 Cloudinary 목록 조회가 대부분(ISO 39.8s, gunicorn timeout 120s 이내).
- 5) 브라우저에서 찾은 버그: 서버 재시작 직후 Support 탭에 PDF 연결률이 ISO 값(100%)으로 남아 보였다. 탭을 바꿀 때 TOTAL만 비우고 PDF·Revision 칩은 비우지 않았고, Support 통계 첫 계산에 약 3초가 걸렸기 때문이다. 탭 전환 시 모두 비우고, 서버 시작 시 Support 통계도 미리 계산하도록 했다. 수정 후 즉시 `—` → 5.2%, 콘솔 경고 0.
- 운영 장애(2026-09-28, push 87facc5 직후): 모든 API가 500을 냈다(`partially initialized module 'httpcore' ... has no attribute 'ConnectionPool'`). Render는 requirements에 버전 고정이 없어 httpx 0.28.1을 설치하는데, 0.28은 첫 연결을 만들 때 httpcore를 import한다. 이번에 추가한 시작 시 선계산 스레드와 첫 요청이 동시에 첫 연결을 만들면서 반쯤 초기화된 모듈이 남은 것으로 판단했다. 수정: `get_client()`에 잠금을 걸고, 모듈 로드 때 메인 스레드에서 첫 조회를 끝낸 뒤 선계산 스레드를 시작한다. Render와 같은 버전의 가상환경(httpx 0.28.1)에서 동시 요청 18건×3회 모두 성공했다. 수정 전 코드는 로컬에서 재현되지 않았다(타이밍 문제).
- 1차 수정(a20f1a2) 배포 뒤에는 응답이 아예 없었다(모든 경로 90초 타임아웃). 모듈 로드 중 첫 조회·스레드 시작이 gunicorn 기동을 막은 것으로 보인다(Render 로그는 확인하지 못함). 2차 수정: 시작 시 선계산 스레드와 첫 조회를 모두 없애 예전 방식(첫 요청 때 캐시 채움)으로 되돌리고, 로드 시점에 `importlib.import_module("httpcore")`만 해 동시 첫 연결 경합을 없앴다. 클라이언트 생성 잠금은 유지. 대가로 서버 재시작 직후 첫 접속의 필터·통계 계산이 1~3초 더 걸린다.

## Test Package 탭 (2026-10-08)
- Marked PID 탭을 그대로 복사했다. CATS `testpackage`, 테이블 `drawing.test_package_master`(marked_pid_master와 `LIKE … INCLUDING ALL`로 같은 구조, RLS 켬, service_role GRANT). 생성 SQL은 `scripts_tmp/test_package_master.sql`이고 사용자가 SQL Editor에서 실행한다.
- 업로드 Excel 머리글은 `NO. / SYSTEM / TEST PACKAGE / DESCRIPTION / DATE`.
- PDF 파일명이 도면번호가 아니라 계통명(`Potable_Water_System` 등)이다. Sync Links가 링크를 지우지 않도록 testpackage만 지금 링크의 파일명을 후보에 넣는다(`_link_candidates`).
- 도면번호는 Marked PID처럼 `CCGT-TP-BOP-{SYS}-XXX`로 정했다. PDF 안 번호는 PW-001, RW-001~003(한 파일에 3개), CCW-001이다. 설명은 `{계통명} System Pressure Test Package`, 발행일은 등록일(2026-10-08).
- 사용자 지시로 탭 이름을 Test Package PID로 바꾸고 번호의 XXX를 001로 바꿨다(PW-001·RW-001·CCW-001). 앞으로 업로드되는 번호도 끝이 `-XXX`면 `-001`로 바꿔 등록한다(`_parse_upload`). 업로드 머리글은 `TEST PACKAGE PID`. Marked PID와 번호가 겹치지 않게 되었지만, 파일명이 계통명이라 Sync Links는 지금 링크의 파일명을 계속 먼저 찾는다.

## 2026-11-16 N2 ISO 3장 등록
- Cloudinary 당일 업로드 LN-051-1, LN-051-2, LN-001-13 (C03) → dwg_iso C03 3행(id 6796,6798,6800), issued_date 2026-11-16.
- PDF 확인 결과 LN-051-1/-2 는 VOID 도장 → 기존 규칙대로 revision='VOID' 행(id 6797,6799, remark 'Void (Voided after issuance)', file_link 없음) 추가.
- 051-1/-2 title 은 PDF 표제란 값(…TO IGNITION GAS CONTAINER #1)으로 등록. 051-2 기존 C01C 행은 bore 가 빈값이라 C01B의 'Small' 사용.
- 되돌리기: Reports/n2_c03_inserted_*.json 의 id 삭제. 스크립트 scripts_tmp/register_n2_c03_20261116.py
- 사용자 지시로 051-1/-2 는 최신 Version을 VOID 로만 등록: C03 행(id 6796, 6798) 삭제, VOID 행(6797, 6799)만 유지.
- 사용자 지시로 VOID 행(6797, 6799)에 C03 PDF file_link 연결.
- 2026-11-17 사용자 지시로 위 N2 등록을 전부 원상 복구: dwg_iso 6797·6799·6800 삭제(6796·6798은 앞서 삭제됨, 백업 `Reports/n2_rollback_backup_261117_184731.json`), Cloudinary `{dn}_C03` PDF 3개 삭제. ipcs-control에서 같은 날 지워진 LN-051-1/-2 조인트 15행·서포트 8행은 `ipcs-control/Reports/VOID_20261116_LN-051_backup.json`으로 같은 id로 복구(생성 컬럼 completed·di·joint_no_num·pipe_size는 제외하고 INSERT, 값 일치 확인).

## 2026-11-17 SB 계통 연결·필터, 구 VOID 행 삭제
- Cloudinary `IPCS_Drawing/SB/Large`(59)·`Small`(5) PDF 64개는 dwg_iso에 이미 system='SB'로 등록돼 있었다. Small 5건은 오늘 재업로드로 버전만 달라져 file_link를 새 URL로 갱신(백업 `Reports/sb_small_link_backup_261117_195449.json`).
- System 필터 목록 `SYSTEMS`가 고정 목록이라 SB가 빠져 있어 추가했다(ISO·Support 공용). 앞으로 새 계통이 생기면 이 목록에도 넣어야 한다.
- 사용자 지시로 `CCP-W-B251-PI-140-LN-051-1/-2`의 VOID 행(id 6121·6122)을 삭제(백업 `Reports/void_b251_ln051_delete_backup_261117_195829.json`). 두 도면은 C01A가 최신으로 보인다.

## 2026-11-30 Raw File/Drawing 신규 Revision 등록
- 스크립트 `scripts_tmp/register_raw_drawing_20261130.py`(입력은 `_analyze.py`→`_analyze2.py`), 로그·되돌리기 `Reports/raw_drawing_register_261130_185721.json`.
- 파일명 `...-051(2OF2)-REV_C03-Model.pdf` → `...-051-2_C03.pdf` (시트 번호가 도면번호 끝 번호). Support 2개는 이미 규칙대로였다.
- system은 폴더명이 아니라 DB의 같은 도면 값을 따른다(DW-505는 DW 폴더에 있지만 SS). DB에 없는 BWF-408 4건만 폴더명 FGH.
- title은 PDF 표제란 값(DB의 이전 Rev에는 앞에 P가 붙은 오타가 많다). line_no는 DB 값이 PDF에 없으면 PDF 값(보온 코드 NR→PP/HT 변경).
- 발행일은 PDF Revision 표의 날짜: 40 ISO·Support 2는 2026-11-30, AS ST-424 3건·HW 6건은 2026-11-27.
- WD-026~029 C03은 11-19에 등록한 PDF와 내용이 같아 업로드·INSERT하지 않았다. 그 4행의 title·line_no(…-NR)는 PDF(…VENT TO DRAIN PIT, …-PP)와 다르다.
- 사용자 지시로 WD-026~029 C03(id 6796~6799)의 title·line_no를 PDF 값으로 정정(백업 `Reports/wd_c03_fix_backup_261130_190807.json`).
- 같은 날 사용자 지시로 WD-026~029 C03의 Cloudinary PDF를 Raw File 파일로 덮어쓰고 file_link를 새 버전으로 갱신(이전 PDF·링크 백업 `Reports/wd_c03_replaced_261130_190901/`). 발행일은 2026-11-19 유지.
- 사용자 지시로 WD-026~029 C03의 발행일을 2026-11-19 → 2026-11-30(PDF Revision 날짜)으로 변경(백업 `Reports/wd_c03_date_backup_261130_*.json`).

## 2026-12-02 Test Package PDF 10건 반영, 화면 디자인 정리
- Cloudinary 최상위에 올라온 `CCGT-TP-*-001` PDF 10개를 test_package_master에 반영(`scripts_tmp/register_test_package_20261202.py`). 기존 PW/RW/CCW는 도면번호(`…-BOP-PW-001` 등)를 유지하고 file_link만 새 PDF로 교체, AS·DW·FG·GM·HW·IA·SA 7건은 파일명을 도면번호로 신규 등록(발행일 2026-12-02).
- 파일명에 BOP가 있는 것(AS·CCW·IA·SA)과 없는 것(DW·FG·GM·HW·PW·RW)이 섞여 있다. PW·RW는 기존 행 번호(BOP 포함)와 새 파일명(BOP 없음)이 달라 링크만 새 파일로 바뀌었다. 번호 통일 여부는 사용자 확인 필요.
- GM은 계통명을 알 수 없어 제목을 `GM System Pressure Test Package`로 두었고, pid_master에 GM이 없어 PID 도면번호 칸은 "—"이다.
- 디자인: `templates/index.html` `</style>` 직전에 "제도 도면 대장" 톤 덮어쓰기 블록을 추가(잉크색 사이드바 + 호박색 활성 표시, 도면번호 고정폭, 표 머리글 대문자 제거, 포커스 링·reduced-motion). 마크업·JS는 변경 없음.
- 로컬 확인 시 Flask는 템플릿을 캐시하므로 HTML 수정 후 서버 재시작이 필요하다.
- 같은 날 사용자 지시로 DW·FG·GM·HW의 도면번호와 Cloudinary 파일명(PW·RW는 파일명만)에 BOP를 추가해 10건 모두 `CCGT-TP-BOP-{SYS}-001`로 통일했다. GM은 GT Miscellaneous System이라 system을 `GT MISC`(번호는 `…-BOP-GM-001`), 제목을 `GT Miscellaneous System Pressure Test Package`로 고쳤다(pid_master의 GT MISC와 연결). 위 '번호 통일 여부는 확인 필요'·'GM 계통명 불명' 항목은 해결됐다.

## 2026-12-03 Joint 번호 추가 도면 PDF 15건 교체
- Revision 변경 없이 Joint 번호만 추가된 도면이라 사용자 지시대로 DB 행은 새로 만들지 않고, Cloudinary 기존 PDF를 삭제한 뒤 같은 public_id로 `Raw File/Drawing` 파일을 다시 올려 dwg_iso.file_link만 새 버전 URL로 갱신했다(`scripts_tmp/replace_joint_added_pdf_20261203.py`).
- 이전 PDF·링크 백업은 `Reports/joint_added_replaced_261203/`(log.json에 old/new URL). 15건 모두 HTTP 200, 파일 크기 일치 확인.
- DW-423-1은 파일명이 `_C03`였지만 사용자 확인 결과 C03A PDF에 Joint 번호를 추가한 것이었다. 그래서 새 파일을 C03A PDF로 교체하고(이전 C03A PDF는 같은 백업 폴더), C03은 백업해 둔 원래 PDF로 다시 올려 복구했다.

## 2026-12-03 Test Package PDF 10건 새 파일로 재연결
- 사용자가 Cloudinary `Test Package` 폴더에 같은 10개 계통 PDF를 다시 올렸다(DW·FG·GM·HW·PW·RW는 이번에도 BOP 없는 이름). 12-02 규칙대로 BOP 이름으로 rename(기존 것 덮어쓰기)하고 test_package_master.file_link 10건을 새 버전 URL로 갱신(`scripts_tmp/relink_test_package_20261203.py`).
- 이전 PDF·링크 백업 `Reports/test_package_replaced_261203/`(log.json). 10건 모두 HTTP 200.
- 앞으로도 BOP 없는 이름으로 올라오면 같은 방식으로 맞춘다.

## 2026-12-03 GM Test Package PDF 태그 형식 통일
- `Raw File/CCGT-TP-BOP-GM-001.pdf` 15쪽에 사용자가 텍스트 상자로 넣은 BOP-GM-019~026을 기존 형식으로 바꿨다(`scripts_tmp/gm_tag_format_20261203.py`). 빨간 선 → 패키지 색 Package Line(굵기 8, 투명도 0.55), 그리고 Package Leader(끝 원형) + Package Tag Box + Package Tag. 번호는 기존처럼 `(VT)`를 붙였고, 8개 패키지마다 다른 색을 썼다.
- 위 줄(019~022)은 빈 공간이 없어서, 태그 오른쪽 끝이 다이아몬드(34A~34D) 앞에서 멈추게 했다. 그래서 왼쪽 "Closed cooling water system" 점선 상자와 배관 일부를 가린다. 아래 줄(023~026)은 다이아몬드 아래 빈 공간에 놓았다.
- 문서 안 Package Tag 27개 모두 FreeText 영역을 Tag Box 안쪽에 맞추고, 가로·세로 가운데 정렬로 외관(AP)을 다시 그렸다(/Q 1, DS·RC text-align:center).
- Package Box(반투명 영역)는 019~026의 시험 범위를 알 수 없어 넣지 않았다.
- 원본 백업 `Reports/gm_tag_format_backup_261203/`. Cloudinary·DB 링크에는 아직 반영하지 않았다.
- 같은 날 2차: `Raw File`의 ST-484-1·IA-077-1 C03 PDF 2건(Joint 번호만 추가)도 같은 방식으로 교체·재연결(`scripts_tmp/replace_joint_added_pdf_20261203b.py`, 백업 `Reports/joint_added_replaced_261203b/`). 2건 모두 HTTP 200, 크기 일치.

## 2026-12-05 GM Test Package 번호 CCGT-TP-BOP-GM-001-N으로 변경
- 사용자가 `Raw File/CCGT-TP-BOP-GM-001.pdf`를 12-03 작업 이전 원본으로 되돌려 다시 요청했다. Package 번호를 `BOP-GM-0NN(VT)` → `CCGT-TP-BOP-GM-001-N`(1~26, 앞자리 0 없음, `(VT)` 없음)으로 바꿨다(`scripts_tmp/gm_tag_rename_20261205.py`). Tag 글자뿐 아니라 Package Line·Box·Leader·Tag Box 주석 이름(content/title)도 모두 바꿨다.
- 15쪽 019~026은 12-03과 같은 형식(Package Line + Leader + Tag Box + Tag)으로 다시 만들었다. 번호가 길어져 위 줄(019~022) 태그가 서로 겹쳐서, 위·아래 줄 모두 각 다이아몬드(34x/35x) 바로 아래에 가운데 놓고 이웃과 겹치면 좌우로 벌렸다(간격 8pt).
- Tag Box 폭은 글자 폭 + 좌우 여백 15pt(기존 태그와 같은 여백). 가운데 기준으로 늘리되, 왼쪽 도면 테두리 밖으로 나가는 6·9·13쪽 태그(001-10, 001-5, 001-12)는 왼쪽 끝을 테두리 안에 두고 오른쪽으로 늘렸다.
- 27개 Tag 모두 가로·세로 가운데 정렬. 원본 백업 `Reports/gm_tag_rename_backup_261205/`. Cloudinary·DB 링크에는 반영하지 않았다.
- (추가) 사용자 요청으로 019~026에도 Package Box(반투명 색칠 영역)를 넣었다(`scripts_tmp/gm_package_box_20261205.py`). 기존과 같은 형식으로 테두리는 패키지 기본색(굵기 4), 채움은 기본색 35% 농도, 투명도 0.45다. 영역은 Package Line과 옆 34x/35x 다이아몬드를 덮고, 아래 변은 Tag Box 위에서 멈춘다. 그리는 순서도 기존처럼 Package Line 바로 뒤에 두었다. 백업 `Reports/gm_package_box_backup_261205/`.
- (반영) 위 PDF를 Cloudinary `CCGT-TP-BOP-GM-001`에 덮어쓰고 test_package_master(id 7) file_link를 새 버전 URL(v1796474217)로 바꿨다(`scripts_tmp/relink_gm_package_20261205.py`). 받은 파일이 로컬 PDF와 바이트 단위로 같음을 확인했고, 웹 앱 캐시도 비웠다. 이전 PDF·링크 백업 `Reports/test_package_replaced_261205/`(log.json).

## 2026-12-05 Test Package PID 번호 끝 -001 삭제
- 사용자 지시로 test_package_master 10건의 drawing_no를 `CCGT-TP-BOP-{SYS}-001` → `CCGT-TP-BOP-{SYS}`로 바꿨다(`scripts_tmp/strip_test_package_001_20261205.py`, 이전 값 `Reports/test_package_strip_001_261205/before.json`).
- 웹 업로드(app.py testpackage)는 끝의 `-XXX`/`-001`을 떼고 등록하도록 바꿨다(10-08의 XXX→001 규칙 대체).
- Cloudinary 파일 이름(`…-001.pdf`)과 file_link는 그대로 두었다. PDF 안 Package 번호 `CCGT-TP-BOP-GM-001-N`도 그대로다.
- (추가) Cloudinary 파일 이름도 맞췄다. 10개 PDF를 `CCGT-TP-BOP-{SYS}-001` → `CCGT-TP-BOP-{SYS}`로 rename하고 file_link를 새 URL로 갱신했다(`scripts_tmp/rename_test_package_cloudinary_20261205.py`). 새 URL에서 받은 파일이 이전 파일과 바이트 단위로 같음을 건마다 확인했다. 이전 링크 `Reports/test_package_strip_001_261205/cloudinary_rename_log.json`.

## 2026-12-08 로딩 막 제거, 먹통·데이터 로딩 문제 수정
- 전체 화면 로딩 막(스피너)을 없앴다. 대기 중에는 결과 줄 오른쪽에 `Loading…` 글자만 보인다.
- 목록 조회는 마지막 요청만 그린다(이전 요청 취소, 60초 제한). 탭 전환 때 이전 탭의 필터 목록·건수·페이지 버튼을 비운다.
- Export는 화면 이동 대신 fetch 다운로드(실패 시 앱 화면이 JSON으로 바뀌던 문제), Print는 같은 창 재사용.
- 서버: 같은 통계·필터 계산은 한 번만 실행, DB 오류 때 빈 필터 목록을 30분 캐시하던 것 제거, 조회 중 무효화된 결과는 캐시하지 않음, DB 조회 제한 30초.
- render.yaml: threads 2→8, max-requests 300→2000(워커 1개라 재시작 때마다 잠시 멈춤). 대시보드의 Start Command가 render.yaml보다 우선일 수 있어 확인 필요.
- 로컬 5100 포트는 Windows가 막을 수 있다. `PORT=5188 python app.py`로 실행.
- (최적화·finish) 업로드 미리보기 대기 중 파일을 바꾸면 이전 응답을 버리도록 수정. Support 필터 첫 조회를 병렬화(6.9초→3.5초). Render httpx 0.28 venv로 전 탭 조회·Export·Print·이력·업로드 미리보기 확인 후 push.

## 2026-12-09 DW Test Package PDF 교체
- `Raw File/CCGT-TP-BOP-DW.pdf`(3페이지: 1/3 시트, 신 3/3 시트, 구 3/3 시트)의 신 도면(2페이지) 마킹을 구 도면 마킹에서 다시 만들었다. 좌표는 PDF y축 방향을 맞추고, 신 도면 본문이 표제란 기준 변환보다 (+9.5, -9.5)pt 어긋난 것을 반영했다. 마킹 AP를 새 좌표로 재생성해 Foxit 저장 후에도 선이 찌그러지지 않는다.
- Cloudinary `CCGT-TP-BOP-DW`를 덮어쓰고 test_package_master(id 5) file_link를 v1796828740으로 갱신했다(`scripts_tmp/relink_dw_package_20261209.py`). 받은 파일이 로컬 PDF와 바이트 단위로 같음을 확인했고 웹 앱 캐시도 비웠다. 이전 PDF·링크 백업 `Reports/test_package_replaced_261209/`.

## 2026-12-11 DW-005-1 도면 PDF 2건 교체
- Revision 변경 없이 내용만 바뀐 `CCP-W-B135-PI-140-DW-005-1_C03`(id 6369), `CCP-W-B235-PI-140-DW-005-1_C03A`(id 6373)의 Cloudinary PDF를 삭제 후 같은 이름으로 다시 올리고 file_link를 새 버전 URL로 바꿨다(`scripts_tmp/replace_dw005_pdf_20261211.py`). 받은 파일이 Raw File과 바이트 단위로 같음을 확인했고 웹 앱 캐시도 비웠다. 이전 PDF·링크 백업 `Reports/dw005_replaced_261211/`.

## 2026-12-12 P&ID 번호 변경·교체, ISO 7건 등록
- P&ID 14건의 drawing_no 끝 `-0001`을 떼고 Cloudinary 파일 이름·file_link도 함께 바꿨다(`scripts_tmp/rename_pid_no_20261212.py`, 백업 `Reports/pid_renamed_261212_195247.json`). HP·LP·IA·SA·FW·FGH는 사용자 지시로 기존 번호를 유지한다. FW는 한 번 바꿨다가 되돌렸다. 예전 PDF 주소는 열리지 않는다.
- `Raw File/PID` 3건은 기존 DW·FO·N2의 교체본으로 처리했다(발행일 2026-12-11, N2는 C01E). 이전 PDF·행 백업 `Reports/pid_replaced_261212_195815/`. N2 표제란 REV 칸은 C01D로 남아 있고 개정 이력은 C01E다.
- `Raw File/ISO` 7건을 업로드하고 dwg_iso id 6847~6853으로 등록했다(발행일은 등록일, 로그 `Reports/iso_inserted_261212_200349.json`). LN-051-1/2 Void는 VOID 행을 추가하고 Void 도장본을 `_VOID` 이름으로 올렸다.
- LN-051-1/2의 C01A 행(5801, 5802) 제목 `HEADER #12`를 도면대로 `HEADER #21`로 고쳤다.

## 2026-12-16 N2 Test Package 마킹·등록
- `Raw File/CCGT-TP-BOP-N2.pdf`의 손 마킹을 CAD 선 중심의 Package Line·Flow Arrow·BL·Tag(`CCGT-TP-BOP-N2-001`)로 다시 만들었다(`scripts_tmp/mark_n2_package_20261216.py`). 범위는 손 마킹 그대로이고 BL은 헤더 x=363 한 곳이다. 원본 백업 `Reports/test_package_n2_261216/`.
- Cloudinary `CCGT-TP-BOP-N2`로 올리고 test_package_master에 system N2로 등록했다(발행일 2026-12-16).

## 2026-12-18 개정 ISO 18건 등록
- `Raw File`의 `{번호}(nOFm)-REV_{Rev}.pdf` 18건을 `{번호}-n_{Rev}.pdf`로 바꿔 Cloudinary에 올리고 dwg_iso id 6854~6871로 등록했다(`scripts_tmp/register_revised_iso_20261218.py`, 로그 `Reports/revised_iso_register_261218_205717.json`). 발행일 2026-12-18(개정표와 같음).
- PDF에 글자 정보가 없어 line_no·title은 도면 이미지를 읽어 넣었다. FO-020/021은 GM1, IG-025는 FN1, WD-013/014는 GN1로 이전 Rev와 다르다.
- WD-026~029의 기존 C03 행 제목은 `VENT TO DRAIN PIT`인데 C03A 도면은 `DRAIN TO DRAIN PIT`이라 도면대로 넣었다. C03 행은 고치지 않았다.

## 2026-12-19 로딩·응답 속도 점검
- 원인: DB 단건 조회는 0.4초로 정상이고, 캐시가 비었을 때 전체 행을 1,000행씩 읽는 필터·통계 계산이 1.5~2.9초 걸렸다. 캐시는 도면 등록(clear_app_cache)·배포 때마다 비워지고, 통계는 5분마다 다시 계산했다.
- 조치(app.py): dwg_iso·support_master 필터는 한 번 읽어 세 목록이 함께 쓴다(SHARED_SCAN), 페이지 동시 조회 4→8, 통계 캐시 5→30분. 로컬 측정 ISO 필터 2.6→1.7초, 지지대 필터 2.9→2.0초, 지지대 통계 2.8→2.2초, 결과값 동일, 동시 16건 모두 200.
- 남은 것: support_latest VIEW를 페이지마다 다시 계산하는 구조(개선하려면 DB에 집계 함수 추가 필요), 마지막 페이지를 넘는 page 요청은 500.
- (추가) 지지대 통계는 행을 읽지 않고 Revision별 건수만 병렬로 묻는다(`_count_stats`, 2.2→1.2초, 값 동일). 새 Revision이 생기면 `COUNT_REVS`에 추가해야 빠른 상태가 유지된다(빠져도 합 불일치로 전체 읽기를 해 값은 맞다). PostgREST 집계 함수는 이 프로젝트에서 막혀 있다.
- (추가) 마지막 페이지를 넘는 page 요청의 500(PGRST103)은 빈 목록과 전체 건수를 돌려주도록 고쳤다.

## 2026-12-28 DW-037-1 C01C 등록
- `Raw File/CCP-W-B035-PI-140-DW-037(1OF1)-REV_C01C.pdf`를 `CCP-W-B035-PI-140-DW-037-1_C01C.pdf`로 바꿔 Cloudinary `IPCS_Drawing/DW/Small`에 올리고 dwg_iso id 6872로 등록했다(`scripts_tmp/register_dw037_c01c_20261228.py`, 로그 `Reports/dw037_c01c_register_261228_191659.json`). 발행일 2026-12-28(개정표와 같음).
- 이전 C01B 행 제목은 `PDEMI`로 오타인데, 신규 행은 도면대로 `DEMI`로 넣었고 C01B 행은 고치지 않았다.
- ipcs-control JM 비교: PDF 원형 번호는 1~12·15~24·27~37(33건)이라 JM 1~37 중 13·14·25·26이 C01C에서 빠졌다(육안 판독). 사용자가 SQL Editor에서 4건을 삭제했고 백업은 `construction.joint_master_bak_dw037_20261228`(RLS 켬)에 있다.

## 2026-12-29 Raw File ISO 38건·PID 2건 등록, Joint Master 현황
- 스크립트 `scripts_tmp/register_raw_20261229.py`, 로그·이전 PDF 백업 `Reports/raw_register_261229_215318/`. 발행일은 등록일 2026-12-29(신규 행만).
- 신규 Revision 15건(dwg_iso id 6873~6887): DW-037-1 C03, B111 IG-034-2 C03, B112 IG-034-1 C03B·IG-034-2 C03A, IA-045-2 C03, FG-120-2·121-2 C03, 그리고 IG-036 1·2(B111·B112·B221·B222) 8건은 DB에 없던 신규 도면(C01, system GT MISC, Small). 파일명은 `{번호}-{시트}_{Rev}.pdf`로 바꿔 올렸다.
- line_no·title은 PDF 글자에서 읽었다. IA-045-2 title은 PDF값(`…RINGMAIN TO GT IPB #11`)이 C01A 행(`…RINGMAIN`)과 다르고, B111 IG-034-2는 이전 행 title에 줄바꿈이 있어 PDF값을 썼다.
- DW-037-1은 파일명이 `REV_C03`이고 개정표 날짜 29.12.26이라 C03 신규로 등록했다. 어제(12-28) 등록한 C01C 행(id 6872)은 이번 PDF 개정표에 없는 Revision이라 확인이 필요하다(삭제하지 않음).
- 같은 Revision 23건은 Revision·발행일 변경 없이 Cloudinary 같은 public_id에 덮어쓰고 file_link만 새 버전으로 갱신(id 6847~6849·6852~6871). PID 2건(CCP-PW-B035-PR-007 id 1, B046-PR-007 id 8)도 Revision·발행일 유지하고 PDF·링크만 교체. 받은 파일이 로컬과 바이트 단위로 같음을 건마다 확인(실패 0).
- Joint Master 현황 `Reports/ISO_revision_JM_20261229.xlsx`(Drawings·JointMaster 시트, 38도면 452조인트, 스크립트 `scripts_tmp/jm_status_20261229.py`). JM rev가 새 Revision보다 낮은 7도면(DW-037-1, IG-034-2 B111, IG-034-1·2 B112, IA-045-2, FG-120-2·121-2)은 ipcs-control 자동 rev-sync가 맞춘다. IG-036 8건은 JM 조인트가 아직 없다. JM은 읽기만 했고 수정하지 않았다.
- (추가) 사용자 지시로 DW-037-1 C01C 행(id 6872)과 Cloudinary `_C01C` PDF를 삭제해 C03(id 6873, 발행일 2026-12-29)만 남겼다(백업 `Reports/dw037_c01c_removed_261229/`, 스크립트 `scripts_tmp/merge_dw037_c01c_into_c03_20261229.py`). JM의 DW-037-1 33조인트는 rev C01C 그대로이며 자동 동기화가 C03으로 맞춘다(12-28에 JM 13·14·25·26 삭제한 것은 그대로).

## 2026-12-30 전체 점검
- 운영 URL 점검 시점에는 전 API 200(0.5~1.3초)이라 서버 장애는 재현되지 않았다. Render 계정(MCP)에는 ipcs-drawing 서비스가 보이지 않아 운영 로그는 못 봤다.
- 수정 1: `_audit`가 한 번의 네트워크 오류로 `_audit_cols[table]=False`를 영구 기억하던 것을, 칸 없음(APIError)일 때만 기억하도록 바꿨다.
- 수정 2: `per_page` 상한을 PAGE(1000)로 제한했다.
- 수정 3: 프론트 `AbortSignal.timeout/any`는 Chrome 116·Safari 17.4 미만에 없어 모든 조회가 TypeError로 실패한다. `requestSignal()`로 직접 구현했다. 해당 API를 지운 상태로 시험해 통과했다.
- 남은 것: upload_valve_data.py에 옛 anon key가 하드코딩돼 있다(RLS로 이미 차단된 키, 일회성 스크립트). 삭제는 요청 때 한다.
