# medicine_case プロジェクト - エージェントへの指示

## 自動ビルドルール（必須）

**重要:** Arduinoコード（`.ino`, `.cpp`, `.h`ファイル）を変更した場合、**必ず直後にビルドを実行すること。**

### 手順

1. **`medicine_case.h` の `FIRMWARE_VERSION_PATCH` を1つ増やす**
2. **即座にビルドを実行**: `bash compile.sh`
3. ビルド結果をユーザーに報告する（成功・失敗問わず）

### ビルド結果の報告形式

**成功時:**
- ✅ ビルド成功
- Flash使用量 / RAM使用量を表示

## プラットフォーム情報

- **ボード**: Seeed XIAO BLE Sense (nRF52840)
- **FQBN**: `Seeeduino:nrf52:xiaonRF52840Sense`
- **公式ビルド方式**: `arduino-cli`（`compile.sh` 経由）
- **PlatformIO**: `platformio.ini` が併存するが、これは jlink デバッグ用途。通常のビルド・書き込みは `compile.sh` / `upload.sh` を使用すること。
