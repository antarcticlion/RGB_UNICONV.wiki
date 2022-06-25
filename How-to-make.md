# 組み立て説明  
  
**注：現在書きかけです。書き終わりましたらreadme.mdに反映し正式にアナウンスします。  **
  
---  

## 製作時に用意することを推奨する道具  
* 調温機能付き半田ごて  
* 先の細い半田ごて用チップ  
* 0.6mm程度のはんだ  
* フラックス  
* はんだ吸い取り線  
* 幅8mmのマスキングテープ  
* 通電確認用のマルチメーター（テスター）

---  
ここでは組み立ての手順や、作業時に気に留めておくべき点を説明します。
PC8001タイプの8色デジタルRGB DIN8コネクタをDSUB 15p 3列(DE15) VGA配列コネクタに変換するコンフィギュレーションを例に、ショートプロファイル、90度アングルプロファイル、ロングプロファイルの3種、DIN8側コネクタをシェル付きシェル無しの2種、DE15側をピンタイプ、ソルダーカップタイプの2種、いずれにも先頭から順に読むことでたどれるようになっています。なお説明途中にある写真に赤い線で修正されている箇所は基板製造時にマニュファクチャーが入れたロットナンバーを隠しています。
  
**注：現在書きかけです。書き終わりましたらreadme.mdに反映し正式にアナウンスします。  **
  
---  
### DIN 8pコネクタをはんだ付けする。  
  
0603チップ抵抗を使用する場合は、コネクタをはんだ付けする前にそれらを付けてください。後でつけようとすると大変です。  
  
<img src="https://github.com/antarcticlion/RGB_UNICONV/raw/main/images/making001.JPG" alt="making001" width="320" height="224"/><img src="https://github.com/antarcticlion/RGB_UNICONV/raw/main/images/making004.JPG" alt="making004" width="320" height="224"/>  
コネクタは円形のシルク印刷のある方に差し込みます。  
使用できるDIN8コネクタはケーブル用のコネクタをばらして取り出したシェル無しのもの(ピンは板金をパイプ状に成型したもの)と、シェル付きのPCB用の２タイプで、後者はピンのタイプがソリッドのものと板金を丸めてパイプ状に成型したものの２種類、計３種類存在が確認されています。（まだほかにこの基板に使えるものがあるかもしれません）  

<img src="https://github.com/antarcticlion/RGB_UNICONV/raw/main/images/making003.JPG" alt="making003" width="320" height="224"/>  
  
コネクタを基板に差し込んだら各ピンをはんだ付けしていきます。1つ目は軽くはんだを乗せて少し固定された状態にして、基板の水平を大まかに取り直しながら1つ目のピンのはんだを仕上げます。この段階で水平をある程度とらないと歪みがとり切れなくなるので、大まかでかまいませんので調整してください。少しだけの歪みなら問題ありません。  
  
<img src="https://github.com/antarcticlion/RGB_UNICONV/raw/main/images/making005.JPG" alt="making005" width="320" height="224"/><img src="https://github.com/antarcticlion/RGB_UNICONV/raw/main/images/making006.JPG" alt="making006" width="320" height="224"/>  

はんだがブリッジしたらはんだ吸い取り線で吸い取ってください。あまり長時間はんだごてを当てるとピンがゆがむので、そうなったらあとの工程で補正します。  

<img src="https://github.com/antarcticlion/RGB_UNICONV/raw/main/images/making007.JPG" alt="making007" width="320" height="224"/>  

コネクタがきれいにはんだ付けされた状態になり、ブリッジがすべて修正された状態を確認したらレベル調整用の150Ω抵抗を3本はんだ付けします。  
向きはどちらでも構いません。リード型以外に0603チップ抵抗も使用できます。  
  
<img src="https://github.com/antarcticlion/RGB_UNICONV/raw/main/images/making012.JPG" alt="making012" width="320" height="224"/>  
<img src="https://github.com/antarcticlion/RGB_UNICONV/raw/main/images/making014.JPG" alt="making014" width="320" height="224"/>  
  
作例では本体長4mmくらいのスルーホール用の金属皮膜抵抗を内側に向けて使用しています。カーボン抵抗など誤差が大きいものを使う場合は、抵抗値にばらつきがありすぎると色のバランスが崩れますので、ある程度抵抗値の近いものを選別して使ってください。またリード型抵抗を内側に向けて付ける場合は全長7mmくらいのサイズのものを使用することも可能です。その場合は基板どうしの結合に十分なクリアランスを確保できるだけの間隔がある連結ピンヘッダを使用してください。

<img src="https://github.com/antarcticlion/RGB_UNICONV/raw/main/images/making015.JPG" alt="making015" width="320" height="224"/>  
  
ピンに歪みのある場合はこの段階で修正します。力を入れてピンをまっすぐにしてください。できればフィメールコネクタにさせるかどうか実際に試してください。  

### DE15コネクタをはんだ付けする。  
  
次にDE15コネクタをはんだ付けします。  
基板に2本の線が入っている方にコネクタを差し込みます。穴が大きいソルダーカップタイプと穴が小さいソリッドピンタイプがあり、どちらの場合もの場合ピンがゆがんでいる可能性がありますのでコネクタの方を補正しつつ破損しないように差し込んでください。ソルダーカップタイプは中列がきつい場合があります。  
  
