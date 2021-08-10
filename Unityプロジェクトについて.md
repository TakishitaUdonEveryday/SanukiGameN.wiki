# 構成

* 公開済みアプリの最終プロジェクトのバックアップ  
https://drive.google.com/drive/folders/1AalEIUlXqXUNX-vtXOYqY58FQxr9T9Pq?usp=sharing

* Unityバージョン  
2020.2.2f1

* 開発プラットフォーム  
Windows上で開発するならば、**Android**を選んでください。  
![platform_android](https://user-images.githubusercontent.com/83891506/128677725-b090979a-737b-4e51-b1e0-9039d44ea40d.png)

　

----
# フォルダ構成

* Assets/ARHyakkiYako/D2Model  
  * 妖怪の2D画像

* Assets/ARHyakkiYako/D3Model
  * 妖怪の3Dモデル

* Assets/ARHyakkiYako/Resources/HyakiData/HyakiData
  * 全妖怪の名前、画像、作者名、フレーバーテキスト、身長などを定義したScriptableObject

* Assets/ARHyakkiYako/Script
  * 穴吹コンピュータカレッジで書かれたソースコード

* Assets/Udon
  * 穴吹コンピュータカレッジから引継ぎ後に記載したソースコードなど

　
----
# シーン構成

![scenes](https://user-images.githubusercontent.com/83891506/128677907-24a3f41a-8b00-4434-b4e3-94634b2ef8b1.png)

## Logo シーン  

![LogoScene](https://user-images.githubusercontent.com/83891506/128679441-71b0e952-ae29-4ed1-845f-a95c80ba5f55.png)

* アプリ起動直後に一回だけ表示されるシーン。
* Firebase関連のロードを待っています。


　

## Title シーン

![TitleScene](https://user-images.githubusercontent.com/83891506/128679997-6da22fbf-c8ae-425c-ab03-11ae48a5dc8d.png)

* タイトルシーン。
* スタッフボタンをタップするとスタッフロールが表示されます。
スタッフロールはFirebase RemoteConfig にて設定していますので、アプリリリース後でも編集が可能です。
  * RemoteConfig の **staffroll** という項目でjsonにて記述されています。
![remoteconfig_staffroll](https://user-images.githubusercontent.com/83891506/128680521-cd72bf39-0fe0-4544-90c5-aa386d31e921.png)

　

## ARPhantomMarch100 シーン

![PhantomMarch100Scene](https://user-images.githubusercontent.com/83891506/128680893-a72b3340-bf51-4224-bcc7-98070e2f8d88.png)

* ARのメインシーン
* RemoteConfigで設定したルートが近くに存在する場合は、妖怪が生成されます。  
  * RemoteConfigの **RouteBook** という項目にjsonで記述されています。
![remoteconfig_routebook](https://user-images.githubusercontent.com/83891506/128681468-590a24ae-a86d-414a-bb2d-4a895f627f2c.png)

* 妖怪図鑑は **ZukanUI** プレハブにて作成されています。  
![zukan_prefab](https://user-images.githubusercontent.com/83891506/128682247-404ed8bf-4613-498b-9ac5-7f85425aaf36.png)

----
