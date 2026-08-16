# 0029 · hook を取りこぼした状態は transcript の鮮度で均す（表示だけ）

採用 · 2026-08-12

[0001](0001-hook-as-the-state-source.md) の「状態のソースは hook」は変えない。
hook が届かなかったときに**間違ったまま固まる**のを、表示の側で受け止める。

## 文脈

hook が落ちると、その状態は次の hook まで動かない。`Stop` の突き合わせ
（[0024](0024-stop-is-not-the-end-of-subagents.md)）が残骸を回収するが、**`Stop` は
lead が次に喋るまで来ない**ので、その間ずっと嘘をつく。

実測（2026-08-11、手元の 5 セッション）で 2 件がずれていた:

| セッション | ストアの主張 | 実際 |
|---|---|---|
| A | `wait_user` · 最後の hook から 198 分 | transcript は 167 分ぶん先へ伸びていた |
| B | `wait_agent` · teammate 8 匹 · `main_stopped=true` | subagents は 5 時間以上前に止まり、lead は Edit / Bash を回していた |

B は約 3 時間後、次の `Stop` の突き合わせで自力回復した。**壊れ方は恒久ではなく
「数時間、間違ったまま固まる」**。「たまにおかしい」と感じるのはこれ。

手掛かりは payload に既にあった。**`transcript_path` は毎回の hook payload に来る**
（それまでタイトルとエラー判定にしか使っておらず、`Session` に保存していなかった）。
そこから stat だけで 2 つの「最後に何かが書かれた時刻」が取れる:

- **lead** — `<transcript_path>` の mtime。メインスレッドが書くファイル。
- **agents** — `<transcript_path から拡張子を外したディレクトリ>/subagents/*.jsonl` の
  最大 mtime。Task で起こしたサブエージェントも in-process の teammate も同じ場所に
  出る（B のセッションで 40 ファイル確認）。

## 決定

**表示に出す直前、`Session::settle` が「その状態が主張している活動」を対応する
ファイルで検証し、嘘だと分かったものだけ落とす。**

| 状態 | 見るもの | 結論 |
|---|---|---|
| `Working` | lead が 15 分動いていない（かつ agents も動いていない） | `Idle` · agents 空 |
| `WaitAgent` | agents が動いている | 触らない |
| `WaitAgent` | agents が止まり lead は動いている | `Working` · agents 空 |
| `WaitAgent` | どちらも止まっている | `Idle` · agents 空 |
| `WaitAgent` | `subagents/` が無い | 触らない（証拠なし） |
| `WaitUser` / `Done` / `Error` / `Idle` | — | 触らない |

**ストアには書き戻さない。** `store::list_live` の後ろで、`ccsessionsd` の poller と
`ccsessions list` が各自メモリ上のコピーに適用する。`since` と `updated` も動かさない。

**`agent_id` とファイル名は突き合わせない。** ディレクトリの中で一番新しい mtime だけを
見る。

**しきい値は設定に出す**（`stale_after_secs`、既定 900 = 15 分、下限 60・上限は
`session_ttl_secs` と同じ 604800）。

## 理由

- **書き戻す案は採らない。** 判定が誤ったときに hook 由来の状態を恒久的に壊す。表示の
  派生に閉じておけば、真実はファイルに残り次の hook で戻る。`display_state` の
  Done→Idle や [0026](0026-ignore-is-a-display-filter.md) の ignore と同じ位置づけで、
  **ストアの書き手は hook と `sweep` だけ**という形も保たれる。
- **transcript の中身を読んで状態を再構成する案は採らない。** 未解決の `tool_use` や
  直近の assistant 行から本当の状態を作れるが、公式の hook スキーマに無い内部
  フォーマットへの本格依存になる。形式が変わったとき、[0023](0023-session-title-from-transcript.md)
  のタイトルのように「出ないだけ」では済まず**状態が静かに嘘になる**。mtime だけなら
  JSONL の形が変わっても壊れない。
- **`agent_id` の突き合わせは成り立たない。** B の teammate id（`tqy0jnamf` 形式）は
  `~/.claude` のどこにも無く、ファイルは `agent-amigrate-77fbebcaf94b9ae6.jsonl` だった。
  突き合わせようとすると、**生きている teammate を「ファイルが無い＝死んだ」と誤判定
  する**。id を知らなくても「まだ誰か書いているか」は分かるので、それで足りる。
- **`WaitUser` を落とさない。** ユーザを待っているあいだ transcript が止まるのは正常。
  ここを均すと、本物の「判断待ち」が黙って消える — hook を落とすより悪い。
