# FaceLink Avatar Exporter

[한국어](#한국어) · [日本語](#日本語) · [English](#english)

---

## 한국어

VRChat용으로 만든 아바타를 iPhone·iPad 앱 **FaceLink**에서 쓸 수 있는 `.flavatar` 파일로 내보내는 Unity 도구예요. VRChat에 업로드할 때와 같은 방식으로 아바타를 처리해서, 게임 안에서 보이는 모습에 가깝게 가져가요.

### 준비물
- **Unity 2022.3.22f1** (VRChat이 지정한 버전)과 같은 버전의 **iOS Build Support** 모듈. 다른 버전에서는 내보내기가 막혀요.
  - iOS Build Support는 Unity Hub → 설치 → 2022.3.22f1의 톱니바퀴 → **모듈 추가**에서 설치해요. Mac이나 아이폰은 필요 없어요.
- VRChat SDK(Avatars)가 설치된 아바타 프로젝트
- 아이폰·아이패드의 **FaceLink Pro** (내 아바타 가져오기는 Pro 기능이에요)
- PC에서 바로 보내려면 **FaceLink PC 도구(FaceLink Bridge)**

### 설치
**VCC로 설치(추천)** — 업데이트가 VCC에 바로 떠요.
1. 설치 페이지 <https://sorainu-studio.github.io/vpm/>에서 **VCC에 추가**를 누르고, VCC에서 **I Understand, Add Repository**를 눌러요.
   - 버튼이 안 되면 VCC의 **Settings → Packages → Add Repository**에 `https://sorainu-studio.github.io/vpm/index.json`을 붙여 넣어요. ALCOM도 같은 주소를 써요.
2. 아바타 프로젝트의 **Manage Project**에서 **FaceLink Avatar Exporter** 오른쪽 **+**를 눌러요.
3. 프로젝트를 열고 상단 메뉴에 **FaceLink → Avatar Exporter**가 생기면 끝이에요.

**unitypackage로 설치** — 설치 페이지에서 `.unitypackage`를 받아 Unity 창에 끌어다 놓고 **Import**를 눌러요.

두 방식을 같이 쓰지 마세요. 둘 다 있으면 창에 경고가 떠요. 이때는 `Assets/FaceLinkAvatarKit` 폴더를 지우고 VCC 설치만 남겨요.

### 내보내기
1. **FaceLink → Avatar Exporter**를 열어요. 오른쪽 위에서 언어(자동·한국어·日本語·English)를 바꿀 수 있어요.
2. **원본 › 아바타** 칸에 Hierarchy의 아바타를 끌어다 놓아요. 또는 **열린 장면의 아바타**의 "아바타 선택"에서 고르거나 **아바타 찾기**를 눌러요.
3. **FaceLink에 표시할 이름**을 확인해요. 앱 목록에 이 이름으로 보여요.
4. **출력 › 저장 폴더**를 확인해요. 기본은 `문서\FaceLink\Avatars\Outbox`예요. OneDrive를 쓰면 OneDrive 안의 문서 폴더가 기본이에요. `...` 버튼으로 바꿀 수 있어요.
5. **"내가 쓸 권리가 있는 아바타만 내보냅니다."**에 체크해요. 이 PC에서 한 번 체크하면 기억돼요.
6. **.flavatar 내보내기**를 눌러요. 끝나면 결과 요약(표정 연결 수, 흔들림 수, 텍스처 칸, 파일 크기, 경고)이 나와요.

### 앱으로 보내기
- **PC 도구로 보내기(추천)**: FaceLink Bridge 창의 아바타 보내기 칸에서 보내요.
  1. 파일 목록에서 내보낸 `.flavatar`를 골라요. Outbox에 저장한 파일은 자동으로 목록에 나와요. 다른 곳에 있는 파일은 이 칸에 끌어다 놓아요.
  2. **보낼 기기**에서 아이폰·아이패드를 골라요. 기기는 **연결된 기기**에 "연결됨"으로 보여야 해요.
  3. **기기로 보내기**를 눌러요. "전송과 파일 확인을 마쳤어요."가 나오면 끝이에요.
  - 집 밖에서 Tailscale로 보내려면 먼저 **원격 연결 허용**을 한 번 눌러 두세요.
- **파일로 보내기**: AirDrop, iCloud Drive, 메신저 "나에게 보내기" 등으로 아이폰에 옮긴 뒤 `.flavatar` 파일을 누르고 FaceLink로 열거나, 앱의 **설정 › 아바타 › 아바타 추가 › 파일에서 가져오기**를 써요.

### 내보낼 때 자동으로 하는 일
원본 프로젝트와 아바타는 **바꾸지 않아요.** 모든 처리는 내보내기용 복사본에서만 해요.
- **NDMF 빌드 처리**: Modular Avatar로 입힌 옷·소품, Light Limit Changer 등 업로드 때 실행되는 도구를 똑같이 실행해요.
- **애니메이터 기본 상태 반영**: VRChat에서 처음 착용했을 때 켜져 있는 옷·표정 상태를 그대로 담아요.
- **표정(페이스 트래킹) 연결**: ARKit 52, Unified Expressions, SRanipal 이름을 찾아 연결해요. 결과에 `표정 N/52`로 보여요.
- **표정 효과**: 얼굴 추적 값으로 자동으로 켜지는 효과(홍조, 눈물, 골뱅이눈 등)를 앱에서도 재현할 수 있게 담아요.
- **흔들림(PhysBone)**: 머리카락·귀·꼬리 등의 PhysBone 설정과 충돌 범위를 앱용으로 옮겨요.
- **lilToon 셰이더 동봉**: 아바타가 쓰는 lilToon 셰이더를 파일에 함께 넣어요. iPhone GPU 제한(재질 하나당 텍스처 칸 31개)에 맞게 쓰지 않는 기능을 정리해요.
- **비파괴 최적화**: 같은 재질 합치기, 쓰지 않는 블렌드셰이프·항상 꺼진 메시 제외. 보이는 모습이 거의 같을 때만 적용돼요. 텍스처는 원본 해상도를 유지해요.
- **암호화**: 파일은 FaceLink 앱만 열 수 있게 암호화돼요.

### 이런 경우 확인해 주세요
| 메시지·증상 | 해결 |
|---|---|
| Unity 버전 경고 | Unity 2022.3.22f1로 프로젝트를 열어요. |
| "iOS Build Support를 설치하세요" | 준비물의 방법대로 모듈을 추가하고 Unity를 다시 열어요. |
| 텍스처 칸이 31을 넘음 | 해당 재질에서 쓰지 않는 lilToon 기능(매트캡·림·발광 등)을 끄거나 마스크를 합쳐요. 넘으면 앱에서 셰이더가 단순하게 보일 수 있어요. |
| 지원하지 않는 셰이더 | 현재 확실하게 지원하는 건 lilToon이에요. 다른 셰이더는 다르게 보이거나 분홍색으로 보일 수 있어요. |
| 표정이 0/52 | 아바타에 페이스 트래킹용 블렌드셰이프가 없거나, 표정이 Modular Avatar 등으로 붙는 구성인지 확인해요. |
| 파일이 너무 큼 | 텍스처 크기·폴리곤 수를 줄여요. 앱이 받을 수 있는 크기에는 상한이 있어요. |
| 그 밖의 오류 | **진단 로그 보내기**를 누르면 ZIP이 저장되고 폴더가 열려요. 그 파일을 첨부해 문의해 주세요. 얼굴 값·전체 경로·사용자 이름·키는 들어가지 않아요. 자동으로 전송되지 않아요. |

### 권리와 라이선스
- **본인이 쓸 권리가 있는 아바타만** 내보내 주세요. 구매한 아바타는 작가의 이용 약관을 따라요. 내보낸 파일은 자기 기기에서 쓰는 용도이며, FaceLink에는 아바타를 주고받는 기능이 없어요.
- 이 도구는 MIT 라이선스로 배포돼요. lilToon은 lilxyzw의 MIT 라이선스 셰이더예요.
- © Sorainu Studio

---

## 日本語

VRChat向けに作ったアバターを、iPhone・iPadアプリ **FaceLink** で使える `.flavatar` ファイルにエクスポートするUnityツールです。VRChatへのアップロード時と同じ処理を行い、ゲーム内に近い見た目で持ち込めます。

### 必要なもの
- **Unity 2022.3.22f1**(VRChat指定バージョン)と同じバージョンの **iOS Build Support** モジュール。他のバージョンではエクスポートできません。
  - iOS Build Supportは Unity Hub → インストール → 2022.3.22f1の歯車 → **モジュールを加える** から入れます。MacやiPhoneは不要です。
- VRChat SDK(Avatars)が入ったアバタープロジェクト
- iPhone・iPadの **FaceLink Pro**(自分のアバターの読み込みはPro機能です)
- PCから直接送る場合は **FaceLink PCツール(FaceLink Bridge)**

### インストール
**VCCでインストール(おすすめ)** — 更新がVCCにすぐ表示されます。
1. インストールページ <https://sorainu-studio.github.io/vpm/> で **VCCに追加** を押し、VCCで **I Understand, Add Repository** を押します。
   - ボタンが動かない場合は、VCCの **Settings → Packages → Add Repository** に `https://sorainu-studio.github.io/vpm/index.json` を貼り付けます。ALCOMも同じURLです。
2. アバタープロジェクトの **Manage Project** で **FaceLink Avatar Exporter** の右の **+** を押します。
3. プロジェクトを開き、上部メニューに **FaceLink → Avatar Exporter** が表示されれば完了です。

**unitypackageでインストール** — インストールページから `.unitypackage` をダウンロードし、Unityウィンドウにドラッグして **Import** を押します。

2つの方法を併用しないでください。両方あるとウィンドウに警告が出ます。その場合は `Assets/FaceLinkAvatarKit` フォルダーを削除し、VCC版だけを残してください。

### エクスポート
1. **FaceLink → Avatar Exporter** を開きます(ウィンドウ名は「アバターエクスポーター」)。右上で言語を切り替えられます。
2. **ソース › アバター** にHierarchyのアバターをドラッグします。または **シーンのアバター** の「アバターを選択」から選ぶか、**アバターを検索** を押します。
3. **FaceLinkでの表示名** を確認します。アプリの一覧にこの名前で表示されます。
4. **出力 › 保存先** を確認します。既定は `ドキュメント\FaceLink\Avatars\Outbox` です(OneDriveを使っている場合はOneDrive内のドキュメント)。`...` ボタンで変更できます。
5. **「使用する権利のあるアバターだけをエクスポートします。」** にチェックします。このPCで一度チェックすると記憶されます。
6. **.flavatar をエクスポート** を押します。完了すると結果(表情の接続数・揺れの数・テクスチャスロット・ファイルサイズ・警告)が表示されます。

### アプリへ送る
- **PCツールで送る(おすすめ)**:FaceLink Bridgeのアバター送信欄から送ります。
  1. ファイル一覧からエクスポートした `.flavatar` を選びます。Outboxに保存したファイルは自動で一覧に出ます。別の場所のファイルはこの欄にドラッグします。
  2. 送信先にiPhone・iPadを選びます(**接続済みのデバイス** に「接続済み」と表示されている必要があります)。
  3. 送信ボタンを押します。転送とファイル確認の完了メッセージが出れば完了です。
  - 外出先からTailscaleで送る場合は、先に **リモート接続を許可** を一度押してください。
- **ファイルで送る**:AirDrop、iCloud Drive、メッセンジャーなどでiPhoneに移し、`.flavatar` をタップしてFaceLinkで開くか、アプリの **設定 › アバター › アバターを追加 › ファイルから読み込む** を使います。

### エクスポート時に自動で行うこと
元のプロジェクトとアバターは **変更しません**。すべてエクスポート用のコピーで処理します。
- **NDMFビルド処理**:Modular Avatarで着せた服・小物、Light Limit Changerなど、アップロード時に動くツールを同じように実行します。
- **アニメーターの初期状態**:VRChatで最初に着たときの服・表情の状態をそのまま含めます。
- **表情(フェイストラッキング)の接続**:ARKit 52、Unified Expressions、SRanipalの名前を探して接続します。結果に `表情 N/52` と表示されます。
- **表情エフェクト**:顔の動きで自動的に出るエフェクト(赤面・涙・ぐるぐる目など)をアプリでも再現できるように含めます。
- **揺れ(PhysBone)**:髪・耳・しっぽなどのPhysBone設定とコライダーをアプリ用に移します。
- **lilToonシェーダー同梱**:アバターが使うlilToonシェーダーを同梱します。iPhone GPUの制限(マテリアル1つあたりテクスチャスロット31)に合わせて未使用の機能を整理します。
- **非破壊の最適化**:同じマテリアルの統合、未使用のブレンドシェイプ・常に非表示のメッシュの除外。見た目がほぼ変わらない場合のみ適用します。テクスチャは元の解像度を保ちます。
- **暗号化**:ファイルはFaceLinkアプリだけが開けるように暗号化されます。

### 困ったとき
| メッセージ・症状 | 対処 |
|---|---|
| Unityバージョンの警告 | Unity 2022.3.22f1でプロジェクトを開いてください。 |
| 「iOS Build Supportをインストールしてください」 | 必要なものの手順でモジュールを追加し、Unityを開き直してください。 |
| テクスチャスロットが31を超える | そのマテリアルで使っていないlilToonの機能(マットキャップ・リム・発光など)をオフにするか、マスクをまとめてください。超えるとアプリでシェーダーが簡易表示になることがあります。 |
| 非対応のシェーダー | 現在確実に対応しているのはlilToonです。他のシェーダーは見た目が変わったりピンク色になることがあります。 |
| 表情が 0/52 | フェイストラッキング用のブレンドシェイプがあるか、表情がModular Avatarなどで追加される構成か確認してください。 |
| ファイルが大きすぎる | テクスチャサイズ・ポリゴン数を減らしてください。アプリが受け取れるサイズには上限があります。 |
| その他のエラー | **診断ログを送る** を押すとZIPが保存され、フォルダーが開きます。そのファイルを添えてお問い合わせください。顔の値・フルパス・ユーザー名・鍵は含まれません。自動送信はされません。 |

### 権利とライセンス
- **使用する権利のあるアバターだけ** をエクスポートしてください。購入したアバターは作者の利用規約に従ってください。エクスポートしたファイルは自分のデバイスで使うためのもので、FaceLinkにはアバターをやり取りする機能はありません。
- 本ツールはMITライセンスで配布しています。lilToonはlilxyzw氏によるMITライセンスのシェーダーです。
- © Sorainu Studio

---

## English

A Unity tool that exports your VRChat avatar as a `.flavatar` file for **FaceLink**, the iPhone and iPad face-tracking app. It processes the avatar the same way a VRChat upload does, so it looks close to how it appears in game.

### Requirements
- **Unity 2022.3.22f1** (the version VRChat uses) with the matching **iOS Build Support** module. Export is blocked on other versions.
  - Install iOS Build Support from Unity Hub → Installs → the gear on 2022.3.22f1 → **Add modules**. You don't need a Mac or an iPhone for this.
- An avatar project with the VRChat SDK (Avatars)
- **FaceLink Pro** on iPhone or iPad (importing your own avatar is a Pro feature)
- To send straight from your PC: **FaceLink PC tool (FaceLink Bridge)**

### Install
**With VCC (recommended)** — updates show up in VCC.
1. On the install page <https://sorainu-studio.github.io/vpm/>, click **Add to VCC**, then click **I Understand, Add Repository** in VCC.
   - If the button doesn't work, paste `https://sorainu-studio.github.io/vpm/index.json` into VCC under **Settings → Packages → Add Repository**. ALCOM uses the same URL.
2. In your avatar project's **Manage Project**, click **+** next to **FaceLink Avatar Exporter**.
3. Open the project. When **FaceLink → Avatar Exporter** appears in the top menu, you're ready.

**With the unitypackage** — download the `.unitypackage` from the install page, drag it into the Unity window and click **Import**.

Don't use both. If both are present the window shows a warning; delete the `Assets/FaceLinkAvatarKit` folder and keep the VCC install.

### Export
1. Open **FaceLink → Avatar Exporter**. You can change the language at the top right.
2. Drag your avatar from the Hierarchy into **Source › Avatar**, or pick it under **Avatars in open scenes** ("Select an avatar"), or click **Find avatars**.
3. Check **FaceLink display name**. The app's list uses this name.
4. Check **Output › Save folder**. The default is `Documents\FaceLink\Avatars\Outbox` (inside OneDrive if you use OneDrive). Change it with the `...` button.
5. Tick **"I only export avatars I have the right to use."** This PC remembers it after the first time.
6. Click **Export .flavatar**. A summary shows expressions connected, PhysBones, texture slots, file size and any warnings.

### Send it to the app
- **With the PC tool (recommended)**: use the avatar section of the FaceLink Bridge window.
  1. Pick your exported `.flavatar` from the file list. Files saved to Outbox appear automatically; drag any other file onto that section.
  2. Pick your iPhone or iPad as the target device. It must show as connected under **Connected devices**.
  3. Click the send button. You're done when it reports that the transfer and file check finished.
  - To send from outside your home network over Tailscale, click **Allow remote connection** once first.
- **As a file**: move it to your iPhone with AirDrop, iCloud Drive or a messenger, then tap the `.flavatar` file and open it in FaceLink, or use **Settings › Avatar › Add avatar › Import from Files** in the app.

### What happens automatically on export
Your original project and avatar are **never changed**. Everything runs on an export copy.
- **NDMF build**: runs the same tools as an upload, such as Modular Avatar outfits and accessories and Light Limit Changer.
- **Animator default state**: keeps the outfits and expressions that are on when you first wear the avatar in VRChat.
- **Face tracking**: finds and connects ARKit 52, Unified Expressions and SRanipal names. The summary shows `Expressions N/52`.
- **Expression effects**: keeps the effects your avatar triggers from face tracking (blush, tears, swirl eyes and so on) so the app can play them.
- **PhysBones**: converts PhysBone settings and colliders for hair, ears, tails and more.
- **lilToon bundled**: includes the lilToon shaders your avatar uses and trims unused features to fit the iPhone GPU limit of 31 texture slots per material.
- **Non-destructive optimization**: merges identical materials and drops unused blendshapes and always-hidden meshes, only when the result looks the same. Textures keep their original resolution.
- **Encryption**: the file is encrypted so only the FaceLink app can open it.

### Troubleshooting
| Message or symptom | What to do |
|---|---|
| Unity version warning | Open the project in Unity 2022.3.22f1. |
| "Install iOS Build Support" | Add the module as described under Requirements, then reopen Unity. |
| More than 31 texture slots | Turn off lilToon features that material doesn't use (MatCap, rim light, emission and so on) or combine masks. Above 31, the app may draw that material with a simpler shader. |
| Unsupported shader | lilToon is the shader fully supported right now. Others may look different or turn pink. |
| Expressions 0/52 | Check that the avatar has face-tracking blendshapes, or whether its expressions are added by Modular Avatar or similar tools. |
| File too large | Reduce texture sizes or polygon count. The app has a size limit for imported avatars. |
| Any other error | Click **Send diagnostic logs**. It saves a ZIP and opens the folder; attach that file when you contact us. It contains no face data, full paths, user names or keys, and nothing is sent automatically. |

### Rights and license
- **Only export avatars you have the right to use.** Purchased avatars follow their creator's terms. Exported files are for your own devices; FaceLink has no feature for sharing avatars with others.
- This tool is released under the MIT License. lilToon is an MIT-licensed shader by lilxyzw.
- © Sorainu Studio
