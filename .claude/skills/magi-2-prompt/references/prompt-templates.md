# MAGI-2 템플릿

대괄호를 실제 값으로 바꾸고, 필요 없는 줄은 지운다. 섹션 순서는 SKILL.md 1장과 같다.

## A. 5초 테스트 / 원테이크 한 인물

```
[REFERENCES]
@image1 = character sheet for [Name]: face, hair, body proportions. Highest priority.
REF LOCK: take identity and outfit from @image1 only. Take nothing else from it (no grey background, no sheet layout).

[SUBJECT]
[Name]: [고정 묘사 — 나이, 얼굴, 머리, 의상, 소품. 모든 프롬프트에 동일]. Starts [시작 자세]. Inner task: [무엇을 원하고 무엇을 숨기는지].

[SETTING]
[장소], [시간대]. Single light source: [이름 붙인 광원, 방향]. [공간 기준점].

[TIMELINE] 5.0s, continuous one-take, no cuts.
0.0-2.5s: [LOW ANGLE MEDIUM SHOT] [보이는 동작 1개]. T+1.2 — eyes [시선 경로]; T+1.8 — [작은 표정/숨].
2.5-5.0s: [동작 1개 / 끝 상태]. Final frame: [정확한 마지막 프레임].

[CAMERA]
Slow push-in from medium to medium close-up, steady, focus on the eyes, ends framing [끝 프레이밍].

[STYLE]
LIGHTING LOCK: [방향, 부드러움, 색 관계, 대비, 하이라이트]; no lighting changes. LIGHT ON SKIN: [솜털·눈가·귓바퀴에 빛이 어떻게 보이는지]. 35mm film, fine grain, soft halation, natural skin texture.

[AUDIO]
(모드 하나 — SKILL.md 4장 고정 문구)

[CONSTRAINTS]
FRAME LOCK: [9:16] full frame, no letterbox, no borders, no on-screen text or subtitles. Identity stays identical to @image1 for the whole clip. No morphing, no extra people.
```

## B. 멀티컷 (15~30초, 3~4컷)

```
[TIMELINE] 15.0s, hard cuts.
0.0-5.0s: [ANGLE A] ... ends on ...
5.0-10.0s: hard cut. [ANGLE B — A와 다르게] ... [Name] says in Korean, (tone): "소리 나는 대로". Lip sync.
10.0-15.0s: hard cut. [ANGLE C] ... Final frame: ...
```
컷 시간은 근사치. 박자에 딱 맞아야 하면 컷마다 단독 생성.

## C. 두 인물 대사

- 한 컷에 한 사람 한 줄. 말하는 사람 클로즈업, 듣는 사람은 `does not speak; mouth stays closed`.
- VOICE LOCK을 두 사람 각각, 서로 확실히 다르게 (나이·크기·질감).
- 반응 컷에는 대사 없이 눈·숨만.

## D. 소리 없는 화보형 (토글 OFF)

[AUDIO] 섹션을 `Sound generation turned off.` 한 줄로 두고, 사운드 토글을 반드시 끈다 (문구만으로는 안 꺼짐).

## E. 기존 영상 부분 수정

```
Edit @video1: change only [바꿀 것]. Keep everything else identical: camera movement, timing, framing, face, outfit, lighting and audio.
```
