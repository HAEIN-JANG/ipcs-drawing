# Checklist — 전체 코드 점검 개선 1~4절 적용 (2026-09-27)

Plan: 2026-09-27 전체 점검 보고서(ipcs-control·ipcs-material 형식)의 개선안을 "전부 적용". 4절 ⑤·⑥(control·material DB 연계)은 다른 Supabase 프로젝트 키가 필요한 새 외부 접근이라 사용자 확인 후 진행. 운영 DB 쓰기 시험은 dry-run 위주로 하고, 실제 쓰기는 값이 바뀌지 않는 경로로만 확인.

## 1절 (로직, 높음)
- [x] ① 탭별 Export/Print (Support·Valve·Speciality·PID·Marked PID)
- [x] ② 업로드는 값이 있는 칸만 upsert (file_link·빈 칸 덮어쓰기 방지)
- [x] ③ 검색어의 쉼표·괄호·따옴표가 조회를 깨지 않도록 처리
- [x] ④ 헤더 통계를 최신 도면 기준 + Revision 분포 전체 + PDF 연결률
- [x] ⑤ 쓰기 API 보호 — WRITE_PASSWORD 환경변수가 있을 때만 활성 (설정은 사용자)

## 2절 (로직, 중간)
- [x] Sync Links를 바뀐 행만 갱신(전체 NULL 초기화 제거) + 6개 탭 공용 함수
- [x] Revision 없는 파일명은 최신 Revision 행에만 연결
- [x] PID·Valve·Speciality·Marked PID 업로드 id를 기존 행 매칭 + max(id)+1로 통일 (`_apply_upload`)
- [x] `/api/cache/clear` 추가, 보조 스크립트 끝에서 호출
- [x] 신규 도면 issued_date 비어 있으면 등록일(오늘)
- [x] 필터 목록 캐시: 링크 동기화 때는 유지, 시작 시 백그라운드 선계산
- [x] pandas 제거 → openpyxl/xlsxwriter

## 3절 (메뉴·화면)
- [x] Support Revision 필터 (실제 값에서 추출)
- [x] Support Type 필터가 괄호 없는 `GS-1…`도 포함
- [x] Export에 Remark·PDF Link 칸
- [x] UI 문구 영어 통일 (토스트·업로드·Print·Sync 메시지)

## 4절 (범위 확장)
- [x] ① Revision 이력 보기 (ISO·Support)
- [x] ② Data Health 화면 (카드 + Excel) → 2026-09-28 사용자 요청으로 삭제
- [x] ③ 업로드 미리보기 (dry-run: 신규·개정·변경·변경없음)
- [x] ④ 발행 대장 Excel (기간별 신규·개정) → 2026-09-28 사용자 요청으로 삭제
- [ ] ⑤ ipcs-control 연계 — 사용자 확인 필요 (새 DB 접근)
- [ ] ⑥ ipcs-material 연계 — 사용자 확인 필요 (새 DB 접근)
- [x] ⑦ 수정 이력(updated_at/updated_by) — 칸이 있을 때만 기록, SQL 전달 (SQL 실행은 사용자)

## 마무리
- [x] 로컬 서버 + 브라우저로 전 탭 확인, 콘솔 오류 0
- [x] semantic commit (push는 finish 때 — 아직 안 함)

---

# Checklist — 해상도 대응 (2026-09-27)
- [x] 1920/1600/1366/1280/1024px × 6개 탭 가로 넘침 실측 (수정 전 1366px ISO 458px 등)
- [x] 칸 고정 min-width 제거, 짧은 칸 고정·긴 칸 줄바꿈, 머리글 줄바꿈 허용
- [x] 1600/1440/1280/1100px 단계별 여백·사이드바·버튼 라벨 조정
- [x] 헤더 높이 자동(Revision 칩 여러 줄 시 숫자 잘림 방지)
- [x] 재측정: 전 해상도·전 탭 가로 넘침 0, 콘솔 경고 0
- [x] 커밋 (push는 finish 때)

## 2026-11-30 Raw File/Drawing 신규 Revision 등록
- [x] PDF 51개 분석 (표제란 번호·Rev·라인 크기, DB·Cloudinary 대조)
- [x] ISO 파일명 {drawing_no}_{rev}.pdf 로 변경 (51)
- [x] Cloudinary 업로드 49 (ISO 47, Support 2)
- [x] dwg_iso 47행, support_master 2행 INSERT, 최신 VIEW·링크 검증
- [x] 11-19 등록 WD-026~029 C03의 title·line_no 정정
- [x] WD-026~029 C03 PDF 교체 (Revision 동일, file_link 갱신)

## 2026-12-08 로딩·먹통 수정
- [x] 로딩 막 제거
- [x] 요청 경합·Export·캐시 문제 수정, 재현 시험 통과
- [x] 최적화·finish 후 push
- [ ] Render Start Command 변경(사용자)

## 2026-12-12 P&ID·ISO DB 갱신
- [x] P&ID 14건 번호·PDF 이름 변경, 링크 검증
- [x] P&ID DW·FO·N2 PDF 교체
- [x] ISO 7건 업로드·등록, 최신 VIEW·링크 검증
- [x] LN-051 C01A 제목 정정

## 2026-12-16 N2 Test Package
- [x] 흐름 표시·Tag·BL 마킹
- [x] Cloudinary 업로드, test_package_master 등록, 운영 조회 확인

## 2026-12-18 개정 ISO 18건
- [x] 파일명 변경, Cloudinary 업로드
- [x] dwg_iso 18행 INSERT, 최신 VIEW·파일 일치 검증

## 2026-12-19 속도 점검
- [x] 운영 응답·DB 조회 시간 측정
- [x] 필터 중복 조회 제거, 동시 조회·캐시 시간 조정, 전후 결과 비교
- [ ] 배포(push 인증 해결 필요)
- [x] 지지대 통계 건수 조회 방식, 페이지 초과 500 오류 수정

## 2026-12-30 전체 점검·최적화
- [x] app.py·index.html 전체 읽기, 운영 URL 응답 측정(전부 200, 0.5~1.3초)
- [x] 수정 이력 기록이 일시 오류로 꺼지는 문제, per_page 상한, 구형 브라우저 AbortSignal 문제 수정
- [x] 로컬 전 탭·API·Export·Print 확인, 콘솔 오류 0
- [x] 커밋·push
