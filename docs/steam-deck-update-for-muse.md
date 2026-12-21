# Zomboid Access：Steam Deckを最新版に入れ替える手順

エージェント（Muse）がSteam Deckのデスクトップモードで、そのまま実行するための手順書です。
対象は、Shinjiのフォーク `kapamilya-shinji/zomboid-access` のブランチ `linux-steamos-bridge` です。プルリク6番の中身と同じで、最新のコミットは `c289def` です。

## この版で変わったこと

- ゲームを起動したとき、また「Starting Project Zomboid. This takes about a minute.」と読み上げる。
- 見張り役は1秒ごとにゲームを探さなくなった。`~/Zomboid` に書き込みがあったときだけ起きて、1回だけ確かめる（inotify）。何もない間はCPUを使わない。
- SteamでProject Zomboidをアンインストールすると（「管理」→「アンインストール」、ゲームモードでも可）、Zomboid Accessも自分で消える。セーブは残る。

## 守ること

- 作業はすべてホームフォルダーの中で行う。`sudo`、`steamos-readonly disable`、`pacman` は使わない。Speech Dispatcherが入っていない場合も、自分では入れずにShinjiに報告する（最後の「確かめる」を参照）。
- Steamの起動オプションは変更しない。インストーラーは、標準では起動オプションに触らない。`--launch-option` は付けない。
- Gitの履歴（コミットの書き換えや、メールアドレスの件）には触らない。この手順の対象外。
- このブランチには push しない。ここで行うのは、取ってきてDeckに入れることだけ。
- ゲームモードではなく、デスクトップモードのKonsoleで実行する。

## 0. 前もって確かめる

```bash
python3 --version          # 3.10 以上が必要（読み上げ係のビルドに使う）
python3 -c 'import venv, ensurepip' && echo venv-ok
command -v git && echo git-ok
spd-say -L | head -5 || echo "Speech Dispatcherがない"
```

- `venv-ok` が出なければ、この先の手順4（ビルド）がDeckではできない。その場合は、手順4をShinjiのFedoraのPCで行い、できたtar.gzをDeckにコピーしてから手順5に進む。
- `spd-say -L` が動かなくても、インストールまでは進めてよい。ただし、最後にShinjiへ報告する。

## 1. ゲームを閉じる

Project Zomboidが動いていないことを確かめる。動いていれば、先に終了する。

```bash
pgrep -fa 'ProjectZomboid64|zombie.gameStates.MainScreenState' || echo "ゲームは動いていない"
```

## 2. ソースを取ってくる

```bash
mkdir -p ~/src && cd ~/src
if [ -d zomboid-access/.git ]; then
  cd zomboid-access
  git fetch origin linux-steamos-bridge
  git checkout linux-steamos-bridge
  git reset --hard origin/linux-steamos-bridge
else
  git clone --branch linux-steamos-bridge https://github.com/kapamilya-shinji/zomboid-access.git
  cd zomboid-access
fi
git log --oneline -1          # c289def か、それより新しいコミットになっているはず
```

`git reset --hard` は `~/src/zomboid-access` の中にある作業用のコピーだけを上書きする。ゲームのセーブや設定には影響しない。

## 3. 前の版を控えておく（戻すとき用）

```bash
cp -a ~/.local/share/ZomboidAccess ~/.local/share/ZomboidAccess.backup-$(date +%Y%m%d-%H%M) 2>/dev/null || echo "前の版はなかった"
```

## 4. 読み上げ係とリリースをビルドする

```bash
cd ~/src/zomboid-access
bash installer/build_release_linux.sh
ls -la dist/Zomboid-Access-*-linux.tar.gz
```

ネットワークからPyInstallerとprismatoidを取ってくるので、数分かかる。最後に `Built .../dist/Zomboid-Access-0.9.4-linux.tar.gz` と出れば成功。

## 5. 入れ替える（更新）

```bash
cd ~/src/zomboid-access/dist
rm -rf Zomboid-Access
tar -xzf Zomboid-Access-*-linux.tar.gz
bash Zomboid-Access/install_linux.sh
```

インストーラーがすること:
- 見張り役のサービスを一度止めて、読み上げ係を新しいものに入れ替える。声の設定（`voices.json`）はそのまま残す。
- 新しい見張り役（inotifyで待つ版）を書き出して、サービスを再起動する。
- 最後に、試しの読み上げを1回鳴らす（「Zomboid Access is speaking through ...」）。

## 6. 確かめる

