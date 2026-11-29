# MAGI-2 BGM·효과음 잡기

MAGI-2는 영상과 소리를 한 번에 만들고, 소리 지시가 비면 음악을 지어 넣는다. 특히 장면에 안 맞는 **귀여운 효과음식 BGM(뽀룡뽀룡·띠링·뾰로롱·칩튠·징글)** 이 잘 붙는다. 아래 문구는 씨댄스용 NO BGM 규칙(seedance-prompt-v3/references/no-bgm-audio-control.md)을 MAGI-2에 맞춘 것이며 **MAGI-2에서 아직 검증되지 않았다**. 결과로 확인하고 이 파일을 고친다.

## 1순위: 토글

소리가 전혀 필요 없으면 **사운드 OFF**. 프롬프트로 막는 것보다 확실하고, 음악은 편집에서 얹는다.

## 고정 문구 (현장음/대사 모드)

```
AUDIO POLICY: NO BGM throughout the entire clip. Diegetic sound only.
AUDIO: Only sounds directly caused by visible actions and the environment: [소리 원천, 거리, 재질 — 예: close soft footsteps on wet stone, distant faint traffic, cotton sleeve rustling]. No background music, no score, no soundtrack, no jingle, no chiptune, no synth melody, no music box, no chimes, no sparkle or twinkle sound effects, no cartoon boing, bloop or pop sounds, no whooshes, impact hits, risers, pads or drones. Do not add sounds to emphasize camera moves, cuts, gestures or reveals. NO BGM including the ending.
```

대사만: `AUDIO: NO BGM. Only the specified spoken dialogue. No foley, no ambience, no music, no sound effects.`
첨부 오디오만: `AUDIO: Use @audio1 as the sole and complete audio. Generate no additional audio of any kind.`

## 뽀룡 BGM을 부르는 단어 — 쓰지 않는다

whimsical, cute, playful, magical, fairy-tale, fairytale, cartoon, kawaii, dreamy, sparkling, twinkling, enchanted, bubbly, toy-like, adorable

시각어로 바꾼다: magical → soft haze, glinting dust motes / dreamy → soft diffusion, low contrast / sparkling → small specular highlights / cute → small, round, soft-edged

## 문제별 보완

| 들린 것 | 추가 |
|---|---|
| 뽀룡·띠링 효과음 BGM | No cute melodic sound effects, no chime or bell tones, no plucked synth notes. |
| 칩튠·8비트 | No 8-bit or chiptune sounds, no game sounds. |
| 오르골·자장가 | No music box, no lullaby, no glockenspiel or celesta. |
| 카메라 이동에 슈웅 | No whoosh or camera-movement sounds. |
| 등장에 쿵 | No impact hits, bass drops or emphasis sounds. |
| 컷 전환음 | No transition sounds, sweeps, risers or stingers. |
| 낮게 깔린 음 | No ambient pads, drones, tone beds or underscore. |
| 허밍·휘파람 | No humming, singing or whistling. |
| 웃음·관객 반응 | No laugh track, no crowd reactions. |

네거티브 칸이 있으면: `background music, score, jingle, chiptune, cute sound effects, bloop, boing, twinkle chime, music box, whoosh, riser`

## 확인

결과는 **직접 들어보거나** 오디오를 이해하는 도구로 확인한다. 오디오 트랙 존재·음량 수치만으로 BGM 없다고 판정하지 않는다. 듣지 못했으면 "청취 미검증"으로 보고. BGM이 섞였으면 재생성 전에 먼저 묻는다 — 편집에서 음소거하거나 스템 분리하는 게 싸다.

## 검증 기록
- 2026-11-25 엘프 5초 (tests/test02_elf_5s.txt, 사운드 ON): 스펙트럼상 지속 음정 라인 없음 = BGM 없음으로 보임. 대사 구간 외엔 숨·잎·물소리 수준. 사용자 청취 확인 전.
