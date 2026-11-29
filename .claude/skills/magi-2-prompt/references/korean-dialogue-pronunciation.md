# 한국어 대사 통합 규칙 (연기 + 발음 + 힘 빼기)

씨댄스·메기2·완 등 **모든 영상 모델에서 한국어 대사가 나오면 이 파일 하나를 따른다.** 연출 스킬 4장(액팅), `seedance-prompt-v3` 3장, `magi-2-prompt` 3장, `wan-prompt` 3장은 모두 여기를 가리킨다. 규칙을 고칠 땐 이 파일만 고친다.

적용 순서: ① 장면 구조(프롬프트 엔진) → ② ACTING TASK(액팅 스킬) → ③ **이 파일**(대사 표기·힘 빼기·목소리·시간) → ④ 초 단위 미세 연기.

## 1. 대사는 소리 나는 대로만 (맞춤법 대사 금지)

영상 모델은 글자를 그대로 읽는다. 맞춤법대로 적으면 발음이 어색해진다. **프롬프트 어디에도(ACTING TASK의 moment-to-moment, 타임라인, 오디오 블록) 맞춤법 대사를 넣지 않는다.** 정확한 글자는 편집 자막에서만. 사용자에게는 원문 대본도 같이 보여준다.

| 현상 | 대본 | 프롬프트 |
|---|---|---|
| 된소리 (ㄹ 뒤 ㄱ·ㄷ·ㅂ·ㅅ·ㅈ) | 드릴게요 / 갈게 / 할 수 있어 | 드릴께요 / 갈께 / 할 쑤 이써 |
| 격음화 (ㅎ + ㄱ·ㄷ·ㅈ) | 못 해 / 잘못했어요 / 좋다 | 모태 / 잘모태써요 / 조타 |
| ㅎ 탈락 | 괜찮아 / 많이 | 괜차나 / 마니 |
| 연음 | 먹어 / 있어요 / 해 봤어 | 머거 / 이써요 / 해 봐써 |
| 비음화 | 먹는 / 있는데 / 합니다 | 멍는 / 인는데 / 함니다 |
| 유음화 | 신라 / 난로 | 실라 / 날로 |
| 구개음화 | 같이 / 굳이 | 가치 / 구지 |
| 이중모음 단순화 | 돼 / 인수인계서 | 대 / 인수인게서 |
| 외래어 된소리 | 사인해 | 싸인해 |

전부 풀어 쓰면 외계어가 된다. 한 줄에 2~3군데만, 모델이 틀릴 곳만 고친다(안녕·진짜처럼 그대로 읽어도 되는 건 둔다). 사투리는 지역을 명시하고 글자도 사투리로.

## 2. 힘 빼기 (발연기 막기)

한국어 기본값은 드라마·광고식 과장 낭독이다(학습 데이터가 드라마·예능·광고·뉴스 위주라고 추정).
- 프롬프트 본문은 영어, 한국어는 대사 따옴표 안만.
- 목소리 줄 끝에 항상: `understated, conversational, half-mumbled, as if talking to a friend, not theatrical, not a dubbing voice, no exaggerated mouth shapes.`
- 대사 괄호 지시는 감정 형용사(sad, angry) 대신 **크기·거리·속도**: `(quietly, almost to herself)`, `(half-whispered, not projecting)`, `(slow, with a pause before the last word)`.
- 감정은 ACTING TASK가 만든다. 대사 줄에 감정을 얹지 않는다.
- 감탄사·웃음·숨은 따옴표 밖 동작으로: `exhales a short laugh through the nose, then says:`
- 문장부호로 호흡: 마침표 = 멈춤, 쉼표 = 짧은 숨, `...`는 피한다(늘어짐).

- **대사 사고 네거티브** (여러 명 대사 장면에 항상): negative에 `speaker confusion, wrong person speaking a line, invented or extra dialogue, emotion resetting between shots` (화자 혼동·임의 대사·감정 초기화). 본문에도 `Each line is spoken only by its own character` 유지.

## 3. 목소리 (VOICE LOCK + LANGUAGE LOCK)

- 인물마다 한 줄: 나이 · 국적 · 성별 · 지역 말투 · 크기 · 질감 · 아닌 것 + 2장 힘 빼기 문구.
  `VOICE EX: a Korean woman in her early 20s, low dry casual Seoul speech, quiet, understated, conversational, half-mumbled, as if talking to a friend, not theatrical, not a dubbing voice, no exaggerated mouth shapes.`
