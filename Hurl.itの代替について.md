7章の7.3「Google Places APIの紹介」にて使用しているHurl.itが現在は使用できなくなっていますので、その代替方法について解説します。

Hurl.itはブラウザでREST APIをテストできるサービスでしたが、ここでは同等の機能を持つPostmanというアプリケーションを使用することにします。
* [Postmanのダウンロードサイト](https://www.getpostman.com/downloads/)からダウンロードしてインストールします。macOS用、Windows用ともにあります。
* Postmanを起動して［Enter request URL］の枠にGoogle Places APIのベースURLを入力します。APIのベースURLはhttps://maps.googleapis.com/maps/api/place/nearbysearch/jsonです。
* Query ParamsのKEYにtype、VALUEにfoodと入力します。同様にして本書の表7-1にある項目の名前をKEYに、値をVALUEに入力します。
* SENDボタンをクリックすると下の枠にAPIのレスポンスが表示されます。
* 「7.4 JSONの利用」にある「Hurl.itページに戻り、JSONレスポンスをコピーします。」という手順の部分で、Postmanに表示されたレスポンスをコピーします。
