# Cargo 빌드 오류 해결 방법

## 원인
server 폴더는 하나의 Rust 프로젝트가 아니라 여러 프로젝트가 모여 있는 디렉터리입니다.

실제 Cargo manifest 위치는 다음과 같습니다.

- `server/migration-server/Cargo.toml`
- `web/Cargo.toml`
따라서 다음 경로는 존재하지 않습니다.

```md
path/Cargo.toml
```
각 프로젝트는 독립적으로 빌드해야 합니다.

**1. migration-server 빌드**
```bash
cargo check --all-targets
```

manifest 경로를 직접 지정할 수도 있습니다.
```bash
cargo check `
  --manifest-path D:\path\project_name\server\migration-server\Cargo.toml `
  --all-targets
```

---
**2. PostgreSQL feature 추가**
server/migration-server/Cargo.toml의 sqlx 설정을 다음과 같이 변경합니다.

기존:
```toml
sqlx = { version = "0.9", features = ["runtime-async-std"] }
```

변경:
```toml
sqlx = { version = "0.9", features = ["runtime-async-std", "postgres"] }
```

소스에서 `sqlx::postgres` 모듈을 사용하기 때문에 PostgreSQL feature가 필요합니다.
```rs
use sqlx::postgres::PgPoolOptions;
```

변경 후 다시 빌드합니다.

```bash
cargo check --all-targets
```
---
**3. 빌드 캐시 잠금 또는 손상 해결**
빌드 중 rust-analyzer가 target 파일을 잠그는 경우가 있습니다.

rust-analyzer 프로세스가 실행 중인지 확인합니다.
```ps1
Get-Process rust-analyzer -ErrorAction SilentlyContinue
```

확인된 프로세스를 종료합니다.
```ps1
Stop-Process -Id <rust-analyzer-process-id> -Force
```

빌드 결과물을 삭제합니다.
```bash
cargo clean
```

다시 빌드합니다.
```bash
cargo check --all-targets
```

rust-analyzer를 재시작할 수도 있습니다.
```bash
명령 팔레트 → rust-analyzer: Restart server
```
---
**4. 잘못된 Cargo 설정 확인**
VS Code 또는 프로젝트 설정에 존재할 수 있는 설정을 확인합니다.
```bash
rust-analyzer.check.overrideCommand
rust-analyzer.cargo.extraArgs
rust-analyzer.cargo.manifest
```

다음과 같이 루트의 존재하지 않는 manifest를 지정하는 설정은 삭제합니다.
```json
{
  "rust-analyzer.cargo.extraArgs": [
    "--manifest-path",
    "D:\\path\\registery-homelab\\server\\Cargo.toml"
  ]
}
```

---
**5. VS Code에서 프로젝트를 연결**
여러 Rust 프로젝트를 하나의 VS Code 창에서 사용하려면 `.vscode/settings.json`을 생성하거나 수정합니다.

```json
{
  "rust-analyzer.linkedProjects": [
    "D:\\path\\registery-homelab\\server\\migration-server\\Cargo.toml",
    "D:\\path\\registery-homelab\\web\\Cargo.toml"
  ]
}
```

더 간단한 방법은 프로젝트 폴더를 별도 창에서 여는 것입니다.

```bash
code D:\path\registery-homelab\server\migration-server
code D:\path\registery-homelab\web
```

---
**6. 웹 프로젝트 빌드**
```bash
cargo check --all-targets
```

WASM 대상으로 빌드할 경우:
```bash
cargo check `
  --target wasm32-unknown-unknown `
  --all-targets
```

권장 복구 순서
```bash
# migration-server 디렉터리로 이동
cd D:\projects\registery-homelab\server\migration-server

# 기존 빌드 파일 정리
```bash
cargo clean
cargo check --all-targets
```

빌드가 성공하면 VS Code 명령 팔레트에서 다음을 실행합니다.
```bash
rust-analyzer: Restart server
```
