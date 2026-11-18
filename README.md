# dotfiles

여러 노트북에서 Codex·Claude Code 전역 규칙과 개인 스킬을 동일하게 유지하기 위한 저장소입니다.

`dotfiles`를 원본으로 관리하고, 설치 스크립트가 각 항목을 `~/.codex`와 `~/.claude`에 심볼릭 링크로 연결합니다. 어느 쪽 경로에서 수정하더라도 같은 원본이 바뀌므로 노트북마다 설정을 따로 관리할 필요가 없습니다.

## 관리 항목

```text
codex/
├── AGENTS.md
├── install.sh
└── skills/
    └── <skill-name>/
        ├── SKILL.md
        ├── agents/       # UI 표시 정보가 있는 스킬
        └── ...           # 스크립트·참고 자료·에셋
```

- `codex/AGENTS.md`: Codex·Claude 공용 전역 작업 규칙 (`~/.claude/CLAUDE.md`로도 연결)
- `codex/skills/`: Codex 전용 스킬과 공용 에이전트 스킬의 원본
  - 각 스킬의 `SKILL.md`와 스크립트·참고 자료·에셋을 함께 관리합니다.
  - `node_modules`와 Python 캐시 등 로컬 실행 산출물은 Git에서 제외합니다.
- `codex/install.sh`: `dotfiles/codex`의 항목을 Codex 홈에 연결하는 설치 스크립트

## 새 노트북에 설치하기

```bash
git clone git@github.com:heeeete/dotfiles.git ~/dotfiles
~/dotfiles/codex/install.sh
```

기본 설치 대상은 `~/.codex`입니다. 다른 Codex 홈을 사용한다면 `CODEX_HOME`을 지정할 수 있습니다.

```bash
CODEX_HOME=/path/to/codex-home ~/dotfiles/codex/install.sh
```

## 설치 스크립트 동작

- `codex/install.sh`를 제외한 `dotfiles/codex`의 항목을 같은 이름으로 Codex 홈에 연결합니다.
- `codex/skills/<skill-name>/SKILL.md`가 있는 개인 스킬을 `~/.codex/skills/<skill-name>`에 개별 연결합니다.
- Codex가 관리하는 `~/.codex/skills/.system`과 다른 로컬 스킬은 그대로 보존합니다.
- `codex/AGENTS.md`를 `~/.claude/CLAUDE.md`에, 개인 스킬을 `~/.claude/skills/<skill-name>`에 연결합니다. Codex 전용(`hatch-pet`)과 Claude가 따로 관리하는 스킬(`framer`, `framer-code-components`)은 제외합니다. Claude 홈은 `CLAUDE_CONFIG_DIR`로 바꿀 수 있습니다.
- 같은 대상이 이미 올바른 심볼릭 링크라면 변경하지 않습니다.
- 기존 파일이나 잘못된 링크가 있으면 `~/.codex/backups/dotfiles-link-<timestamp>/`(Claude는 `~/.claude/backups/...`)에 옮긴 뒤 연결합니다.
- 스킬 호출 표기는 도구마다 다르므로(Codex `$name`, Claude `/name`) 스킬 본문은 특정 표기에 기대지 않게 작성합니다.

## 설정 동기화하기

한 노트북에서 설정을 수정한 후 `dotfiles` 저장소에 커밋하고 푸시합니다. 다른 노트북에서는 다음과 같이 반영합니다.

```bash
cd ~/dotfiles
git pull
./codex/install.sh
```

이미 연결된 파일이나 스킬의 내용만 바뀌었다면 `git pull` 즉시 반영됩니다. 새로운 전역 항목이나 새로운 스킬 디렉터리가 추가됐을 때는 설치 스크립트를 다시 실행해야 새 링크가 만들어집니다.

## 새 스킬 추가하기

```text
codex/skills/<skill-name>/
├── SKILL.md
└── agents/
    └── openai.yaml
```

`SKILL.md`는 필수이며 `agents/openai.yaml`은 UI 표시 정보가 필요할 때만 추가합니다. 스킬을 만든 뒤 각 노트북에서 설치 스크립트를 실행하면 자동으로 연결됩니다.

```bash
~/dotfiles/codex/install.sh
```
