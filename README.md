# AIが失敗するたびに注意書きを足していたら、きりがない

「必ず本人確認をすること」と何度書いても、AIは昨日守った手順を今日は飛ばします。だから私は、次へ進んでいい条件のほうを、プログラムに書いておきます。

この記事に合わせて用意したものです。記事:https://ai-sns-site.pages.dev/a/keep-ai-on-track-with-scripts

## 試す

Claude Code か Codex に、こう頼んでください。

> https://github.com/MGC-inc/article-keep-ai-on-track-with-scripts を読んで、何ができるか説明してから、例を動かして見せて。

## 入っているもの

| どこ | 何 |
|---|---|
| [`leash/`](leash/) | AIに仕事を少しずつ渡すCLI |
| [`data/which-tool.csv`](data/which-tool.csv) | Langflowは画面で部品をつないで作り、LangGraphは段階と行き先を自分で書いて作る。 |
| [`data/words-count.csv`](data/words-count.csv) | 同じ18件。同じAIには8件、8件、2件と渡した。 |
| [`sources.md`](sources.md) | 記事に出てきた事実の出典 |

ふだん使っているCLIの一式は [one-chat-kit](https://github.com/MGC-inc/one-chat-kit) にあります。MITライセンス。使ってみて分かったことがあれば、Issues に書いてもらえるとうれしいです。
