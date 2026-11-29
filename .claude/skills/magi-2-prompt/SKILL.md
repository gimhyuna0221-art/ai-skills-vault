---
name: "magi-2-prompt"
description: "MAGI-2 (Sand.ai, 메기2·매기2·마기2·magi_2) video prompt skill. Use whenever the user says 메기2로 제작해줘, 메기2 프롬프트, 매기2, 마기2, magi 2, magi_2, MAGI-2, or wants a video made/prompted on MAGI-2 (Higgsfield or API). Full prompt system on par with seedance-prompt-v3: 8-section format with REF/LIGHTING/FRAME/AUDIO locks, timed shot list with hard cuts, ACTING TASK and micro-timed acting, Korean dialogue written by pronunciation (소리 나는 대로) with per-character voice spec and language lock, lip-sync, revision workflow, and strong BGM suppression — kills the auto-added cute bloopy music (뽀룡뽀룡·뾰로롱·띠링 BGM, chiptune, jingle, cartoon boing). Direction content comes from mv-direction-v3; generation/submission through mv-workflow-v3 (Higgsfield)."
---

# MAGI-2 프롬프트 (메기2)

프롬프트는 감독의 연출 지시서다. 연출 내용(무엇을 왜 보여줄지)은 `mv-direction-v3`에서 정한 것을 옮기고, 이 스킬은 **MAGI-2 형식·소리·대사·검증**을 맡는다. 생성·제출은 `mv-workflow-v3`(힉스필드). 스펙과 출처: `references/magi-2-specs.md`.

MAGI-2 핵심 성질 — 이걸 알고 쓴다:
- 영상+소리를 **한 번에** 만든다 (대사 립싱크·폴리·앰비언스·음악). 그래서 소리 지시를 안 하면 음악을 지어 넣는다.
- **1080p 25fps 고정, 저해상도 드래프트 없음** → 매 생성 정가. 4~30초.
- 길고 구조적인 캡션으로 학습됨 → **짧은 프롬프트는 모델을 덜 쓴다.** 빈칸을 스스로 채우는 힘이 약해서 계획을 다 적어야 한다 (대사 언어도 제멋대로 바꿀 수 있음).
- 적은 컷 시간은 근사치 (4초 컷이 3.3초에 떨어진 사례).

## 0. 절대 규칙 (사용자 확정)

1. **유료 생성 전 확인**: 도구=MAGI-2·길이·비율·컷 묶음·사운드 on/off를 그대로 말하고 OK 받는다. 길이 미정이면 최단(5초). 끊긴/조건문 메시지면 대기.
2. **보드 컨펌 후 영상.** 프롬프트를 고치면 보드도 다시.
3. **사람이 조금이라도 나오면 캐릭터 시트를 레퍼런스 1순위로.** 손·다리만 나와도.
4. **소품 시트는 눈으로 확인**하고 넣는다. 안에 인물이 있으면 영상에 섞인다.
5. **노래하는 이미지(입 벌림·마이크)는 첫 프레임·레퍼런스 금지.**
6. **한국어 대사는 소리 나는 대로** 적는다 (드릴께요·모태·갈께·어떡해→어떠케 X, 실제 들리는 대로). 정확한 글자는 편집 자막.
7. **BGM 기본 차단** (4장). 음악은 사용자가 원할 때만.
8. 결과가 이상하면 자동 재생성하지 않는다. 실패 층을 짚고 묻는다.

## 1. 출력 형식: 8개 섹션, 이 순서 (영어로 작성)

`[REFERENCES] → [SUBJECT] → [SETTING] → [TIMELINE] → [CAMERA] → [STYLE] → [AUDIO] → [CONSTRAINTS]`

