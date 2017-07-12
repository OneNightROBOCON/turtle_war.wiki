## virtualbox関連
### virtualboxの3Dアクセラレーションを有効にするとGazeboが動かない。
現状3Dアクセラレーションをoffにして対応しています。なにか情報お持ちの方いましたら教えてください。

### gazeboが重すぎてまともに動かない
表示をwireframeに変更すると結構軽くなります。
view -> wireframe

しかし、waireframeにするとカメラ画像までフレームになってしまうので、カメラ画像をセンサに使う場合は使えない。

### そもそもubuntuがまともに動かない
設定でメモリ、ビデオメモリ、cpuスレッドを増やしてください。以下の設定ぐらいでぼちぼち動いてました。
- メモリ 4GB
- ビデオメモリ 128MB
- cpuスレッド 2

デスクトップ環境をMATE等の軽いのものに変更するのもありです。
<http://web.loft-net.co.jp/lofttecs/ubuntu_unity_to_mate/>
