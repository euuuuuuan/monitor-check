# 화면 검수 도구 (Monitor Check)

PC 모니터와 휴대폰·태블릿 화면을 **반품 기한 안에** 점검하고 결과를 남기는 단일 HTML 도구입니다.
설치·계정·외부 요청 없이 동작하며 결과는 현재 브라우저에만 저장됩니다.

**▶ 바로 사용: https://euuuuuuan.github.io/monitor-check/**

## 검사 모드

페이지 상단에서 검사 대상을 전환합니다. 두 모드의 진행 결과와 날짜는 서로 섞이지 않습니다.

- **PC 모니터 — 14단계:** 불량화소, 빛샘, RGB·혼합색, 회색 균일도, 그라데이션,
  격자, 텍스트, 움직임
- **모바일 — 15단계:** PC 공통 패턴에 OLED 5% 저계조, 가장자리·노치 안전영역,
  손가락으로 칠하는 12×18 터치 격자를 추가
- **수동 점검 각 6개:** PC는 케이블·포트·USB-C PD·외관·발열·보증, 모바일은
  멀티터치·밝기·가변 주사율·회전·보호필름·번인 정책

기존 `monitor-check-v2` PC 기록은 첫 실행 때 `monitor-check-v3`의 PC 모드로 자동 이전됩니다.

## 언어

총 13개 언어를 지원하며 선택 언어는 이후 방문에도 유지됩니다.
첫 브라우저 언어가 지원되지 않아도 브라우저 선호 언어 목록에서 가장 앞선 지원 언어를 자동 선택하며,
판정 카드의 진행 상태까지 선택 언어로 표시합니다.

- 한국어, English, 日本語, 简体中文, हिन्दी, Español, Français
- العربية, বাংলা, Português, Русский, اردو, Bahasa Indonesia

[Ethnologue 28판의 총사용자 수 상위 10개 언어](https://stg.ethnologue.com/faq/)를 모두 포함하고,
한국어와 주요 동아시아·동남아시아 기기 시장을 위한 일본어·인도네시아어를 더했습니다.
아랍어와 우르두어는 페이지 방향까지 RTL로 전환됩니다.

## 자동으로 확인하는 것과 확인할 수 없는 것

브라우저가 자동으로 확인하거나 보조하는 범위:

- 화면 크기 × `devicePixelRatio`, 전체화면 API, 방향
- `requestAnimationFrame` 기반 주사율 근사값과 프레임 타이밍 편차
- 터치 격자에서 실제 포인터 이벤트가 도달한 216개 영역 집계
- 거친 포인터(coarse pointer) 기기에서 모든 터치 칸이 응답하면 해당 단계를 자동 정상 기록

같은 기기의 웹페이지는 **물리 패널을 다시 촬영하거나 읽을 수 없습니다.** 브라우저가 아는 것은
패널에 보낸 정상 프레임뿐이므로 불량화소, 빛샘, OLED 무라, 번인, 색 편차, 실제 잔상은 사람의
눈 또는 보정된 외부 카메라·계측기가 필요합니다. 남은 빈 터치 칸도 사용자가 건너뛴 것인지 실제
터치 불량인지 다시 훑어 확인해야 합니다.

## 사용법

1. 상단에서 **PC 모니터** 또는 **모바일**을 선택하고 필요하면 언어를 바꿉니다.
2. 화면을 닦고 자동 밝기, HDR, True Tone, Night Shift 같은 자동 보정을 끕니다.
3. PC 모니터는 약 20분 예열하고 브라우저 줌을 100%로 맞춥니다.
4. **전체화면 검사 시작**을 눌러 각 패턴을 `정상` 또는 `문제`로 기록합니다.
5. 모바일 터치 격자는 손가락으로 모든 칸을 칠해 비어 있는 영역을 다시 확인합니다.
6. 브라우저 밖 수동 점검 6개와 반품 일정을 기록한 뒤 결과를 복사해 증거와 보관합니다.

| 키 | 동작 |
|---|---|
| <kbd>→</kbd> / <kbd>Space</kbd> | 다음 화면 |
| <kbd>←</kbd> | 이전 화면 |
| <kbd>P</kbd> / <kbd>1</kbd> | 정상으로 기록하고 다음 화면 |
| <kbd>F</kbd> / <kbd>2</kbd> | 문제로 기록하고 다음 화면 |
| <kbd>H</kbd> | 안내 패널 표시/숨김 |
| <kbd>Esc</kbd> | 검사 종료 |

안내 패널은 패턴 확인을 방해하지 않도록 4초 뒤 사라집니다. 화면을 누르면 다시 표시됩니다.

## 주요 기능

- PC·모바일 모드별 검사 결과, 수동 체크와 반품 날짜 분리 저장
- `정상` / `문제` / `해당 없음` 기록과 중단 지점 이어하기
- 수령일과 판매자 확정 마감일 사이의 안전한 중간 판단일 계산
- 문제 항목을 모은 판정 카드와 현재 언어의 텍스트 보고서 복사
- 키보드·터치 조작, 반응형 레이아웃, 전체화면 미지원 폴백
- 의존성, 분석 도구, 외부 폰트, 서버 전송 없음

## 데이터와 오프라인 사용

언어, 검사 모드, 결과와 날짜는 현재 브라우저의 `localStorage`에만 저장됩니다. 저장소를 내려받아
`index.html`을 직접 열어도 동작합니다.

로컬 서버로 확인하려면:

```bash
python3 -m http.server 4173
```

## English quick start

Choose **PC monitor** or **Mobile** at the top, select a language, then start the fullscreen test.
PC and mobile results are stored separately. Browser diagnostics can estimate resolution, refresh timing and
touch coverage, but physical panel defects still require visual inspection or an external calibrated camera.
Everything runs locally in one dependency-free HTML file.

## License

MIT