```bash
# 見張り役が新しい版になっているか（inotify の文字が出ればOK、"time.sleep(1)" が出なければOK）
grep -c inotify ~/.local/share/ZomboidAccess/zomboid_access_watcher.py
grep -n 'time.sleep(1)' ~/.local/share/ZomboidAccess/zomboid_access_watcher.py || echo "1秒ごとの見張りはなし"

# サービスが動いているか
systemctl --user status zomboid-access.service --no-pager | head -5
systemctl --user is-enabled zomboid-access.service

# 読み上げ係だけで話せるか
~/.local/share/ZomboidAccess/ZomboidAccessBridge/ZomboidAccessBridge --test
```

次に、ゲームを起動して確かめる（ゲームモードに戻ってからでもよい）:

1. Steamから、いつも通りProject Zomboidを起動する。
2. 起動して数秒で「Starting Project Zomboid. This takes about a minute.」が聞こえればOK。
3. ゲームを終わらせたあとで、読み上げ係の記録を見る:

```bash
head -3 ~/.local/share/ZomboidAccess/ZomboidAccessBridge/bridge.log
```

一番上が `arguments ['--game-starting']` なら、見張り役が起動した読み上げ係。`arguments ['/.../ProjectZomboid64', ...]` なら、前の起動オプションの方の読み上げ係（これでも案内は読まれる）。

うまくいかないとき:

```bash
journalctl --user -u zomboid-access.service -n 30 --no-pager
```

- `inotify unavailable` と出ていたら、見張り役は30秒ごとに確かめる方式で動いている。動きはするので、Shinjiにそう報告する。
- 何も読まれず、`spd-say -L` も動かなければ、Speech Dispatcherが入っていない。自分では入れずに、Shinjiに「Speech Dispatcherがない」と報告する（入れ方はREADMEの「Linux and Steam Deck」にあるが、OSの読み取り専用を外すので、Shinjiが決める）。

## 7. 前の版に戻す

前の版に戻す（手順3の控えを使う）:

```bash
systemctl --user stop zomboid-access.service
rm -rf ~/.local/share/ZomboidAccess
cp -a ~/.local/share/ZomboidAccess.backup-YYYYMMDD-HHMM ~/.local/share/ZomboidAccess   # 控えのフォルダー名に置き換える
systemctl --user start zomboid-access.service
```

## 8. アンインストール（全部外す）

### ゲームごと消すとき

SteamでProject Zomboidをアンインストールするだけでよい（ゲームモードの「管理」→「アンインストール」でも可）。見張り役が気づいて、ゲームのフォルダーとSteamの記録（appmanifest）がどのライブラリからも消えたことを1分あけて2回確かめてから、モッド・読み上げ係・見張り役・サービスを消し、「Project Zomboid was uninstalled, so Zomboid Access removed itself too.」と読み上げる。セーブは残る。更新や整合性チェック、ライブラリ間の移動、SDカードを抜いたときには消えない。

### ゲームは残して、Zomboid Accessだけ消すとき

デスクトップモードのKonsoleで実行する:

```bash
bash ~/src/zomboid-access/dist/Zomboid-Access/install_linux.sh --uninstall
```

`--uninstall` が消すもの:
- 見張り役のサービス（`systemctl --user disable --now` で止めて無効にし、`~/.config/systemd/user/zomboid-access.service` とログイン時の起動の登録も消す）
- 見張り役のファイル `~/.local/share/ZomboidAccess/zomboid_access_watcher.py`
- 読み上げ係 `~/.local/share/ZomboidAccess/ZomboidAccessBridge`（声の設定も一緒に消える）
- Steamの起動オプションに読み上げ係が入っていれば、その部分だけ（`-debug` などの自分のオプションは残る）。起動オプションを変えるためにSteamを一度閉じて開き直す。ゲームモードではSteamを閉じないので、そのときは起動オプションを手で消すよう案内が出る。

残すもの:
- モッド本体 `~/Zomboid/mods/ZomboidAccess` と、セーブデータ。モッドはゲームの「Mods」画面で切れる。モッドのフォルダーごと消したいときは、Shinjiに確認してから `rm -rf ~/Zomboid/mods/ZomboidAccess` を実行する。
- 手順3で作った控え `~/.local/share/ZomboidAccess.backup-*`。いらなければ消してよい。

外せたか確かめる:

```bash
systemctl --user is-enabled zomboid-access.service 2>&1   # "not-found" か "disabled" ならOK
pgrep -fa zomboid_access_watcher.py || echo "見張り役は止まっている"
ls ~/.config/systemd/user/zomboid-access.service 2>&1      # "No such file" ならOK
ls ~/.local/share/ZomboidAccess 2>&1                       # 空か、無ければOK
```

## 終わったらShinjiに伝えること

- 入れたコミット（`git log --oneline -1` の結果）
- 試しの読み上げと、ゲーム起動時の「Starting Project Zomboid」が聞こえたかどうか
- `spd-say -L` が動いたかどうか（SteamOSに最初からSpeech Dispatcherが入っているかが、まだ分かっていないため）
