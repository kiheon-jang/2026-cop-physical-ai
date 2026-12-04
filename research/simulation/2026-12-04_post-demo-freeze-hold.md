# 동결 유지 (신규 시뮬 작업 없음) — 2026-12-04 (금, 시연 D+34)

## 한 일
- 드라이버 결과 문서화: STAGE=완료/유지, `episodes_rs232` 100ep · 최종 성공률 0.6 (목표 0.50). 재수집·재학습·재측정 없음(드라이버 담당).
- 로드맵 잔여 `[ ]` 확인. **오늘 시뮬로 수행할 항목 없음**, 코드·MJCF 변경 없음.
  - 169 Orin 배포 / 나머지 보류·이관·외부 의존: 규칙상 건너뜀.
  - 985 pptx 활동현장 이미지: `site_image:` 사용자 입력 대기. `[ ]` 유지.
  - 991 리허설: 사람이 하는 작업. 시뮬 대상 아님. `[ ]` 유지.
- 동결 무결성 + 렌더 재측정(비파괴).

## 검증

| 항목 | 값 |
|---|---|
| `data/episodes_rs232/meta/info.json` | 3177 B · Sep 16 17:12 |
| 모델 락 `act_rs232_sim/epoch_0041/model.safetensors` | 335,947,896 B · Sep 18 02:42 |
| 마커 | target=`data/episodes_rs232`(`.next` 없음) · `logs/cop_trained_on.marker`=`episodes_rs232:1789546321` · `logs/cop_measured.marker`=`episodes_rs232:1789666953` |
| `research/simulation/inference_progress/rollout_summary_rs232.json` | success_rate 0.6 · full_rate 0.5 · measured_at 2026-09-18T23:02 |
| sim sanity `sim/assets/rs232_unplug_scene.xml` | nq=7 nu=6 ncam=3 · MuJoCo 3.8.0 |
| Renderer 240×320 | **15.90 / 14.95 / 14.96 ms/frame** (부하 2.32/2.03/1.92) |

무결성 항목은 12-03과 모두 같다. 렌더는 첫 세트 15.90ms가 기준선(14.4~15.0ms)보다 0.9ms 높고, 2·3세트는 기준선 상단이다. 부하가 12-03(2.1)보다 조금 높은 2.3이었다. 한 세트만 벗어났으므로 회귀로 보지 않는다. 내일도 15ms를 넘으면 다시 본다.

측정 조건: warmup 5 뒤 50프레임 × 3세트, 정지 상태, camera 0. 11-13~12-03과 같은 방식. 측정 스크립트(`logs/simtest_20261204_render.py`)는 실행 후 삭제했다.

스크린샷은 없다(시각 산출물 불변). 이 문서는 동결 상태 확인이며 성공률 재추정이 아니다.

## 다음 단계와의 연결
- 시뮬 실행 가능 `[ ]` 0개 상태가 이어진다. 다음 사이클은 **사용자 결정**: 12월 로드맵 신설 후 `logs/cop_dataset_target.next` 전환, 또는 마커 삭제로 재수집.
- 시연(10-31) 실시 여부·991 리허설 결과는 저장소에 기록이 없다. 사용자 확인 후 체크한다.
- 사용자 확인(이월): 11-29~12-01 야간 크론 미실행 원인. 오늘 `uptime` 16일 → 재부팅 없음 유지.