<img src="https://github.com/antarcticlion/RGB_UNICONV/raw/main/images/making008.JPG" alt="making008" width="320" height="224"/>  
  
差し込んだら中列の外側に出てるピンを軽くはんだ付けします。  
DIN8p同様に、このピンでまず水平をとってください2つ目以降を付けてしまってからでは修正が困難になります。  
  
<img src="https://github.com/antarcticlion/RGB_UNICONV/raw/main/images/making009.JPG" alt="making009" width="320" height="224"/>  
<img src="https://github.com/antarcticlion/RGB_UNICONV/raw/main/images/making010.JPG" alt="making010" width="320" height="224"/>  
  
水平が取れたら残りのピンをはんだ付けしていきます。ソルダーカップタイプの中列は特にはんだ付けしづらいのでがんばってください。
全ピンはんだづけがおわり、ブリッジが修正しきれていることを確認したら、次の工程に移ります。  

### DIN8側基板に連結ピンヘッダをはんだ付けする。

次は連結ピンヘッダをDIN8側基板にはんだ付けします。連結ピンヘッダははんだ付け側が3㎜長になるように選択してください。両側3mmが理想ですが、3mm/6mmでもなんとかなります。  
まずアングル基板や予備の基板を使ってピンヘッダを保持してください。ない場合は小さく切った発泡スチロール片が便利です。  
マスキングテープで固定し、それぞれのサイドを1ピンだけ対角にはんだ付けします。その状態で連結ピンヘッダの水平をとってください。理由は前工程と同じで、この状態が修正しやすいからです。修正が終わったら全ピンはんだ付けし、最後にマスキングテープと固定具を外します。  

<img src="https://github.com/antarcticlion/RGB_UNICONV/raw/main/images/making018.JPG" alt="making018" width="320" height="224"/>  
<img src="https://github.com/antarcticlion/RGB_UNICONV/raw/main/images/making019.JPG" alt="making019" width="320" height="224"/>  
<img src="https://github.com/antarcticlion/RGB_UNICONV/raw/main/images/making020.JPG" alt="making020" width="320" height="224"/>  
<img src="https://github.com/antarcticlion/RGB_UNICONV/raw/main/images/making026.JPG" alt="making026" width="320" height="224"/>  
<img src="https://github.com/antarcticlion/RGB_UNICONV/raw/main/images/making027.JPG" alt="making027" width="320" height="224"/>  
<img src="https://github.com/antarcticlion/RGB_UNICONV/raw/main/images/making029.JPG" alt="making029" width="320" height="224"/>  

### プロファイルを選択する。
  
<img src="https://github.com/antarcticlion/RGB_UNICONV/raw/main/images/making016.JPG" alt="making016" width="320" height="224"/>  
<img src="https://github.com/antarcticlion/RGB_UNICONV/raw/main/images/making017.JPG" alt="making017" width="320" height="224"/>  

写真は連結ピンヘッダのはんだ付け前の状態ですが気にしないでください。  
工程が3種類のプロファイルに分かれるのはこれからです。  
これらの種類があるのは、全長があまり短いと隣のコネクタと干渉を起こし問題になりますので、使用する実際のコネクタにあわせて選択するのが理想ですが、よくわからない場合はロングプロファイルで全長50mmくらいのコネクタ基板間を確保できれば干渉問題はほぼ避けられるはずです。  
プロファイルはアングル基板を使う枚数によって分かれます。０枚がショートプロファイル、１枚が90°アングルプロファイル、2枚がロングプロファイルです。理論上はいくらでもアングル基板を挟み込むことができますが、ここでは無難な構成だけ紹介します。  
  
### ショートプロファイルの場合：　DIN8 DE15 両基板を結合する。
<img src="https://github.com/antarcticlion/RGB_UNICONV/raw/main/images/making021.JPG" alt="making021" width="320" height="224"/>  
<img src="https://github.com/antarcticlion/RGB_UNICONV/raw/main/images/making023.JPG" alt="making023" width="320" height="224"/>  
<img src="https://github.com/antarcticlion/RGB_UNICONV/raw/main/images/making022.JPG" alt="making022" width="320" height="224"/>  
<img src="https://github.com/antarcticlion/RGB_UNICONV/raw/main/images/making024.JPG" alt="making024" width="320" height="224"/>  
<img src="https://github.com/antarcticlion/RGB_UNICONV/raw/main/images/making025.JPG" alt="making025" width="320" height="224"/>  

最もシンプルで全長の短い構成がショートプロファイルです。  
干渉問題も発生しやすいので事前に十分検討してから作成してください。  
コネクタはDIN8側は切り欠きのある方を上に、DE15側は台形の長編を上にしてピンを合わせます。  
連結ピンヘッダのはんだ側の長さが6mmある場合、うまく浮かせた状態で両サイド1つづつのピンをはんだ付けして、水平をとります。  
水平が取れたら残りのピンをはんだ付けします。  
マルチメーターで通電確認を済ませ、可能であれば実機でテストしてください。
問題がなければ完成です。