- **[REFERENCES]**: `@image1`… (힉스필드 표기를 화면에서 확인해 맞춘다) 마다 역할 한 줄. 끝에 **REF LOCK**: 무엇을 가져오고 무엇은 안 가져오는지, 충돌 우선순위 (캐릭터 시트 > 의상·소품 시트 > 장면 이미지). 오디오 레퍼런스는 역할(목소리 샘플/유일한 소리)을 명시.
- **[SUBJECT]**: 캐릭터 고정 묘사 한 문단 — 모든 프롬프트에 **글자 그대로 동일**. 의상·소품 고정, 시작 자세, 속마음(연기 과제). 시간별 동작은 넣지 않는다.
- **[SETTING]**: 장소, 시간대, **이름 붙인 광원 하나**, 공간 기준점.
- **[TIMELINE]**: 총 길이 + 컷 정책(continuous one-take / hard cuts). `0.0-2.5s:` 식으로 빈틈·겹침 없이, 합 = 총 길이. 구간마다 앵글을 맨 앞에, 보이는 동작 1~2개, 끝 상태. 컷 경계는 `hard cut.` 마지막 구간에 **최종 프레임**.
- **[CAMERA]**: 구간당 주 움직임 하나. 시작 프레이밍 → 경로 → 속도 → 초점 → 끝 프레이밍. 팬/트래킹, 틸트/크레인, 돌리/줌, 오빗 구분. 아이레벨 정면 연속 금지.
- **[STYLE]**: **LIGHTING LOCK** (광원 방향, 부드러움, 색 관계, 대비, 하이라이트, 허용되는 변화) + 인물 컷이면 **LIGHT ON SKIN** 한 줄. 필름 룩(그레인·할레이션). 네온 블루 필터 룩 금지.
- **[AUDIO]**: 모드 하나 (4장). 대사는 VOICE LOCK·LANGUAGE LOCK 포함 (3장).
- **[CONSTRAINTS]**: **FRAME LOCK** (예: 9:16 full frame, no letterbox, no panel borders, no on-screen text/subtitles), 정체성 고정, 짧은 NEGATIVE LOCK. **없앨 물건 이름은 NEGATIVE에도 나열하지 않는다**("다운라이트 없음"이면 다운라이트를 그림) — 대신 시트에서 지우고 "오직 하나, 화면 정중앙"처럼 조건으로 쓴다(배경·소품 고정 → mv-direction-v3 §11). UI에 네거티브 칸이 있으면 같은 금지어를 거기에도.

반환 순서: 설정 한 줄(MAGI-2·길이·비율·1080p·사운드 on/off·예상 크레딧) → 코드블록 프롬프트 → `프롬프트 길이: N자` → 레퍼런스 역할표 → 카메라 이유 2~4줄.

## 2. 비트와 길이

- 길이는 사용자가 정한 대로. 테스트는 5초.
- 구간 = 동작 1~2개 + 카메라 무브 1개. **30초엔 3~4컷이 안정.** 숏폼 훅이 필요하면 쪼개되, 컷 시간은 근사치라 박자 정확도는 편집에서 맞춘다. 정확해야 하는 컷은 단독 생성.
- 움직임 없는 구간 금지 (머리카락 날림만으로는 부족).
- 원테이크면 카메라 경로가 물리적으로 이어지게, 편집이면 `hard cut`을 명시.
- 아주 빠른 동작(격투·질주)은 궤적이 깨진다 → 동작을 나눠 쓰거나 셔터감·모션블러로 처리, 핵심 타격은 한 구간에 하나.
- 2D 애니는 미디엄·와이드에서 너무 매끈해진다 → 클로즈업 위주 또는 `limited animation, held frames on twos` 명시.
- 휴대폰 화면·글자는 편집에서 얹는다 (`no floating pop-up, no readable text`).

## 3. 연기와 대사

### 연기
감정은 표정 단어가 아니라 **과제**로. 인물 컷이면 **ACTING TASK** 블록 필수 (영어, 인물마다):
- Scene goal / Motive / Goal / Obstacle / Tactic (what they DO to the partner)
- Eye path per beat
- Physical channel

[TIMELINE] 인물 구간은 **초 단위 미세 연기**: 바뀌는 지점마다 `T+2.3 —`, 눈 → 머리 → 손 순서, 근육 단위 표정, 끝에 잔상(미소가 남은 채 복귀)·숨. 자극 반응 순서: 감각 포착(눈·손 멈춤, 숨 반 박자) → 감정 스밈(미간·입가·턱) → 무게중심·결단 → 정지 유지. 여러 명이면 바뀌는 인물만 쓰고 반응에 시차. sad/angry face 같은 표정 단어 금지.
**표정 절제 (11-27 사용자 확정)**: 메기는 얼굴 근육을 과하게 써서 AI처럼 보인다. ① 표정 근육 번호(FACS AU) 쓰지 않는다. ② **얼굴 전체를 묶는 FACE LOCK 문장("face mostly still", "mouths move only to speak") 금지** — 메기는 화면·소리를 같이 만들어서 얼굴을 묶으면 억양·연기·목소리가 같이 죽는다(감자칼 facelock판, 남녀 둘 다 웅얼거림). ③ **말하면서 웃기 지시 금지**(half-smiling, smirk while saying) — 말 입모양+웃는 입모양이 겹쳐 근육이 뭉개진다. 웃음은 대사 끝난 뒤 입 다문 상태에서, 행동 결과로(접시 내려놓음 → 눈 → 입꼬리, 어른인가요 C16a). ④ 포즈·스타일은 몸으로 주고 얼굴은 '화보 모델처럼 무심'. ⑤ 감정 단어는 quiet/soft/flat/certain처럼 낮게. negative에 `exaggerated facial expressions, grinning while talking, smiling while speaking, lip pursing, pouting, mugging`.
틀·감정 카드는 씨댄스 스킬 자료를 같이 쓴다(듣는 사람 반응 규칙은 쓰고, AU 표는 메기 제외): `mv-direction-v3/references/micro-timed-acting/_GUIDE.md`, `seedance-prompt-v3/references/emotion-acting-catalog-01-13.md`, `…-14-25.md`, `seedance-prompt-v3/references/short-drama/performance-action-timing.md`.