- `LANGUAGE LOCK: all spoken lines are in Korean exactly as quoted. Do not translate, do not switch language, do not add extra words or lines.`
- **나이 톤 주의 (2026-11-27):** `low, dry, deadpan`처럼 낮고 건조한 말만 쓰면 20대 인물에 **아줌마 목소리**가 나왔다(핸드오버 전 여친). 젊은 인물은 정확한 나이 + 음역 + "아닌 것"을 같이: `a young Korean woman, 21 years old, youthful light-to-mid pitch, smooth and clear with a cool chic edge, casual young Seoul speech like a college student; not middle-aged, not a mature or matronly voice, not low or gravelly`. 시크함은 목소리 높낮이가 아니라 말투(지루한 듯, 담담하게)로.
- **모델별 음높이 쏠림 (2026-11-27 핸드오버 비교):** 같은 묘사에서 메기2는 너무 낮게(아줌마), 완 3.0은 너무 높게(고옥타브) 나왔다. 메기2엔 나이·`youthful`을, 완엔 `natural mid pitch, relaxed chest voice, not high-pitched, not cute or squeaky`를 같이 쓴다. 목소리 샘플이 있으면 그게 우선.
- **목소리 샘플은 반드시 한국어로 (2026-11-27):** 씨댄스 영어판에서 자른 영어 목소리 샘플을 Wan 3(ImagineArt)에 넣고 "음색만, 한국어로 말할 것"이라고 적었는데도 **대사가 영어로 나왔다.** 오디오 레퍼런스의 언어가 LANGUAGE LOCK보다 세다. 다른 언어 샘플은 쓰지 않는다.
- **가장 확실한 건 목소리 샘플**: 자연스럽게 말하는 실제 한국어 음성(사용자 녹음 등)을 오디오 레퍼런스로 — 씨댄스 `@오디오 N`, 메기2 `@audio1 = voice timbre and delivery reference for [Name] only, not music`. 낭독·연기톤 샘플, 피치 변조·DSP 목소리 금지(님프 Imogen wav 방식).
- 대사 없는 인물: `[Name] does not speak; mouth stays closed.`

- **목소리 샘플 준비 (11-27 효과 확인)**: 샘플 3개를 같은 음량으로 맞춰서 올린다(`ffmpeg -af loudnorm=I=-18:TP=-2`). 너무 작은 샘플(-33dB)·찢어지는 샘플(-0.6dB) 섞으면 안 됨. 한국어 대사 샘플, 5~15초가 이상적(2.5초도 메기에선 효과 있었음). 메기2 감자칼 2인에서 "목소리 매우 좋아짐". 완은 audio 레퍼런스를 거의 무시함.

## 4. 시간

- 한국어 보통 ≈ 초당 4~5음절, 속삭임·감정 대사 ≈ 3음절. 구간 길이 − 반응 멈춤 − 큰 동작 = 말할 수 있는 초. 안 들어가면 부수 동작부터 뺀다("빨리 말한다" 금지).
- 한 컷 한두 마디, 한 사람당 한 컷에 한 줄, 그 인물이 화면에 보일 때만.
- 말 앞뒤 숨·멈춤을 초로: `T+1.2 — half a breath, eyes drop` → `T+1.5 — [Name] says in Korean (quietly): "..." Lip sync.` 대사로 비트를 꽉 채우지 않는다.

- **콩트·대화 장면 속도 (2026-11-27 사용자):** 숨·멈춤을 다 넣은 24초 버전은 "너무 루즈". 대화 콩트는 **말 사이 텀을 줄이고 주고받기를 빠르게**(실제 친구 대화 속도, 초당 5~6음절, 반응 멈춤은 결정적인 한 곳만). "빨리 말한다 금지"는 대사를 억지로 욱여넣지 말라는 뜻이지 템포를 늘어뜨리라는 뜻이 아니다. 대사 수를 줄이거나 화면 밖 목소리로 겹쳐서 원본 길이(핸드오버 17초)에 맞춘다.
- **긴 설명 대사는 화면 안에서 (2026-11-27 사용자):** 전 여친 인수인계 설명을 화면 밖 목소리로 두자 "왜 화면 밖이야, 얼굴을 보여줘야지". 중요한 대사는 말하는 사람 얼굴이 보이게(투샷·OTS), 듣는 사람은 같은 화면에서 반응(궁금한 표정 등)하게 한다. 화면 밖 대사는 짧은 한마디만.

- **씨댄스 대사 몰림 (11-27)**: 씨댄스 2.5는 `At 10.3 sec` 같은 초 지시를 무시하고 대사를 2초 간격으로 몰아 앞당긴다 → 마지막 줄이 급해지고 목소리가 들뜸, 뒤는 빈 채로 끝남. 대신 대사 사이 **침묵을 문장으로** 쓴다(`After his line, nobody speaks for 1.5 seconds; she keeps rummaging.`), 15초에 4~5줄까지. 메기2는 초 지시를 꽤 지킴.
- **질문처럼 들리는 끝맺음**: "~고·~다고·~는데"로 끝나는 평서문은 억양이 올라가기 쉬움 → 마침표로 끊고(`그니까. 내가 쓴다고.`) `(flat, falling tone, a statement, not a question)`.

## 5. 대사 한 줄 형식

```
T+2.7 — [Name] says in Korean (quietly, like a work memo): "이거 인수인게서야." Lip sync.
```
ACTING TASK의 moment-to-moment에서 대사를 인용할 때도 같은 발음 표기를 쓴다.

## 6. 그래도 어색하면

대사 없이 입 움직임만 뽑고(메기2 사운드 OFF / 씨댄스 무음 모드), 목소리는 따로 녹음·변환해 편집에서 입힌다.

## 검증 기록
- 2026-11-25 메기2 엘프 5초: "도라가. 여긴 안 대." → 받아쓰기 "돌아가. 여긴 안 돼." 정확, 대사 시작 2.86s(지시 2.6s). 발음 표기 1회 통과.
- 2026-11-27 힘 빼기 규칙 추가 — 아직 실제 생성 검증 전.
