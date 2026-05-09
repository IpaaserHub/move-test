# Wan 2.1 I2V ローカルセットアップ引継ぎメモ

## Positive Prompt の基本

Wan 2.1 I2V 用の positive prompt は、「カメラの動き + 被写体の動き + 雰囲気」を素直に英語で書くと安定します。

構造:

```text
[被写体の動き] + [カメラの動き] + [雰囲気/光]
```

最初は `gentle zoom in + 1動作` くらいの素直な指示で試してから、徐々に複雑にしていくのが無難です。

## 用途別プロンプト例

### 1. 人物ポートレート（顔・表情系）

```text
The woman slowly turns her head toward the camera and smiles softly,
her hair gently sways, soft natural lighting, shallow depth of field
```

```text
The character blinks, lips move slightly as if speaking,
subtle head movement, cinematic close-up, warm rim light
```

### 2. 風景・環境（背景がある画像）

```text
Clouds drift slowly across the sky, leaves rustle in the breeze,
soft sunlight flickers through trees, gentle camera dolly in
```

```text
Steam rises from the cup, light particles float in the air,
window light slowly shifts, static camera, calm atmosphere
```

### 3. プロダクト・物撮り（商品紹介向け）

```text
The product slowly rotates 360 degrees on a clean white surface,
soft studio lighting, subtle reflections, smooth turntable motion
```

```text
Camera slowly orbits around the bottle, light glints on the glass,
shallow depth of field, premium commercial style
```

### 4. シネマティック（凝った動画）

```text
Slow dolly-in toward the subject, dust particles glow in sunbeams,
cinematic anamorphic look, warm golden hour lighting, 24fps motion
```

```text
Handheld camera follows the subject walking forward,
slight motion blur, atmospheric haze, color graded teal and orange
```

### 5. アクション・ダイナミック

```text
The cape flutters dramatically in strong wind, hair flows back,
intense expression, camera tracks slightly to the right, dramatic side light
```

## プロンプト作成のコツ

| やる | 避ける |
| --- | --- |
| 動詞は具体的に書く（`turns`, `sways`, `drifts`） | `moves`, `does something` などぼんやりした語 |
| カメラと被写体の動きは1〜2要素ずつにする | 5個以上の動きを詰め込む |
| 30〜60語くらいで短く具体的に書く | 長文・形容詞だらけにする |
| 元画像と矛盾しない動きを書く | 元画像にない要素を書く（後ろから別人が現れる等） |

## 元画像との相性

| 元画像 | 向いている指定 |
| --- | --- |
| 静的（座っている、立っている） | 微小な動き（瞬き、髪なびき、表情変化） |
| 動的（走っている、ジャンプ中） | 動きの続きを書く（`continues running, dust kicks up`） |
| 顔アップ | カメラ動きより表情・髪の動きを指定 |
| 引きの構図 | カメラ動き（`zoom`, `pan`, `dolly`）を主体に指定 |

## 環境

| 項目 | 内容 |
| --- | --- |
| OS | Windows 11 |
| GPU | NVIDIA GeForce RTX 4060（VRAM 8188 MB） |
| RAM | 32 GB |
| Python | 3.13.12（ComfyUIポータブル同梱） |
| PyTorch | 2.11.0 + CUDA 13.0 |

## 重要パス一覧