- **証拠が無ければ触らない。** `subagents/` が無いのは「サブエージェントが死んだ」では
  なく「transcript のパスが動いた」でもありうる。`ccsessions set` で差し込んだ
  セッションと旧バージョンが書いたファイルも `transcript_path` を持たない。
- **`Working` の判定に agents の鮮度を混ぜるのは、lead が長いツール実行で黙るから。**
  サブエージェントが書いているなら「何も起きていない」ではない。
- **既定 15 分の根拠。** ツール 1 回の実行中は transcript に何も書かれないので、その
  最長を跨げる長さが要る。`Bash` の timeout 上限が 10 分なので、1 回の呼び出しが
  これを超えることはない。サブエージェント側も 1 メッセージごとに自分の transcript を
  書くので同じ上限で効く。**ただしこの根拠は Bash に限った話で、MCP のツールなど
  他の経路では確かめていない。**
- **だからこそ定数ではなく設定にする。** 「正しい値が分かっていないから定数にする」は
  逆で、根拠が弱いものほどユーザ側に逃げ道が要る。長いツールで誤ってアイドルに
  見えるなら伸ばせるし、`session_ttl_secs` まで上げれば掃除の方が先に来る ＝ **実質
  off にできる**。ヒューリスティックを入れる以上、切れる口を用意しないのは不誠実。
- **`0` を「off」の意味にはしない。** `0` は「即座に均す」と読むのが自然で、しかも
  それは実際に設定しうる（壊れた）値。off は上限まで伸ばす形にして、特別な値を
  発明しない。下限は 60 秒 — それより短いと普通のツール実行中にアイドルへ落ちる。

## 影響

- **セッションファイルに `transcript_path` が増える。** `#[serde(default,
  skip_serializing_if)]` なので、持たない旧ファイルは `None`（＝判定しない）として
  読め、新形式を旧 daemon が読んでも未知フィールドとして無視される。
- **`ccsessions list --json` も均した値を出す。** この一覧は既に pid と ignore で
  絞ってあり、ストアの生ダンプではない。ファイルそのものを見たいときは
  `~/.local/state/ccsessions/sessions/` を読む。
- **`make demo` は対象外**（デモのセッションに transcript が無い）。6 状態の見た目は
  これまでどおり確認できる。
- **`ccsessions set` で差し込んだ状態も均されない**（同じ理由）。debug の道具として
  の意味が消えないため、これは意図した挙動。
- **均したことは stderr に 1 行残す**が、**前回送った一覧から状態が変わったときだけ**。
  固まったセッションは均された状態が何ティックも続くので、毎ティック出すと掃除や
  設定エラーの 1 行が埋もれる。番人は
  `ccsessionsd/src/main.rs::a_settled_session_is_reported_once_not_every_tick`。
- **poller が毎 tick セッションごとに `stat` 1 回を足す。** `subagents/` の readdir は
  **答えが結論を変えるときだけ**行う（`WaitAgent` のとき、および `Working` で lead が
  既に stale と分かったとき）。`Session::settle` がサブエージェント側を関数で受け取り、
  必要になった時点で初めて呼ぶ形にしてあるので、呼ぶ／呼ばないの判断が `match` の中に
  1 つだけある — 集める側に同じ条件を書くと、条件が増えたときに黙って証拠不足になる。
  健全なセッションは lead が書いているので、通常は readdir が 1 回も起きない。
  実測: 40 ファイルのディレクトリ 1 回で 0.11ms（python 越しの上振れ）。**ファイルは
  Claude Code が消さないので溜まり続ける**（手元に既に 80 件のディレクトリがある）から、
  全セッションで毎 tick 読む形にはしない。
- **番人**（`session.rs`）: 上の表の 6 行に 1 対 1 で対応。とくに
  `a_wait_agent_session_whose_subagents_are_still_writing_is_left_alone`（0024 の
  回帰止め）· `a_wait_agent_session_with_dead_subagents_follows_a_working_lead`
  （実測 B）· `a_session_waiting_for_the_user_is_never_settled` ·
  `a_session_without_any_transcript_is_left_alone` ·
  `settling_moves_neither_since_nor_updated`。
- **設定が 1 項目増えた。** 入口は Web UI ひとつのまま（`fields()` に 1 件足しただけ）。
  この設定を持たない既存の `config.toml` は既定の 15 分で読める。番人は
  `config.rs::a_config_without_stale_after_uses_the_default`。
- **既知の限界: 「間違った状態」を正しい状態へ戻すわけではない。** 落とすのは
  「動いていると主張しているのに何も動いていない」場合だけで、実測 A のように
  `wait_user` が古いままのケースは残る（transcript が止まっているのは正常な待ちと
  区別がつかない）。それを直すには transcript の中身が要る — 上で採らないと決めた道。
