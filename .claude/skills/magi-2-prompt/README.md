# MAGI-2 Prompting Skill (메기2)

Sand.ai MAGI-2 영상 모델용 한국어 프롬프트 스킬입니다. Claude Code와 Codex에서 사용합니다.
"메기2로 제작해줘", "메기2 프롬프트", "magi_2" 같은 말로 호출됩니다.

## 설치·호출

- Claude Code: `magi-2-prompt` 폴더 전체를 `~/.claude/skills/`에 복사하고 `/magi-2-prompt`로 호출합니다.
- Codex: 같은 폴더를 `~/.codex/skills/`에 복사하고 `$magi-2-prompt`로 호출합니다.
- Gist는 폴더를 못 만들어서 파일 이름 앞에 폴더를 붙였습니다. `references_X.md` → `magi-2-prompt/references/X.md`, `tests_X.txt` → `magi-2-prompt/tests/X.txt`로 옮기고, `SKILL.md`는 `magi-2-prompt/` 바로 아래에 둡니다.

"Download ZIP" 버튼으로 한 번에 받을 수 있습니다.

## 포함 내용

- 8개 섹션 형식: REFERENCES → SUBJECT → SETTING → TIMELINE → CAMERA → STYLE → AUDIO → CONSTRAINTS
- REF / LIGHTING / FRAME / VOICE / LANGUAGE 잠금
- ACTING TASK와 초 단위 미세 연기(T+x.x)
- 한국어 대사 소리 나는 대로 표기 (드릴께요·모태·괜차나 등), 대사 시간 계산
- **뽀룡뽀룡 BGM 차단**: 오디오 모드 표, NO BGM 고정 문구, 귀여움 단어 금지 목록
- 실패 층별 수정법, 결과 채점·A/B 테스트
- 템플릿: 5초 원테이크 / 멀티컷 / 2인 대화 / 무음 / 기존 영상 편집

## 검증

2026-11-25 Higgsfield `magi_2`로 5초 9:16 1080p 테스트 1회 (`tests/test02_elf_5s.txt`, 레퍼런스 이미지 3장, 사운드 ON):
- 스펙트럼상 배경음악 없음, 현장음만
- 한국어 대사 받아쓰기 일치 ("돌아가. 여긴 안 돼.")
- 얼굴·장신구 유지, 푸시인·고개 돌림 동작 반영

1회 결과이며 매번 같은 결과를 보장하지 않습니다.

## 참고

- SKILL.md 7장에 나오는 `seedance-prompt-v3`, `mv-direction-v3` 자료는 작성자 개인 스킬로, 이 저장소에 포함되지 않습니다. 없어도 스킬은 동작합니다.
- Sand.ai 공식 배포본이 아닌 개인 작성 스킬입니다. 스펙은 `references/magi-2-specs.md`에 출처와 함께 정리했습니다.
