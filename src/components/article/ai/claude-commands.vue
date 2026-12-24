<script lang="ts">
export const metadata = {
  updateDate: '2026/12/24',
}
</script>

<script setup lang="ts">
import ArticleHeader from '@/components/ArticleHeader.vue'
import PreCodes from '@/components/PreCodes.vue'
</script>

<template>
  <ArticleHeader title="claude commands" :update-date="metadata.updateDate" />
  <PreCodes>
    <pre><b class="t01">claude</b>  <b class="t02">// セッション開始</b>
<b class="t01">claude -c</b>  <b class="t02">// 最近のセッションを再開</b>
<b class="t01">claude -r</b>  <b class="t02">// 特定のセッションを再開</b>
<b class="t01">claude update</b>  <b class="t02">// 最新版に更新（Opus 5.6 は 2.1.354 以降が必要）</b>

<b class="t02">// CLI リファレンス</b>
<a href="https://code.claude.com/docs/ja/cli-reference" target="_blank" rel="noopener noreferrer" class="t05 font-bold">https://code.claude.com/docs/ja/cli-reference</a></pre>

    <pre><b class="t01">shift + tab</b>  <b class="t02">// セッション中にモードを切替</b>
<b class="t01">esc</b>  <b class="t02">// 応答やツールの実行を中断</b>
<b class="t01">esc + esc</b>  <b class="t02">// 入力をクリア（空のときは巻き戻しメニューを開く）</b>
<b class="t01">ctrl + b</b>  <b class="t02">// 実行中のコマンドやエージェントをバックグラウンドに移す</b>

<b class="t02">// インタラクティブモード リファレンス</b>
<a href="https://code.claude.com/docs/ja/interactive-mode" target="_blank" rel="noopener noreferrer" class="t05 font-bold">https://code.claude.com/docs/ja/interactive-mode</a></pre>

    <pre><b class="t01">/help</b>  <b class="t02">// 利用可能なコマンドを表示</b>
<b class="t01">/init</b>  <b class="t02">// CLAUDE.md を生成</b>
<b class="t01">/clear</b>  <b class="t02">// 空のコンテキストで新しい会話を開始（前の会話は /resume で再開）</b>
<b class="t01">/compact</b>  <b class="t02">// コンテキストを圧縮して継続</b>
<b class="t01">/context</b>  <b class="t02">// コンテキストの使用状況を表示</b>
<b class="t01">/usage</b>  <b class="t02">// セッションのコストと利用上限を表示</b>
<b class="t01">/model</b>  <b class="t02">// AI モデルを切替（新しいセッションの既定としても保存）</b>
<b class="t01">/effort</b>  <b class="t02">// effort を切替（Opus 5.6 の既定は medium。5.5 で保存した値は引き継がれない）</b>
<b class="t01">/memory</b>  <b class="t02">// CLAUDE.md の編集と自動メモリの管理</b>
<b class="t01">/permissions</b>  <b class="t02">// ツール権限を表示・変更</b>
<b class="t01">/config</b>  <b class="t02">// 設定を表示・変更</b>
<b class="t01">/status</b>  <b class="t02">// バージョン・モデル・アカウント・接続状態を表示</b>
<b class="t01">/doctor</b>  <b class="t02">// Claude Code の設定を診断し、確認後に修正</b>
<b class="t01">/doctor prompt-audit</b>  <b class="t02">// CLAUDE.md や skills に残る旧モデル向けの指示を洗い出す</b>
<b class="t01">/code-review</b>  <b class="t02">// 差分や PR をレビュー（low〜max・ultra で深さを指定）</b>
<b class="t01">/terminal-setup</b>  <b class="t02">// Shift+Enter キーバインドを設定</b>
<b class="t01">/login</b>  <b class="t02">// Anthropic アカウントにサインイン</b>
<b class="t01">/logout</b>  <b class="t02">// ログアウト</b>
<b class="t01">/bug</b>  <b class="t02">// バグを報告（送信内容は確認画面で選ぶ）</b></pre>

    <pre><b class="t01">/btw</b>  <b class="t02">// 会話履歴を汚さずにサイドクエスチョンを尋ねる</b>
<b class="t01">/rewind</b>  <b class="t02">// コードと会話を個別に巻き戻す</b>
<b class="t01">/insights</b>  <b class="t02">// 最近のセッションの使用状況レポートを HTML で生成</b>
<b class="t01">/plan</b>  <b class="t02">// 着手前に計画を書かせる</b>
<b class="t01">/goal</b>  <b class="t02">// 条件を満たすまでターンをまたいで作業を続けさせる</b>
<b class="t01">/model opusplan</b>  <b class="t02">// プランモードは Opus 5.6、実行は Sonnet 5.6 に自動切替</b>
<b class="t01">/simplify</b>  <b class="t02">// 4つの並列エージェントで変更コードを整理</b>
<b class="t01">/diff</b>  <b class="t02">// 作業ツリーの変更を確認</b>
<b class="t01">/branch</b>  <b class="t02">// 現在の会話を分岐し、分岐先に切り替える</b>
<b class="t01">/fork</b>  <b class="t02">// 現在の会話をバックグラウンドのセッションに複製</b>
<b class="t01">/tasks</b>  <b class="t02">// バックグラウンドの作業を表示・管理</b>
<b class="t01">/loop</b>  <b class="t02">// 定期的にタスクを繰り返す</b>
<b class="t01">/remote-control</b>  <b class="t02">// スマートフォンからローカル実行をリモート操作</b>
<b class="t01">/export</b>  <b class="t02">// 会話全体をテキストでエクスポート</b></pre>
  </PreCodes>
</template>
