# NapWatt のプラグイン

> **NapWatt はまだ公開していません。公開されるまで、このプラグインは入れないでください。** プラグインだけを入れると、Claude Code にエラーが出ることがあります。

Windows アプリ **NapWatt** に、Claude Code の作業の始まりと終わりを知らせるプラグインです。
NapWatt はこの知らせを使って、AI の作業中は PC が眠るのを防ぎます。作業が終わり、PC をしばらく（はじめの設定では 10 分）触っていないときは、省電力にして次の指示を待ちます（NapWatt で「省電力を使う」を選んだとき）。

## 使うのに必要なもの
- Windows 11 の PC
- その PC に入れた、Microsoft Store の NapWatt
- Claude Code

**先に NapWatt を入れてください。** このプラグインだけを入れても、省電力にはなりません。NapWatt がないと、作業のたびに Claude Code にエラーが出ることがあります。

## 入れ方
**ターミナルで開いた Claude Code** で、次の 1 行を打ちます（2.1.275 以降）。この配布元（napwatt）と、プラグイン（napwatt）が追加されます。

```
/plugin install napwatt --marketplace napwatt/plugin
```

うまくいかないときは、Claude Code を新しくしてください。それでもだめなら、次の 2 行を順に打ちます。

```
/plugin marketplace add napwatt/plugin
/plugin install napwatt@napwatt
```

### VS Code の Claude Code で入れるとき
1. 入力欄に `/plugins` と打つ
2. 「Marketplaces」に `napwatt/plugin` を加える
3. 「Plugins」で napwatt の「Install」を押し、「Install for you」を選ぶ

### デスクトップアプリの Claude Code で使うとき
ターミナルか VS Code のどちらかで、上の手順で入れてください。自分用（user）に入れたプラグインは、同じ PC のデスクトップアプリでも使えます。クラウドで動かす Claude Code では使えません。

### 確かめ方
入れたあとは、次の順に確かめてください。

1. NapWatt を開き、右上のスイッチがオンになっているのを見る
2. Claude Code を開き直して、何か頼む
3. NapWatt のいちばん上の大きな文字が「AI が作業中です」に変われば成功

## 更新のしかた
はじめの設定では、自動では更新されません。更新するときは、ターミナルで開いた Claude Code で `/plugin` を開き、「Installed」の napwatt を選んで「Update now」を押します。

自動で更新したいときは、`/plugin` の「Marketplaces」で napwatt を選び、自動更新（auto-update）をオンにします。

更新したあとは、Claude Code を開き直してください。

## 外し方
**NapWatt をアンインストールする前に、外してください。** ターミナルで開いた Claude Code で次の 1 行を打つと、プラグインと配布元の両方が消えます。

```
/plugin marketplace remove napwatt
```

VS Code では、入力欄に `/plugins` と打ち、「Marketplaces」で napwatt のごみ箱の印を押します。確認の画面に napwatt のプラグインが出ることを見てから、消してください。

## このプラグインがすること
次のときに、NapWatt に入っている小さなプログラム（`napwatt-hook.exe`）を呼びます。

| とき | Claude Code での名前 |
|---|---|
| 指示を送ったとき | UserPromptSubmit |
| 道具（ファイルの読み書きやコマンドなど）を使う前とあと | PreToolUse・PostToolUse |
| 返事が終わったとき | Stop |
| エラーで止まったとき | StopFailure |
| Claude Code を閉じたとき | SessionEnd |

呼ばれたプログラムは、同じ PC で動いている NapWatt にだけ知らせます。**インターネットには送りません。**

- 知らせるもの：上の名前、作業ごとの番号、裏で動く作業の数と種類と状態、エラーの種類、Claude Code のプロセスの番号
- 知らせないもの：指示の文、Claude の返事、ファイルの中身、コマンド

Claude Code は、指示の文やコマンドなども `napwatt-hook.exe` に渡します。このプログラムが取り出すのは「知らせるもの」だけで、残りは保存も送信もしません。

Claude Code の動きを止めたり、変えたりはしません。

## ライセンス
このプラグインは [MIT ライセンス](LICENSE) です。NapWatt のアプリ本体は含みません。

## ことわり
NapWatt は個人が作ったもので、Anthropic が作成・提携・推奨するものではありません。