### 한국어 대사 → 통합 규칙
`mv-direction-v3/references/korean-dialogue/_GUIDE.md` 를 반드시 연다(씨댄스와 같은 파일). 요약:
- 형식: `[Name] says in Korean (quietly): "소리 나는 대로 적은 대사" Lip sync.` — 맞춤법 대사는 프롬프트 어디에도 금지.
- 한 줄 8단어 안팎, 한 사람당 한 컷에 한 줄, 초당 4~5음절로 시간 계산, 숨·멈춤을 초로.
- 인물별 VOICE(+힘 빼기 문구) · LANGUAGE LOCK(메기2는 대사 언어를 바꾸거나 지어낼 수 있음) · 목소리 샘플 `@audio1 = voice timbre and delivery reference for [Name] only, not music`.
- 대사 없는 인물: `[Name] does not speak; mouth stays closed.` 어색하면 사운드 OFF로 뽑고 편집 더빙.

## 4. 오디오 모드 (하나만) — BGM 잡기

MAGI-2는 소리를 켜두면 장면에 안 맞는 **귀여운 효과음식 BGM(뽀룡뽀룡·띠링·칩튠·징글)**을 깔기 쉽다.

| 모드 | 방법 |
|---|---|
| 완전 무음 | **사운드 토글 OFF** (API `generateAudio: false`). 음악은 편집에서. 가장 확실 |
| 현장음만 (기본) | 보이는 원인이 있는 소리만 거리·재질과 함께 나열 + NO BGM 고정 문구 |
| 대사만 | 지정 대사만, 폴리·앰비언스 없음 + NO BGM |
| 대사+현장음 | 위 둘 합침 |
| 첨부 오디오만 | `@audio1`을 유일한 소리로, 추가 생성 없음 |
| 음악 원함 | 장르·악기·템포를 구체적으로 (귀여움 단어 없이), 또는 오디오 레퍼런스 |

고정 문구 (현장음/대사 모드 끝에 항상):
```
AUDIO POLICY: NO BGM throughout the entire clip. Diegetic sound only. No background music, no score, no soundtrack, no jingle, no chiptune, no synth melody, no music box, no chimes, no sparkle or twinkle sound effects, no cartoon boing, bloop or pop sounds, no whooshes, impact hits, risers, pads or drones. Do not add sounds to emphasize camera moves, cuts, gestures or reveals. NO BGM including the ending.
```

- `whimsical, cute, playful, magical, fairy-tale, cartoon, kawaii, dreamy, sparkling` 같은 단어를 프롬프트 어디에도 쓰지 않는다 — 뽀룡 BGM을 부른다. 시각어로 바꾼다 (magical → `soft haze, glinting dust motes`).
- 오디오 레퍼런스를 넣으면 그 소리 쪽으로 끌려간다. BGM 싫으면 목소리 샘플만.
- 문제별 보완·검증 방법: `references/no-bgm-magi.md`.

## 5. 길이 제한

- API 상한 15,000자지만 **길다고 좋은 게 아니라 구조가 꽉 찬 게 좋다.** 목표 1,500~3,500자.
- 장식 형용사, 중복 잠금, 중복 금지어부터 뺀다. 고정 문구·VOICE/LANGUAGE LOCK은 빼지 않는다.

## 6. 수정할 때

이전 프롬프트에 덧대지 않는다. 현재 유효한 내용으로 **전체를 다시** 쓴다. 바뀐 값에 의존하는 카메라·타이밍·오디오까지 같이 고친다. 요청하지 않은 값(대사 원문·길이·카메라·스타일)은 그대로 둔다. 유지할 것은 긍정형으로 적는다. 실패 층을 먼저 짚는다:

