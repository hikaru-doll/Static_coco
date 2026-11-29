■■■ HTML ■■■
コメント内にハイフンはダメ
<title>を正しく書き直したか
meta description を書いたか
アニメーション有効の目印が要るか否か
ogpは要るか否か
Webフォント使うか否か
ファビコンの設定
構造化データが要るか否か（リッチリザルトテストで確認）
GA4は要るか否か
no-indexが残ってないか
canonical URLが正しいか
メインビジュアルにfetchpriority="high"を付けるか検討
後半の画像にはloading="lazy" decoding="async"をつける
画像は多い過ぎないか（WebP変換）
画像にwidth,height属性を書いたか
alt属性を書け
404ページを作れ
地図やSNS埋め込みが表示されるか

■■■ CSS ■■■
font-sizeはpxをremに変換
文字と背景のコントラストは十分か
画像のheightプロパティはautoになってるか
ブレークポイントとmain.jsのmediaQueryに設定するpxが同じか
アニメーションに prefers-reduced-motion 
reset.cssの scroll-behavior: smooth; にも prefers-reduced-motion:no-preference
variable.cssに使っていない変数はないか

■■■ JavaScript ■■■
🍔アリなら、タブ操作が適切にきまるか
mediaQueryに設定するpxとブレークポイントは同じか
コピーライトの西暦が正しく出力されているか
コンソールにエラーが出てないか
デバッグ用のコードが残っていないか（console.logなど）

■■■ その他 ■■■
リンクは全て適切に遷移するか
sitemap.xmlとrobots.txtを用意したか
不要なファイルは削除したか(.gitとか)
Lighthouse、W3Cで確認したか
Cookie利用がある場合、同意バナーやプライバシーポリシーがあるか
必要であればプライバシーポリシーのページも作る