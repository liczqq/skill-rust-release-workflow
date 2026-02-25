# rust-release-workflow

Rust 项目的 GitHub Actions 多平台自动发布 workflow。

## 概述

本 skill 提供一个完整的 GitHub Actions workflow，用于：
- 监听 git tag 推送
- 自动构建 Linux (x64)、Windows (MinGW)、macOS (x64 + ARM64) 四个平台
- 打包成压缩包
- 自动创建 GitHub Release 并上传构建产物

## 项目结构

```
your-rust-project/
├── .github/
│   └── workflows/
│       └── release.yml    # 发布 workflow
├── src/
├── Cargo.toml
└── ...
```

## 使用方法

### 1. 复制 workflow 文件

创建 `.github/workflows/release.yml`：

```yaml
name: Release Build

on:
  push:
    tags:
      - 'v*'

permissions:
  contents: write

jobs:
  # Linux
  build-linux:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Install Rust
        uses: dtolnay/rust-toolchain@stable

      - name: Add target
        run: rustup target add x86_64-unknown-linux-gnu

      - name: Install dependencies
        run: sudo apt-get update && sudo apt-get install -y libssl-dev pkg-config libasound2-dev

      - name: Build
        run: cargo build --release --target x86_64-unknown-linux-gnu

      - name: Package
        run: |
          cd target/x86_64-unknown-linux-gnu/release
          mkdir -p snake_rogue-linux-x64
          cp snake_rogue snake_rogue-linux-x64/
          tar -czvf snake_rogue-linux-x64.tar.gz snake_rogue-linux-x64

      - name: Upload artifact
        uses: actions/upload-artifact@v4
        with:
          name: linux-release
          path: target/x86_64-unknown-linux-gnu/release/snake_rogue-linux-x64.tar.gz

  # Windows (使用 MinGW 交叉编译)
  build-windows:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Install Rust
        uses: dtolnay/rust-toolchain@stable

      - name: Add target
        run: rustup target add x86_64-pc-windows-gnu

      - name: Install MinGW
        run: sudo apt-get install -y mingw-w64

      - name: Build
        run: cargo build --release --target x86_64-pc-windows-gnu

      - name: Package
        run: |
          mkdir -p snake_rogue-windows-x64
          cp target/x86_64-pc-windows-gnu/release/snake_rogue.exe snake_rogue-windows-x64/
          tar -czvf snake_rogue-windows-x64.tar.gz snake_rogue-windows-x64

      - name: Upload artifact
        uses: actions/upload-artifact@v4
        with:
          name: windows-release
          path: snake_rogue-windows-x64.tar.gz

  # macOS x64
  build-macos-x64:
    runs-on: macos-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Install Rust
        uses: dtolnay/rust-toolchain@stable

      - name: Add target
        run: rustup target add x86_64-apple-darwin

      - name: Build
        run: cargo build --release --target x86_64-apple-darwin

      - name: Package
        run: |
          mkdir -p snake_rogue-macos-x64
          cp target/x86_64-apple-darwin/release/snake_rogue snake_rogue-macos-x64/
          tar -czvf snake_rogue-macos-x64.tar.gz snake_rogue-macos-x64

      - name: Upload artifact
        uses: actions/upload-artifact@v4
        with:
          name: macos-x64-release
          path: snake_rogue-macos-x64.tar.gz

  # macOS ARM64
  build-macos-arm64:
    runs-on: macos-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Install Rust
        uses: dtolnay/rust-toolchain@stable

      - name: Add target
        run: rustup target add aarch64-apple-darwin

      - name: Build
        run: cargo build --release --target aarch64-apple-darwin

      - name: Package
        run: |
          mkdir -p snake_rogue-macos-arm64
          cp target/aarch64-apple-darwin/release/snake_rogue snake_rogue-macos-arm64/
          tar -czvf snake_rogue-macos-arm64.tar.gz snake_rogue-macos-arm64

      - name: Upload artifact
        uses: actions/upload-artifact@v4
        with:
          name: macos-arm64-release
          path: snake_rogue-macos-arm64.tar.gz

  # 创建 Release
  release:
    needs: [build-linux, build-windows, build-macos-x64, build-macos-arm64]
    runs-on: ubuntu-latest
    steps:
      - name: Download all artifacts
        uses: actions/download-artifact@v4
        with:
          path: .

      - name: Release
        uses: ncipollo/release-action@v1
        with:
          artifacts: "*.tar.gz"
          token: ${{ secrets.GITHUB_TOKEN }}
          draft: false
          prerelease: false
          name: Release ${{ github.ref_name }}
```

### 2. 提交并推送

```bash
git add .github/workflows/release.yml
git commit -m "Add multi-platform release workflow"
git push origin master
```

### 3. 创建版本标签

```bash
git tag v1.0.0
git push origin v1.0.0
```

### 4. 查看 Release

访问 `https://github.com/<your-username>/<your-repo>/releases`

## 关键配置说明

| 配置项 | 说明 |
|--------|------|
| `permissions: contents: write` | 必须添加，否则无法创建 release |
| `ncipollo/release-action@v1` | 用于创建 release 和上传 assets |
| `actions/upload-artifact@v4` | 用于在 job 之间传递构建产物 |
| MinGW 交叉编译 | Windows 使用 `x86_64-pc-windows-gnu` 避免 VS 依赖 |

## 常见问题

### Q: Windows 构建报 `link.exe not found`
A: 使用 MinGW 目标 `x86_64-pc-windows-gnu` 替代 MSVC

### Q: macOS 构建报错
A: 必须使用 macOS runner (macos-latest) 进行构建

### Q: Release 上传失败 `Resource not accessible`
A: 确保 workflow 添加了 `permissions: contents: write`

### Q: 如何自定义包名
A: 修改 `Package` 步骤中的目录名和压缩包名

## 参考项目

- [snake_rogue](https://github.com/liczqq/snake_rogue) - 实际应用案例