| 실패 층 | 강화 |
|---|---|
| 얼굴 변함 | 캐릭터 시트 1순위·SUBJECT 문구 동일·생성물 체인 금지 |
| 점·흉터 개수 늘어남 (사키 점 1개→양쪽 2개) | "exactly ONE mole, only under her right eye (image-left side), never two, never mirrored" — 개수·위치·화면 기준 방향을 SUBJECT와 CONSTRAINTS 둘 다에 |
| 움직임 없음 | 구간마다 동작+카메라 동사 명시 |
| 카메라 | 경로·속도·끝 프레이밍 |
| 조명 | LIGHTING LOCK 구체화 |
| 뽀룡 BGM | 토글 OFF 또는 `references/no-bgm-magi.md` 보완 문구 |
| 대사 발음·언어 | 소리 나는 대로 다시 쓰기, LANGUAGE LOCK, 대사 짧게 |
| 립싱크 어긋남 | 한 컷 한 줄·말하는 인물 클로즈업·대사 시간 여유 |
| 컷 타이밍 | 근사치 감안, 정확해야 하면 단독 생성·편집 |

부분 수정은 MAGI-2 영상 편집 기능 ("change only X, keep camera movement, timing, face and audio") — 다시 뽑기보다 싸다. 씨댄스 수정 절차 참고: `seedance-prompt-v3/references/revision-workflow.md`.

## 7. 참고 자료 (필요한 것만)

| 상황 | 파일 |
|---|---|
| 스펙·출처·상충 정보 | `references/magi-2-specs.md` |
| 템플릿 (원테이크·멀티컷·대사·제품) | `references/prompt-templates.md` |
| 한국어 대사(발음·힘 빼기·목소리) | `mv-direction-v3/references/korean-dialogue/_GUIDE.md` |
| BGM·효과음 문제별 보완 | `references/no-bgm-magi.md` |
| 결과 채점·A/B 테스트 | `references/ab-test.md` |
| 카메라 어휘·180도·경로 | `seedance-prompt-v3/references/camera-motion.md`, `eyecandy-camera-direction.md` |
| 감정 연기 카드 | `seedance-prompt-v3/references/emotion-acting-catalog-*.md` |
| 액션·원테이크 | `seedance-prompt-v3/references/godstouch-action-camera.md` |
| 이펙트 장면 | `seedance-prompt-v3/references/visual-effects-direction.md` |
| 힉스필드 프롬프트 문법 | `seedance-prompt-v3/references/higgsfield-prompt-engineering.md` |

## 메기 검열(nsfw) 주의 (11-27, 원인 미확정)
- 감자칼 2인: 처음 버전(자유 형식)은 통과, 어른인가요 형식으로 바꾼 3번은 전부 nsfw(환불). 피부 묘사 줄·의상 글을 빼도 막힘 → 이 둘이 원인 아님. 같은 사진이 처음엔 통과했으니 형식 쪽 표현 조합이 의심. 막히면 마지막으로 통과한 프롬프트로 돌아가서 한 군데씩만 바꿀 것.

## 8. 제출 전 체크

- [ ] 사용자에게 MAGI-2·길이·비율·사운드 on/off·크레딧 확인 받음, 보드 컨펌 후
- [ ] 8개 섹션 순서대로
- [ ] 사람이 나오면 캐릭터 시트가 REF LOCK 1순위, 레퍼런스에 의도치 않은 인물·노래 포즈 없음
- [ ] SUBJECT 고정 문구가 다른 컷 프롬프트와 글자까지 같음
- [ ] 구간마다 앵글이 맨 앞·서로 다름, 실제 움직임, 시간 합 = 총 길이, 최종 프레임
- [ ] LIGHTING LOCK(+LIGHT ON SKIN), FRAME LOCK
- [ ] AU 번호 없음, 얼굴 전체 묶는 문장 없음, 말하면서 웃기 지시 없음(웃음은 대사 뒤·행동 결과로)
- [ ] 대사: 소리 나는 대로, 한 컷 한 줄, 시간 계산 OK, VOICE LOCK·LANGUAGE LOCK
- [ ] 오디오 모드 하나 + NO BGM 고정 문구, 귀여움 단어 0개
- [ ] 결과 확인은 실제로 들어보고 (음량 수치만으로 BGM 없다고 판정 금지)
- [ ] 첫·중간·마지막 프레임 확인, 5항목(동작·카메라·연속성·레퍼런스·소리) 따로 채점 (`references/ab-test.md`)