| 用途 | フルパス |
| --- | --- |
| ComfyUI本体ルート | `D:\ComfyUI_windows_portable\` |
| 起動bat（ダブルクリックで起動） | `D:\ComfyUI_windows_portable\run_nvidia_gpu.bat` |
| 同梱Python | `D:\ComfyUI_windows_portable\python_embeded\python.exe` |
| ComfyUIアプリ本体 | `D:\ComfyUI_windows_portable\ComfyUI\` |
| GGUF custom node | `D:\ComfyUI_windows_portable\ComfyUI\custom_nodes\ComfyUI-GGUF\` |
| GGUF UNETモデル | `D:\ComfyUI_windows_portable\ComfyUI\models\unet\wan2.1-i2v-14b-480p-Q4_K_M.gguf`（約10.6 GB） |
| テキストエンコーダ | `D:\ComfyUI_windows_portable\ComfyUI\models\text_encoders\umt5_xxl_fp8_e4m3fn_scaled.safetensors`（約6.3 GB） |
| VAE | `D:\ComfyUI_windows_portable\ComfyUI\models\vae\wan_2.1_vae.safetensors`（約242 MB） |
| CLIP Vision | `D:\ComfyUI_windows_portable\ComfyUI\models\clip_vision\clip_vision_h.safetensors`（約1.18 GB） |
| ワークフローJSON | `D:\ComfyUI_windows_portable\ComfyUI\user\default\workflows\wan_i2v_gguf_q4km_workflow.json` |
| 生成動画の出力先 | `D:\ComfyUI_windows_portable\ComfyUI\output\` |
| 入力画像置き場（任意） | `D:\ComfyUI_windows_portable\ComfyUI\input\` |

## 構成決定（元ガイドからの変更点）

| 項目 | 元ガイド | 今回の構成 | 理由 |
| --- | --- | --- | --- |
| インストール先 | `C:\ComfyUI_windows_portable` | `D:\ComfyUI_windows_portable` | C空き93GB、D空き424GB。Dは内蔵NVMe NTFS |
| モデル | 14B fp8（約14GB） | 14B Q4_K_M GGUF（10.6GB） | 8GB VRAMで実用的に動かすため |
| 起動フラグ | `--lowvram --fp8_e4m3fn-text-enc` | `--lowvram` のみ | `--fp8_e4m3fn-text-enc` は現行ComfyUIに存在しない |
| 追加 custom node | なし | ComfyUI-GGUF（city96） | GGUFローダー（`UnetLoaderGGUF`）のため必須 |
| ワークフロー | 標準UNETLoader | GGUF用にUNETLoaderノード差し替え済み | GGUF読み込みのため |

## 起動bat の中身（参考）

```bat
.\python_embeded\python.exe -s ComfyUI\main.py --windows-standalone-build --lowvram
echo If you see this and ComfyUI did not start try updating your Nvidia Drivers...
pause
```

## 動作確認済みの状態

- ComfyUI 0.20.1 起動成功: `http://127.0.0.1:8188`
- `Set vram state to: LOW_VRAM` 確認済み
- `ComfyUI-GGUF: Allowing full torch compile` ロード確認済み
- DynamicVRAM offload 有効
- DBマイグレーション（`0003_add_metadata_job_id`）完了

## トラブル経緯

最初はEドライブ（3.8TB空き）に入れようとしたが、USBメモリ + exFAT だったため、解凍中にサイレントデータ破損が頻発した。

発生した問題:

- `pip` の388ファイルが null bytes 化
- `python.exe` バイナリがゼロ化
- 配置済みモデル20GBが消失
- 一度書いたPythonスクリプトが時間経過で空白化

教訓:

ComfyUI（51,784ファイルの大量小ファイル構成）は、NTFSの内蔵ドライブに置くこと。USB/exFATに置くのは避ける。

最終的にDドライブで再構築して解決済み。Eドライブ上の不要ファイルは削除済み。

## 使い方

1. `D:\ComfyUI_windows_portable\run_nvidia_gpu.bat` をダブルクリックする。
2. ブラウザで `http://127.0.0.1:8188` を開く（自動起動するはず）。
3. メニューから `Workflows` → `wan_i2v_gguf_q4km_workflow` を開く。
4. 以下を設定する。

設定内容:

- `Load Image` ノードに元画像をドラッグ&ドロップする。
- `CLIP Text Encode (Positive Prompt)` に動きを英語で記述する。
- 右側の `Queue Prompt` ボタンを押す。

生成動画は以下に保存される。

```text
D:\ComfyUI_windows_portable\ComfyUI\output\
```

## 実用パラメータ目安（8GB VRAM）

| 項目 | 目安 |
| --- | --- |
| 解像度 | 512x512推奨。720P以上はOOMリスクあり |
| フレーム数 | 33〜49 |
| KSampler steps | 20 steps推奨 |
| 生成時間 | 1動画あたり数分〜10分程度。モデルロード初回は+1〜2分 |
| 重い場合 | stepsを20→15、フレームを49→25に下げる |

## 音声・追加ツール選定方針

Wan 2.1 は映像のみ生成するため、音声は別途生成が必要。

### 音声生成

| 用途 | 推奨 | 補足 |
| --- | --- | --- |
| ナレーション（日本語・品質重視） | ElevenLabs（Multilingual v2 / Flash v2.5） | 日本語品質高、API成熟、$5/月〜、Flash は ~75ms 低遅延 |
| ナレーション（コスト重視・CJK特化） | Fish Audio | 中日韓特化、$9.99/月〜200分、API は ElevenLabs 比 約80%安 |
| BGM・楽曲 | Suno または Udio | ナレーション系より音楽特化ツールの方が品質が安定 |

deevid.ai は動画生成寄りで音声は付属機能扱いのため、音声主目的では非推奨。

### 動画生成の代替（必要に応じて）

| 状況 | 推奨 | 理由 |
| --- | --- | --- |
| 物理リアル動作（水・歩行・煙等）優先 | Wan 2.1 I2V（現状） | 物理整合性で優位、ローカル完結 |
| 台詞付き / 音声同期が必要 | LTX-2（ltx.studio, クラウド） | 映像＋音声を1パスで生成、リップシンク同期 |
| 速度・短尺反復生成 | LTX-2（クラウド） | H100 上で Wan 2.2-14B 比 約18×高速 |

LTX-2 はクラウド専用・サブスク発生・データ送信が前提のため、機密素材は Wan 2.1 ローカルに残す。
