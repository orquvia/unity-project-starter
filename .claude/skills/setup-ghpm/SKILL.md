---
name: setup-ghpm
description: GitHub Projects v2を扱うSkill群「ghpm」のうち、読み取り中心の5つ（ghpm-shared、ghpm-init、ghpm-status、ghpm-view、ghpm-suggest）を、指定されたプロジェクトの.claude/skills/へ導入する。固定したコミットのファイルを配布元から取得し、ハッシュが一致するか確認してから配置する。ファイルの取得と配置を行うため、`/setup-ghpm`と入力されたときだけ実行する。
disable-model-invocation: true
---

# ghpmの導入

[ghpm](https://github.com/jackchuka/ghpm)（jackchuka氏、MIT License）は、GitHub Projects v2の状況をエージェントから読むためのSkill群である。
このSkillは、そのうち5つを1つのプロジェクトへ導入する。
ghpmのファイルはこのSkillに同梱していない。
内容を確認済みのコミットから、導入のたびに取得する。

## 導入するもの

| Skill | 内容 |
|---|---|
| `ghpm-shared` | 他の4つが参照する共通の説明。単体では使わない |
| `ghpm-init` | プロジェクトの項目とビューを読み、`.ghpm/`に設定とキャッシュを作る |
| `ghpm-status` | プロジェクト全体の状況を一覧にする |
| `ghpm-view` | 保存済みのビューや条件で項目を絞り込む |
| `ghpm-suggest` | 次に着手するIssueを提案する |

`ghpm-work`（担当の割り当てからドラフトPRの作成まで進める）と`ghpm-issue`（Issueを作成する）は導入しない。
`ghpm-work`は実装の進め方を扱う他のSkillと役割が重なり、確認なしでGitHubへ書き込む箇所があるためである。
依頼でこの2つの導入を求められた場合は、このSkillの対象外であることを伝え、ファイルの内容を読んでから判断するよう勧める。

## 固定しているコミット

- リポジトリ：`jackchuka/ghpm`
- コミット：`d2f4686f6673400906c86d79afa12515d9748e14`（v0.1.1、2026-12-12に全ファイルを読んで確認）
- 取得URL：`https://raw.githubusercontent.com/jackchuka/ghpm/d2f4686f6673400906c86d79afa12515d9748e14/<パス>`

対象の12ファイルとSHA-256は次のとおり。

| パス | SHA-256 |
|---|---|
| `LICENSE` | `ccb163626ae02995c18ce50860e61494fb8b70b36fdd395e01e7d0ffeb66d557` |
| `skills/ghpm-shared/SKILL.md` | `236997627390460d3575bb22b274139220b21285308e8fbbceeb457f599de81c` |
| `skills/ghpm-shared/references/cache.md` | `15e2418dec498180e3c5c5c80f92884ae663c198d694dcd99ebb5669d904a6d4` |
| `skills/ghpm-shared/references/filter.md` | `54a04725a4c34806596c7ef0af74083f97633c8dd2f8d59fe283ea3553c2a599` |
| `skills/ghpm-shared/references/format.md` | `70a89b3952d0d9298ab6935b9e27a97d349bfc52306f0aafd5529f6fa3e9225f` |
| `skills/ghpm-shared/references/integrations.md` | `7c863759d899ef904baab9a15e2b541d70c1ffa146d329af4499be241a193f73` |
| `skills/ghpm-shared/references/prompts.md` | `4c19c38e275bf4ec10605a9a88704e327d745b942e29b67ee0f3af09ea2826a8` |
| `skills/ghpm-shared/references/session.md` | `adeb3754ae657e65806a54d40d2a565ac6e68607f5e7f731071e6a137db230fc` |
| `skills/ghpm-init/SKILL.md` | `44c3e9772fe5c9f108033049a6c9df7ad7d9b47a3acf9971aaf1e09421019e15` |
| `skills/ghpm-status/SKILL.md` | `229fdb5e50539b443b4a08b66709d0495f0c90494e5179d18bba283f8b4a9750` |
| `skills/ghpm-view/SKILL.md` | `5e686aa4c999de9490e1fd8ff94890c314a682fa64cf77fc16bca357204571ee` |
| `skills/ghpm-suggest/SKILL.md` | `fe646b221b1988f7ed6efad2059688753f143dd6ec49eda85adebe6a4fe31b4b` |

## 手順

1. 導入先を確定する。依頼でプロジェクトのパスが指定されていればそこ、なければ現在のプロジェクトのルートとする。ユーザーホームの`~/.claude/`は、依頼で明示されたときだけ対象にする。
2. 導入先の`.claude/skills/`に、`ghpm-`で始まるディレクトリが既にあるかを確認する。ある場合は上書きせず、内容の差をユーザーに示して判断を仰ぐ。
3. 12ファイルを取得URLから一時ディレクトリへダウンロードする。導入先へ直接保存しない。改行コードを変換しない。
4. 取得した各ファイルのSHA-256を計算し、上の表の値と一致するか確認する。1つでも一致しなければ、何も配置せずに中止し、一致しなかったパスと計算した値をユーザーに伝える。URL、コミット、ハッシュを推測で書き換えない。
5. すべて一致したら、`skills/`以下のディレクトリ構成を保って、導入先の`.claude/skills/`へ配置する。たとえば`skills/ghpm-shared/references/cache.md`は`.claude/skills/ghpm-shared/references/cache.md`になる。ファイルの内容は変更しない。
6. `LICENSE`を`.claude/skills/ghpm-shared/LICENSE`として配置する。MIT Licenseは、複製に著作権表示と許諾表示を含めることを求めている。
7. 導入先がGitリポジトリの場合、配置したファイルをコミット対象にするかをユーザーに確認する。確認なしにコミットしない。
8. 結果を報告する。配置先、ハッシュが一致したか、コミット対象にしたかを分けて書く。続けて、次の節の内容をユーザーに伝える。

`ghpm-init`の実行、フックの追加、`gh`の権限変更は、このSkillでは行わない。

## 導入後にユーザーへ伝えること

- 使い始めるには、導入先で`/ghpm-init <プロジェクトのURL>`を実行する。`gh`の認証と、トークンの`project`権限が必要である。
- `ghpm-init`は、`.claude/settings.local.json`へフックを追加するかを尋ねる。このフックは発言のたびにシェルコマンドを実行する。フックがなくても5つのSkillは使えるので、必要になるまで断ってよい。
- `ghpm-init`は`.ghpm/`を作り、`.gitignore`に`.ghpm/`を追記する。プロジェクトの全項目が`.ghpm/cache.json`に保存される。項目が1000件を超えると、超えた分は取得されない。
- 導入したSkillの本文には、導入していない`ghpm-work`と`ghpm-issue`への案内が残っている。`/ghpm-work`を実行するよう表示されても、そのSkillは存在しない。
- Claude CodeはSkillのディレクトリの変更を検出するため、配置したSkillは実行中のセッションでも使えるようになる。一覧に表示されない場合は`/reload-skills`を実行する。

## 確認できていないこと

- Windowsでの動作。`ghpm-suggest`は起動時に`2>/dev/null`を含むコマンドを実行する。PowerShellで実行された場合は、現在のリポジトリやブランチの情報を取得できない可能性がある。その場合もSkillは、取得できた情報だけで提案を続ける作りになっている。
- 個人が所有するプロジェクトと組織が所有するプロジェクトの両方で`ghpm-init`が完了するか。

## コミットを更新するとき

配布元の新しいコミットで、対象の全ファイルを読み直す。
GitHubへの書き込み、フック、実行するコマンドに変更がないかを確かめる。
そのうえで、コミット、取得URL、12個のSHA-256を、このファイルと配布元リポジトリの出典記録の両方で更新する。