### 90°アングルプロファイル、ロングプロファイルの場合：　DE15 基板に連結ピンヘッダをはんだ付けする。

<img src="https://github.com/antarcticlion/RGB_UNICONV/raw/main/images/making030.JPG" alt="making030" width="320" height="224"/>  
<img src="https://github.com/antarcticlion/RGB_UNICONV/raw/main/images/making031.JPG" alt="making031" width="320" height="224"/>  
<img src="https://github.com/antarcticlion/RGB_UNICONV/raw/main/images/making032.JPG" alt="making032" width="320" height="224"/>  
  
ショートプロファイルを選択しなかった場合、次はDE15基板にピンヘッダをはんだ付けします。  
連結ピンヘッダのはんだ付け側は3mmのものがくるように、DIN側基板同様にマスキングテープでアングル基板にピンを立てて固定してください。  
片側1ピンづつはんだ付けをして、水平をとります。  
水平の修正が終わったら全ピンはんだづけして次の工程に移ります。  
  
### 90°アングルプロファイルの場合：　DIN8基板、アングル基板、DE15基板の順に挟み、結合する。

<img src="https://github.com/antarcticlion/RGB_UNICONV/raw/main/images/making033.JPG" alt="making033" width="320" height="224"/>  
<img src="https://github.com/antarcticlion/RGB_UNICONV/raw/main/images/making034.JPG" alt="making034" width="320" height="224"/>  
<img src="https://github.com/antarcticlion/RGB_UNICONV/raw/main/images/making036.JPG" alt="making036" width="320" height="224"/>  
<img src="https://github.com/antarcticlion/RGB_UNICONV/raw/main/images/making035.JPG" alt="making035" width="320" height="224"/>  
  
90°アングルプロファイルは、コネクタの角度が90°ひねった状態になります。  
アングル基板の台形型シルク印刷で示されたコネクタ同士が配線で結合されたペアになるので、DIN8側の切り欠きとDE15側の台形の長辺にあるピンが結合されるようにアングル基板を挟んでピンを指します。基板を裏表入れ換えれば左右どちらにひねるかを選択できます。好みで選んでください。  
向きが決まったらDE15コネクタに向かって横にマスキングテープで全体を囲うように押さえます。  
これも対角1ピンづつはんだ付けして、水平をとってから全ピンをはんだ付けします。  
次にマスキングテープをいったん外して、DE15コネクタに向かって縦にマスキングテープで囲うように押さえて残りのピンをはんだ付けしていきます。やはり1ピンづつ対角に付けて水平をとってから全ピンはんだ付けします。  
マルチメーターで通電確認を済ませ、可能であれば実機でテストしてください。  
問題がなければ完成です。  
  
### ロングプロファイルの場合：　アングル基板２枚を結合する。
裏表を同じ向きかつ同じ方向でアングル基板を2枚組み合わせると、信号が入口と出口で同じ場所に出るため、全長を伸ばすために使用することができます。  
2枚を裏表と方向をあわせて連結ピンヘッダで挟み、マスキングテープで止めます。  
これも対角に１つづつはんだ付けして水平をとってから全ピンをはんだ付けします。  
  
<img src="https://github.com/antarcticlion/RGB_UNICONV/raw/main/images/making037.JPG" alt="making037" width="320" height="224"/>  
<img src="https://github.com/antarcticlion/RGB_UNICONV/raw/main/images/making038.JPG" alt="making038" width="320" height="224"/>  
<img src="https://github.com/antarcticlion/RGB_UNICONV/raw/main/images/making039.JPG" alt="making039" width="320" height="224"/>  

### ロングプロファイルの場合：　DIN8基板、アングル基板、DE15基板の順に挟み、結合する。

最後に全体を組み合わせます。DIN側の切り欠きとDE15側の台形の長辺を合わせてマスキングテープで止めます。内側のピンが干渉する場合でも、それらは同じ信号が来ているので問題ありません。気になるようでしたらはんだ付け後どちらか片側を内側にまげてください。
これも対角に1ピンづつはんだ付けして、水平をとってから全ピンはんだづけします。
マルチメーターで通電確認を済ませ、可能であれば実機でテストしてください。  
問題がなければ完成です。  

<img src="https://github.com/antarcticlion/RGB_UNICONV/raw/main/images/making040.JPG" alt="making040" width="320" height="224"/>  
<img src="https://github.com/antarcticlion/RGB_UNICONV/raw/main/images/making041.JPG" alt="making041" width="320" height="224"/>  
<img src="https://github.com/antarcticlion/RGB_UNICONV/raw/main/images/making042.JPG" alt="making042" width="320" height="224"/>  
<img src="https://github.com/antarcticlion/RGB_UNICONV/raw/main/images/making043.JPG" alt="making043" width="320" height="224"/>  

### 完成

<img src="https://github.com/antarcticlion/RGB_UNICONV/raw/main/images/making044.JPG" alt="making044" width="320" height="224"/>  
  
**注：現在書きかけです。書き終わりましたらreadme.mdに反映し正式にアナウンスします。  **  
