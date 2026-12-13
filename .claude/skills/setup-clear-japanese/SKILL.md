---
name: setup-clear-japanese
description: Claude Codeのoutput style「clear-japanese」を、指定されたプロジェクトの.claude/output-styles/へ導入する。固定した版を配布元から取得し、ハッシュが一致するか確認してから配置する。ファイルの取得と配置を行うため、`/setup-clear-japanese`と入力されたときだけ実行する。Codexには適用しない。
disable-model-invocation: true
---

# clear-japaneseの導入

Claude Code向けoutput style「clear-japanese」を、1つのプロジェクトへ導入する手順。
原文はこのSkillに同梱していない。
配布元のGistにライセンス表記が見当たらないため、固定した版を導入のたびに取得する。

## 固定している版

| 項目 | 値 |
|---|---|
| 配布元 | https://gist.github.com/yuuichieguchi/de2bcab38daba836e1898939630c344e |
| 取得URL | https://gist.githubusercontent.com/yuuichieguchi/de2bcab38daba836e1898939630c344e/raw/8d139d29f3d189a8fc78fe04c46e9a367c621c96/clear-japanese.md |
| SHA-256 | `c1f3df5a7e075e23e4d8515d8a946b31b2b801eab98dde9166af008ee1d8b299` |
| 確認日 | 2026-12-12 |

## 手順

1. 導入先を確定する。依頼でプロジェクトのパスが指定されていればそこ、なければ現在のプロジェクトのルートとする。ユーザーホームの`~/.claude/`は、依頼で明示されたときだけ対象にする。
2. 導入先の`.claude/output-styles/clear-japanese.md`が既にあるかを確認する。ある場合は上書きせず、内容の差をユーザーに示して判断を仰ぐ。
3. 取得URLから一時ディレクトリへダウンロードする。導入先へ直接保存しない。
4. 取得したファイルのSHA-256を計算し、上の値と一致するか確認する。一致しなければ配置せずに中止し、計算した値をユーザーに伝える。URLやハッシュを推測で書き換えない。
5. ハッシュが一致したファイルを、導入先の`.claude/output-styles/clear-japanese.md`へUTF-8のまま配置する。
6. `keep-coding-instructions: true`をfrontmatterへ加えるかをユーザーに確認する。依頼で指定済みならそれに従う。既定値は`false`で、その場合はClaude Code組み込みの開発向け指示が外れるため、実装作業に使うプロジェクトでは加えることを勧める。加えた場合、配置したファイルは原文と1行異なる。
7. 導入先がGitリポジトリの場合、配置したファイルをコミット対象にするかをユーザーに確認する。コミットすると、ライセンス表記のない原文をそのリポジトリで再配布することになる。対象にしない場合は`.git/info/exclude`へ追記する案を示す。
8. styleの選択方法を示す。設定ファイルは確認なしに変更しない。
   - 個人だけで使う：導入先で`/output-style clear-japanese`を実行する。選択は`.claude/settings.local.json`へ保存される。
   - プロジェクトの既定にする：`.claude/settings.json`の`outputStyle`へ`clear-japanese`を設定する。そのリポジトリを使う全員に適用される。
9. 結果を報告する。配置先、ハッシュが一致したか、`keep-coding-instructions`の有無、コミット対象にしたか、styleを選択済みかを分けて書く。

## 確認できていないこと

- ユーザー設定とプロジェクトの両方に同名のstyleがあるとき、どちらが使われるかは公式資料に記載がない。両方に置く場合は、導入後の応答で確かめる。
- Claude Codeは起動時にstyleファイルを読むため、実行中のセッションで配置した場合は再起動後に反映される。
- `keep-coding-instructions`は完全版のシステムプロンプトにだけ適用される。

## 版を更新するとき

配布元の新しい版を読み、取得URLとSHA-256をこのファイルと配布元リポジトリの出典記録の両方で更新する。
