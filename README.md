# ps1-webssh

PowerShell スクリプト **1本だけ** で動く WebSSH ゲートウェイ。
ブラウザにターミナル画面を出し、Windows 付属の `ssh.exe` へ中継します。

```
ブラウザ (xterm.js) --WebSocket--> webssh.ps1 --ConPTY--> ssh.exe --> SSHサーバー
```

## 特徴

- **単一ファイル**: `webssh.ps1` だけで完結。モジュール追加不要。
  ターミナル実装は本物の **xterm.js 5.5.0**（VS Code と同じもの）で、
  gzip+base64 でスクリプト内に埋め込み済み → オフラインでも動く。
- **接続フォーム**: ページを開くと接続先（ホスト名だけ、または `ユーザー名@ホスト`。
  ユーザー名を省略すると ssh.exe の実行ユーザーで接続）、ポート、
  ターミナル種別 (TERM) を入れる画面が出て、接続すると全画面ターミナル。
  背景は黒。
- **セッション永続化**: ページを閉じても SSH セッションはサーバー側で
  生き続けます。再度ページを開くと一覧から「再開」でき、
  スクロールバック（最大 512KB）が再生されます。
  `exit` 等で SSH が終了したセッションは、自動で一覧から消えます
  （ブラウザ接続中の場合は、切断後の次回一覧表示で消えます）。
- **複数接続**: セッションは複数同時に保持できます。
- **シリアル接続**: SSH のほかにシリアルポート (COM) にも接続できます。
  フォームで接続種別を「シリアル」に切り替え、ポート・ボーレート・
  データビット/パリティ/ストップビット/フロー制御を指定します。
  利用可能なポートは入力欄の候補に出て、デバイス名（USB Serial Port など、Windows の PnP 情報から取得）も候補と入力欄の下に表示されます。セッションの保持・再開・
  履歴は SSH と共通です。DTR/RTS は接続時に ON を試みます（拒否する
  ポートでも接続は継続します）。
- **接続履歴**: 一度接続した先（接続先・ポート・TERM）は
  `webssh-history.json` に保存され、フォームのプルダウンから選べます。
  プルダウン内の × で履歴から削除できます（最大20件）。
- **ConPTY 対応** (Windows): ssh.exe を疑似コンソールで起動するので、
  色・リサイズ・対話プログラム・ssh 自身のパスワードプロンプトが
  通常のターミナル通り動きます。

## 動作環境

- Windows 10 1809 以降 / Windows 11（ConPTY のため）
- Windows PowerShell 5.1 または PowerShell 7
- OpenSSH クライアント（`ssh.exe`、Windows 標準機能）

## 使い方

```powershell
powershell -ExecutionPolicy Bypass -File .\webssh.ps1
```

起動時に表示される URL（ワンタイムトークン付き）をブラウザで開きます。

```
Open       : http://localhost:8080/?token=xxxxxxxx...
```

| オプション | 既定値 | 説明 |
|---|---|---|
| `-Port` | 8080 | 待ち受けポート |
| `-SshExe` | PATH の ssh.exe | SSH クライアントのパス |
| `-Token` | 毎回ランダム | 固定トークン。URL をお気に入りに入れて使い回す場合に指定（8文字以上、推測されにくい値で） |
| `-AllowLan` | off | LAN に公開（要管理者権限。後述の注意参照） |

## セキュリティ注意

- 既定では **localhost のみ** にバインドし、URL のトークンを知らない
  アクセスは 403 を返します。
- `-AllowLan` はこの PC を LAN 向けの SSH ゲートウェイにします。
  トークン URL を知る人は誰でも、この PC 経由で SSH ログイン試行が
  できます。使う場合はファイアウォールと併せて慎重に。
- SSH の認証は ssh.exe 自身が行います（鍵認証、ConPTY 経由なら
  パスワード入力もターミナル上で可能です）。認証情報をこのスクリプトが
  保存することはありません。
- ホスト鍵の確認は `StrictHostKeyChecking=accept-new`（初回は自動登録、
  変更時は拒否）です。

## 仕組み

- HTTP / WebSocket: .NET `HttpListener`（追加モジュールなし）
- セッション管理・入出力ポンプ・スクロールバック保持: スクリプト内に
  `Add-Type` で埋め込んだ C# がスレッドで処理（ページを閉じても継続）
- ターミナル: xterm.js 5.5.0 + Fit addon 0.10.0（MIT License、
  (c) The xterm.js authors）を圧縮埋め込みし、メモリから配信
- Windows 以外で実行した場合はパイプモード（基本的なシェル操作のみ、
  ssh の診断出力は stderr も中継）にフォールバックします

## ライセンス

- 本プロジェクト自体: **MIT License**（`LICENSE` 参照）
- 埋め込み済みの xterm.js / @xterm/addon-fit: MIT License
  （全文は `THIRD-PARTY-NOTICES.md` と `webssh.ps1` 内のコメントに同梱）

## 検証状況

- Linux 上の PowerShell 7.4 + ローカル sshd で E2E 検証済み
  （パイプモード）: 新規接続 / TERM 伝達 / 入出力 / 切断後のセッション
  維持 / 再開時のスクロールバック再生 / 複数同時セッション /
  終了検出 / セッション終了 API。
- Ctrl+C が効かない問題（メインループが `GetContextAsync().GetResult()` で
  ブロックし、PowerShell が割り込めなかった）を修正済み。
  100ms 刻みのポーリング + C# 側の CancelKeyPress ハンドラで停止します。
  実コンソール（PTY）での Ctrl+C → 正常終了を確認済み。
- Windows PowerShell 5.1 では初版に互換性バグがありました
  （`const IntPtr` が C# 5 コンパイラで通らない / ConcurrentDictionary が
  既定で解決できない）。修正済みで、埋め込み C# は C# 5 言語規則での
  コンパイル確認済み、PS 7.4 での E2E も再パスしています。
  実機 Windows での再確認は未実施です。
