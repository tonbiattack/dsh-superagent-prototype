# AIエージェントにIssue実装を任せる仕組み：DSH Superagentの委任・検証・マージ制御

## はじめに

GitHubのIssueにラベルを付けると、AIエージェントが調査から実装、テスト、プルリクエストの作成まで進め、条件がそろえばマージする。このような自動化を考えるとき、難しいのはエージェントにコードを書かせる部分だけではありません。

誰の依頼なら実行してよいのか、作業をどこで行うのか、テストが通ったと誰が判断するのか、マージしてよい条件を満たしたのか、処理が途中で止まったあと何をやり直すのか。これらを決めなければ、自動化は便利な道具ではなく、予測できない変更を作る仕組みになります。

この記事では、DSH（DeepSeek Harness）でIssueの自動実装を試す研究用プロトタイプ`dsh-superagent`の実装を読み、委任と制御の境界を整理します。対象は[`tonbiattack/dsh-superagent-prototype`](https://github.com/tonbiattack/dsh-superagent-prototype)のコミット[`2b2147ba`](https://github.com/tonbiattack/dsh-superagent-prototype/tree/2b2147ba1f385a47accc362c635c68bbe0ef400a)です。

この記事で扱うのは、機能の紹介ではなく、次の4点です。

- Issueのラベルと操作者を、どのように実行の入口として確認しているか
- エージェントの作業環境と、テスト結果の検証を、どこで分けているか
- マージの条件と、再起動後に状態を確定できない場合の扱い
- テストで確認できた範囲と、まだ確認できていない範囲

最初に断っておくと、このプロトタイプは本番運用向けに完成した製品ではありません。ドキュメントにも未検証の経路があり、私の環境でもWindows上で全体のテストを通過できていません。本文では、コードとテストで確認した事実と、まだ確認していない事項を分けて書きます。

## 全体像：ラベルからマージまで

処理の流れは、Issueを監視する部分、実行を管理する部分、変更を届ける部分に分かれています。

```mermaid
flowchart LR
    A[Issueにautopilotラベル] --> B[Pollerが作者とラベル操作者を確認]
    B --> C[Queueにジョブを登録]
    C --> D[Schedulerが同時実行数と作業先を確認]
    D --> E[専用worktreeとbranchでworkerを起動]
    E --> F[ホストが検証コマンドを実行]
    F -->|失敗| G[理由を記録して再実行を待つ]
    F -->|成功| H[branchをpushしてPRを作成または再利用]
    H --> I[mergeVerdictで条件を確認]
    I -->|条件未達| J[PRを開いたまま理由を記録]
    I -->|条件合格| K[head SHAを指定してmerge]
```

この流れで重要なのは、PollerやSchedulerが直接エージェントを起動しないことです。キューに入ったジョブは既存のTrigger、Eval、Ticket、Mandateの経路に渡されます。[`AutopilotScheduler`](https://github.com/tonbiattack/dsh-superagent-prototype/blob/2b2147ba1f385a47accc362c635c68bbe0ef400a/src/app/autopilot-scheduler.ts#L57-L64)のコメントには、こう書かれています。

> It starts nothing itself. A job becomes a Trigger, the main Session assesses it as any other candidate, and the accept creates the Ticket, its Mandate, its Assignment and its isolated directory.

自動実装の専用経路を作るのではなく、通常の委任と同じ評価と承認の仕組みに通す。これが、同時実行数や権限の判断を一か所に保つための設計です。

ジョブの識別子は、リポジトリ名ではなくGitHubの不変IDとIssue番号の組です。リポジトリ名を変更しても同じジョブとして扱えるようにするためです（[`autopilot.ts`](https://github.com/tonbiattack/dsh-superagent-prototype/blob/2b2147ba1f385a47accc362c635c68bbe0ef400a/src/autopilot.ts#L51-L57)）。また、同時実行数は全体とリポジトリごとの両方で制限し、実行中のジョブ数で判定します（[`hasCapacity`](https://github.com/tonbiattack/dsh-superagent-prototype/blob/2b2147ba1f385a47accc362c635c68bbe0ef400a/src/autopilot.ts#L62-L70)）。

## 入口：ラベルだけでなく、誰が付けたかを見る

Issueの作者が許可された人であれば、そのIssueにラベルを付けるだけでAIを動かせる、という設計は単純です。しかし、GitHubでは書き込み権限のある第三者が、他人のIssueにラベルを付けることもできます。Issueの作者と、実行を依頼した人が同じとは限りません。

そこで、この実装ではラベルの有無に加えて、最新のラベル付与イベントの操作者を確認します。

```ts
// src/app/autopilot-poller.ts の要点
// ラベル操作者を取得できない場合も「依頼なし」として扱う
const by = labelled.get(issue.issue)
const reason =
  !eligible(issue, settings, allowed)
    ? ineligibleReason(issue, settings, allowed)
    : by === undefined
      ? `the ${label} label has no recorded author, so it cannot be shown to be a request`
      : !allowed.some(id => id.toLowerCase() === by.toLowerCase())
        ? `${by} applied the ${label} label but may not originate work`
        : undefined
```

この確認にはいくつか細かい決め事があります。

- 作者は、設定された許可リストに含まれている必要があります（[`eligible`](https://github.com/tonbiattack/dsh-superagent-prototype/blob/2b2147ba1f385a47accc362c635c68bbe0ef400a/src/autopilot.ts#L104-L111)）。
- ラベルを付けた人は、作者と同じ許可リストに含まれている必要があります（[`poller.ts`](https://github.com/tonbiattack/dsh-superagent-prototype/blob/2b2147ba1f385a47accc362c635c68bbe0ef400a/src/app/autopilot-poller.ts#L107-L112)）。
- ラベル付与の記録が見つからない場合、依頼の記録がないものとして扱い、ジョブを飛ばします。
- 同じラベルが複数回付与された場合は、最新の付与イベントを見ます（[`labelledBy`](https://github.com/tonbiattack/dsh-superagent-prototype/blob/2b2147ba1f385a47accc362c635c68bbe0ef400a/src/app/autopilot-poller.ts#L31-L40)）。
- キューに入ったあとでも、Issueが閉じたりラベルが外れたりした場合は起動しません。

この部分は、暗号学的な認証ではありません。GitHubのイベント記録を根拠にした、運用上の入口制御です。読めないIssueや、応答が壊れたIssueを勝手に閉じたものとして扱わない点は、安全側の実装だと感じます（[`openIssues`](https://github.com/tonbiattack/dsh-superagent-prototype/blob/2b2147ba1f385a47accc362c635c68bbe0ef400a/src/app/autopilot-poller.ts#L149-L155)）。

## 実行環境：worktreeは分けるが、権限は分けない

ジョブは、リポジトリごとに設定されたチェックアウトの中に、Issue専用のworktreeとブランチを作って実行します。ブランチ名は`agent/issue-<番号>`です（[`jobBranch`](https://github.com/tonbiattack/dsh-superagent-prototype/blob/2b2147ba1f385a47accc362c635c68bbe0ef400a/src/autopilot.ts#L56-L59)）。人間が使っている作業ツリーと同じ場所で変更してしまう事故を避けるためです。

起動時には、リポジトリのoriginが想定どおりかを確認し、そのうえでIssueを再取得します。ロックはジョブごととセッションごとに取り、1セッションを2つのジョブが同時に使わないようにしています。attemptsはTriggerを渡す前に加算されます（[`scheduler.ts`](https://github.com/tonbiattack/dsh-superagent-prototype/blob/2b2147ba1f385a47accc362c635c68bbe0ef400a/src/app/autopilot-scheduler.ts#L101-L138)）。

ここで気をつけたいのは、worktreeとブランチによる分離が、OSレベルでの権限分離ではないことです。ドキュメント[`003-execution.md`](https://github.com/tonbiattack/dsh-superagent-prototype/blob/2b2147ba1f385a47accc362c635c68bbe0ef400a/docs/003-execution.md)には、コマンドやディレクトリの制限は「defaults, not a security boundary」と書かれています。workerは起動したユーザーの権限で動き、絶対パスを指定したコマンドを実行できる余地があります。

つまり、許可リストに載った人がラベルを付けて実行できるということは、そのエージェントにコード変更とコマンド実行を許すことに近い、という前提が必要です。worktreeは変更の衝突を減らす仕組みであり、悪意あるプロンプトの実行を封じるサンドボックスではありません。

## 検証：エージェントの申告ではなく、ホストが終了コードを見る

実装が完了したという宣言は、テストが通った証拠になりません。このプロトタイプでは、workerの完了報告を受けてから、ホスト側が設定された検証コマンドを実行します。

```ts
// src/app/autopilot-validation.ts の要点
const { stdout, stderr } = await exec('/bin/sh', ['-c', command], {
  cwd: directory,
  timeout: settings.validationTimeoutSeconds * 1000,
  maxBuffer: 8 * 1024 * 1024,
  env: { ...process.env, CI: '1' },
})
const output = `${stdout}${stderr}`.trim().slice(-4000)
return { passed: true, command, ...output ? { output } : {} }
```

検証コマンドが未設定なら、何も検証していないので不合格です。コマンドが起動できない場合やタイムアウトした場合も不合格です。合格の根拠にするのは、終了コードが0だったことだけです（[`validate`](https://github.com/tonbiattack/dsh-superagent-prototype/blob/2b2147ba1f385a47accc362c635c68bbe0ef400a/src/app/autopilot-validation.ts#L26-L46)）。

出力は末尾4000文字だけを保存します。テストのログは大きくなり得るため、ジョブの記録を無制限に増やさない判断です。検証で不合格になると、そのパスの配信は打ち切られ、理由がジョブに記録されます。チケットがreadyのままなら、次のスケジューリングパスで再び検証と配信が試されます。

設定には試行回数の上限`maxFixAttempts`がありますが、このコミットでは、回数を見て自動再試行を止める`mayRetry`や`retryable`を実行経路から呼んでいる箇所を確認できませんでした。一方、人間が再試行する操作は試行回数を0に戻します。ただし、既にTriggerやPRなどの実行履歴があるジョブは、そのまま再キューできません（[`autopilot-queue.ts`](https://github.com/tonbiattack/dsh-superagent-prototype/blob/2b2147ba1f385a47accc362c635c68bbe0ef400a/src/app/autopilot-queue.ts#L133-L144)）。

検証コマンドはホストが`/bin/sh -c`で実行するため、設定したコマンド文字列はそのままシェルに渡ります。ここでも権限の境界は、設定したコマンドの範囲内にあります。

## マージ：条件を列挙し、未知を推測で埋めない

検証が通ると、設定に従ってブランチをpushし、プルリクエストを作成するか既存のものを再利用します。すでにマージ済みのPRがある場合、同じcommitなら二重にマージしません。pushはforce pushではなく、通常のpushだけです（[`deliver`](https://github.com/tonbiattack/dsh-superagent-prototype/blob/2b2147ba1f385a47accc362c635c68bbe0ef400a/src/app/autopilot-delivery.ts#L135-L170)）。

マージの可否は`mergeVerdict`で判定します。実装では、次の条件を順に確認しています（[`mergeVerdict`](https://github.com/tonbiattack/dsh-superagent-prototype/blob/2b2147ba1f385a47accc362c635c68bbe0ef400a/src/app/autopilot-delivery.ts#L49-L81)）。

- 自動マージが有効か
- PRがまだ開いていて、マージされていないか
- ベースブランチと競合していないか
- GitHubの`mergeable_state`が、マージ可能とされる状態か
- 必須チェックに失敗や実行中のものがないか
- 必須チェックの確認が有効な場合、実行記録が見つからず未実行のものが残っていないか
- 必要な承認数に足りているか。承認数が取得できない場合は0として扱う

条件未達の場合はPRを開いたまま、理由をジョブに記録します。後続のスケジューリングで、チェックが完了するなどして理由が解消すれば、同じPRに対して再試行します。

面白いのは、`mergeable_state`が`unknown`の場合を拒否理由にしていない点です。GitHubはpush直後にマージ可否を計算中であることがあり、`unknown`を即座に拒否すると、本来マージできるPRを待たせ続けることになります。逆に`unknown`を「マージ可」と決めつかず、実際のmerge APIを最終判断にします。マージ時には、確認したcommitのSHAを指定するため、その間にブランチが進んでいればマージされません。

ここまでの制御は、ブランチ保護を迂回するものではないとコメントにも明記されています。ただし、後述するとおり、保護されたブランチでの実マージはまだ検証されていません。

## 再起動後は、分からない状態を分からないままにする

自動処理で厄介なのは、正常系よりも再起動後の処理です。処理が止まったとき、PRがマージ済みなのか、commitはpush済みなのか、Issueは閉じたのかが分からないことがあります。

この実装では、再起動時に確認する事実を真偽値ではなく`boolean | 'unknown'`で扱います（[`autopilot-recovery.ts`](https://github.com/tonbiattack/dsh-superagent-prototype/blob/2b2147ba1f385a47accc362c635c68bbe0ef400a/src/app/autopilot-recovery.ts#L1-L24)）。

```ts
// 再起動後の判定の要点
if (facts.pull?.merged === true) return { action: 'settle', state: 'done', reason: 'マージ済み' }
if (job.state === 'queued') return { action: 'requeue', reason: '未着手' }
if (facts.open === true) return { action: 'resume', reason: 'Ticketが開いている' }
if (job.prNumber && facts.pull?.merged === false) return { action: 'resume', reason: 'PRが開いている' }
if (job.commitSha && facts.commitLanded === true) return { action: 'resume', reason: 'commitはブランチの先頭にある' }

const unknown = [
  ...facts.ticket === 'unknown' ? ['ticket'] : [],
  ...facts.open === 'unknown' ? ['open'] : [],
  ...facts.branch === 'unknown' ? ['branch'] : [],
  ...facts.commitLanded === 'unknown' ? ['commit'] : [],
  ...facts.pull?.merged === 'unknown' ? ['pull'] : [],
]
if (unknown.length) return { action: 'wait', reason: '事実を確定できないため、何も変更しない' }
if (facts.ticket === false) return { action: 'fail', reason: 'Ticketがない' }
if (facts.branch === false) return { action: 'fail', reason: 'ブランチがない' }
return { action: 'fail', reason: '結果がないままTicketが終了した' }
```

判断の順番にも意味があります。PRがマージ済みなら、ほかの状態がどうであれ仕事は終わっています。Ticketが開いているなら、既存のExecutor側の回復処理に任せられます。確認できなかった事実が1つでもあれば、仕事をやり直したり失敗にしたりせず、次のパスで再確認します。

これは「不明なら安全な方に倒す」という単純な話ではなく、既に終わっている仕事をやり直さないための設計です。再試行して同じブランチにもう一度commitしたり、まだ生きている仕事を失敗扱いにして変更を捨てたりするより、保留のまま待つ方を選んでいます。

## 技術スタックと採用理由

このプロトタイプは、DSHのbundleとしてNode.jsとTypeScriptで書かれています。DSH自体がNode.js上で動き、セッションやコマンド実行の型定義を同じ言語で扱えるため、ホストの仕組みと接続しやすい構成です。ビルドとテストには`tsdown`と`vitest`、パッケージ管理には`pnpm`を使っています。

実行時の依存は`proper-lockfile`と`zod`の2つです。リポジトリの[`package.json`](https://github.com/tonbiattack/dsh-superagent-prototype/blob/2b2147ba1f385a47accc362c635c68bbe0ef400a/package.json)では、Node.jsのバージョンが`^22.19.0 || >=24.0.0`、DSHが`^0.2.1-alpha.2`として指定されています。

- `zod`は、GitHub APIから受け取るIssue、ラベル付与イベント、プルリクエスト、チェック結果などをスキーマで検証するために使います。外部の応答を型なしの値として扱わず、想定した形かを境界で確かめるためです（[`PullSchema`](https://github.com/tonbiattack/dsh-superagent-prototype/blob/2b2147ba1f385a47accc362c635c68bbe0ef400a/src/sources/github-pull.ts#L9-L17)）。
- `proper-lockfile`は、ジョブとセッションのロックを複数プロセス間で共有するために使います。ロックの更新が届かないまま600秒経過した場合は、別のプロセスが引き継げるようにしています（[`autopilot-locks.ts`](https://github.com/tonbiattack/dsh-superagent-prototype/blob/2b2147ba1f385a47accc362c635c68bbe0ef400a/src/app/autopilot-locks.ts#L16-L20)）。

認証情報や秘密鍵をコードに埋め込まず、GitHubへの操作はホストが持つコマンド実行の仕組みを通す設計です。

## テストで確認したこと、未確認のこと

この記事の執筆時点で、私が確認した範囲は次のとおりです。

- Windows上で、`autopilot.ts`、`autopilot-delivery.ts`、`autopilot-queue.ts`のテスト97件を実行し、すべて成功しました。この範囲は、キューや同時実行数の計算、マージ可否の判定、再起動時の回復判断などのロジックです。
- ラベルの操作者確認や、閉じたIssue・ラベルが外れたIssueの起動前skipは、PollerとRuntimeのソースおよびテストに実装されています。ただし、RuntimeのテストはこのWindows環境で通過していません。
- 実際の自動実装を、Issueからマージまで一通り実行する操作検証は、この記事では行っていません。

一方で、確認できていないこともあります。

- `pnpm check`の全体は、WindowsではPOSIX前提のコマンドや権限の違いにより失敗しました。WSL2にはNodeとpnpmを入れていないため、全テストをWSL2で再実行できていません。
- 実GitHubリポジトリを使うマージテストは環境変数を設定したときだけ動きます。今回は未設定だったためskipされました。ドキュメントでも、保護されたブランチでの実マージは未検証とされています。
- workerが実際のOSユーザー権限でどこまで操作できるかは、設定したコマンドや環境によって変わります。このプロトタイプが、任意のプロンプトに対して安全であることを保証するテストはありません。

## まとめ

Issueにラベルを付けるだけでAIに実装を任せるには、エージェントにコードを書かせる以外の仕組みが必要です。

- ラベルだけでなく、そのラベルを誰が付けたかと、Issueの作者が許可されているかを見る
- worktreeとブランチで変更は分けるが、OSレベルでの権限分離にはならないと理解する
- 完了報告ではなく、ホストが実行した検証コマンドの終了コードで判定する
- マージ条件を列挙し、不明な状態を推測で埋めず、merge APIとhead SHAで確定させる
- 再起動後に状態を確定できなければ、仕事をやり直さず、次の確認まで待つ
- テストで確認した範囲と、実環境ではまだ確認していない範囲を分けて説明する

この実装の価値は、自動化を「賢いエージェントがIssueを解決する」という話で終わらせず、入口・実行・検証・配送・回復の各段階に判断を置いていることだと考えています。自由度を上げるほど、どの判断をコードに残すかが重要になります。

## 参考資料

- [dsh-superagent-prototype リポジトリ](https://github.com/tonbiattack/dsh-superagent-prototype/tree/2b2147ba1f385a47accc362c635c68bbe0ef400a)
- [Issue #35：技術記事作成](https://github.com/tonbiattack/dsh-superagent-prototype/issues/35)
- [ドキュメント：Issue autopilot fork](https://github.com/tonbiattack/dsh-superagent-prototype/blob/2b2147ba1f385a47accc362c635c68bbe0ef400a/docs/009-issue-autopilot-fork.md)
- [ドキュメント：Issue autopilot usage](https://github.com/tonbiattack/dsh-superagent-prototype/blob/2b2147ba1f385a47accc362c635c68bbe0ef400a/docs/012-issue-autopilot-usage.md)
- [ソース：autopilot-poller.ts](https://github.com/tonbiattack/dsh-superagent-prototype/blob/2b2147ba1f385a47accc362c635c68bbe0ef400a/src/app/autopilot-poller.ts)
- [ソース：autopilot-delivery.ts](https://github.com/tonbiattack/dsh-superagent-prototype/blob/2b2147ba1f385a47accc362c635c68bbe0ef400a/src/app/autopilot-delivery.ts)
- [ソース：autopilot-recovery.ts](https://github.com/tonbiattack/dsh-superagent-prototype/blob/2b2147ba1f385a47accc362c635c68bbe0ef400a/src/app/autopilot-recovery.ts)
