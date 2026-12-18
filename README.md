# AAC Slicer for macOS

[日本語](#日本語) | [English](#english)

<img src="images/icon.png" width="30%" align="left">

AAC Slicer は、AAC（.m4a / .mp4 / .aac）の音声ファイルを、**音質を落とさずに**いくつかの区間に分けて書き出す macOS アプリです。
 
ライブ録音を曲ごとに分けたり、長い会議の録音を話題ごとに分けたりするのに向いています。

<div style="text-align: center;">

![AAC Slicer](images/appscreenshot.png)

</div>

## 特徴
- **再エンコードしません**：元の AAC のデータをそのまま書き出すので、音質は変わりません。書き出しも速く終わります。
- **好きな位置で分けられます**：分割点はサンプル単位で置けます。ギャップレス再生の情報（iTunSMPB）も書き込むので、対応したプレーヤーならギャップレス再生されます。
- **波形を見ながら作業できます**：拡大・縮小、振幅の拡大、dB とリニアの切り替えができます。再生しながら分割点を置けます。
- **区間に名前を付けられます**：名前はファイル名とタグに入ります。書き出す区間だけを選ぶこともできます。
- **CUE シートの読み込み・書き出し**：同じ名前の .cue があれば、開いたときに自動で分割点を読み込みます。
- **作業データを自動で保存**：途中でアプリを閉じても、次に開いたときに続きから作業できます。
- **おまけ**：FLAC / WAV / AIFF / ALAC も、元と同じ形式のまま劣化なしで分けられます。

## 動作環境

- macOS 14 (Sonoma) 以降
- Apple Silicon / Intel 対応（ユニバーサル）

## 使い方

### インストール
 
1. [Releases](../../releases/latest) から `AACSlicer-v….dmg` をダウンロードします。
2. dmg を開き、**AAC Slicer** を「アプリケーション」フォルダにドラッグします。
3. 「アプリケーション」フォルダから起動します。

### 起動と終了
- 起動：アプリケーションを開きます。
- 終了：メニューから終了を選択します。

### 基本操作
1. 音声ファイルをウインドウにドロップするか、⌘O で開きます。
2. 波形を見ながら、区間の切れ目に分割点を置きます。
3. 右の一覧で区間に名前を付け、書き出す区間にチェックを入れます。
4. 「ファイル」メニューの「書き出し…」（⇧⌘E）で、保存先のフォルダを選びます。

### 注意事項
 
- **AAC の区間の始まり**：AAC の仕組み上、区間の先頭に約 23 ミリ秒ぶんのデータが余分に入ります。iTunSMPB に対応したプレーヤー（ミュージック.app など）では、この部分は再生されません。対応していないプレーヤーでは、先頭に少しだけ前の音が聞こえることがあります。
- **ネットワーク上のファイル**：NAS や共有フォルダのファイルは、いったん ローカルにコピーしてから開きます。コピーしたファイルは、ファイルを閉じたときやアプリを終了したときに消去します。
- **作業データ**：作業データのファイルは、「作業データのファイルを Finder で表示」で確かめられます。いらなくなったら「このファイルの作業データを消去…」で消せます。

## 利用条件

- 無料でお使いいただけます。再配布はご遠慮ください。
- 使用によって生じたいかなる損害についても、責任を負いかねます。

## Third-Party Licenses

AAC Slicer は [Sparkle](https://sparkle-project.org)（MIT License）を使用しています。<br />
ライセンス全文は [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md) を参照してください。

---
 
## English
 
<img src="images/icon.png" width="30%" align="left">

AAC Slicer is a macOS app that splits AAC audio files (.m4a / .mp4 / .aac) into sections **without any loss in quality**.
 
It works well for splitting a live recording into tracks, or a long meeting recording into topics.

![AAC Slicer](images/appscreenshot_en.png)

### Features
 
- **No re-encoding**: The original AAC data is written out as is, so the sound stays the same and exporting is fast.
- **Cut anywhere**: Split points are sample-accurate. Gapless information (iTunSMPB) is written too, so sections play back without gaps in supporting players.
- **Work with the waveform**: Zoom in and out, boost the amplitude, and switch between dB and linear scale. Place split points while listening.
- **Name your sections**: Names go into the file names and tags. You can choose which sections to export.
- **CUE sheet import and export**: If a .cue file with the same name exists, its split points are loaded automatically.
- **Session data is saved automatically**: Close the app and pick up where you left off next time.
- **Bonus**: FLAC / WAV / AIFF / ALAC files can be split losslessly as well, keeping their original format.
 
### Requirements
 
- macOS 14 Sonoma or later
- Apple silicon / Intel (Universal)
 
### Installation
 
1. Download `AACSlicer-v….dmg` from [Releases](../../releases/latest).
2. Open the dmg and drag **AAC Slicer** to your Applications folder.
3. Launch it from the Applications folder.
 
The app is notarized by Apple, so it opens normally.
 
### How to use
 
1. Drop an audio file onto the window, or open one with ⌘O.
2. Place split points where you want the sections to begin, using the waveform as a guide.
3. Name the sections in the list on the right, and check the ones you want to export.
4. Choose File > Export… (⇧⌘E) and pick a destination folder.
 
Keyboard shortcuts are shown in the menus, so you can place and adjust split points from the keyboard while listening.
 
### Good to know
 
- **The start of AAC sections**: Because of how AAC works, each section includes about 23 ms of extra data at the start. Players that support iTunSMPB (such as Music.app) skip it. Other players may play a tiny bit of the preceding audio.
- **Files on a network**: Files on a NAS or shared folder are copied to your Mac before opening. The copy is deleted when you close the file or quit the app.
- **Session data**: Use "Show Session Data in Finder" to find the session file, and "Delete Session Data for This File…" to remove it.
 
### Updates
 
The app tells you when a new version is available. You can also check from the app menu with "Check for Updates…".
 
### Feedback
 
Please use [Issues](../../issues). Including your macOS version, the app version, and the file format helps a lot.
 
### Uninstalling
 
Move AAC Slicer from the Applications folder to the Trash.

