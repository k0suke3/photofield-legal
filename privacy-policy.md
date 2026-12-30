---
layout: default
title: プライバシーポリシー / Privacy Policy
---

# プライバシーポリシー / Privacy Policy

[English version](#english)

**対象アプリ:** PhotoField Simulator（以下「本アプリ」）<br>
**提供者:** 末次厚裕<br>
**お問い合わせ:** photofieldsim.support@gmail.com<br>
**最終更新日:** 2026-07-29

---

## 1. はじめに

本ポリシーは、本アプリがどのような情報を取得し、どのように利用・管理するかを説明します。
本アプリをご利用いただくことで、本ポリシーに記載された取り扱いに同意したものとみなします。

## 2. 基本方針：写真は端末内で処理します

本アプリの中心的な機能（深度マップ推定、被写体マット、顔ランドマーク検出、ボケ・
ライティングのシミュレーション）は、**すべてお客様の端末内（オンデバイス）で実行**されます。

- お客様が読み込んだ**写真・画像、およびその処理結果を、当社のサーバーや第三者へ
  アップロード・送信することはありません。**
- 処理は一時的に端末のキャッシュ領域を使用し、不要になったデータは破棄されます。

## 3. 顔データ（顔ランドマーク）の取り扱いについて

本アプリは、ライティングシミュレーション機能の精度向上のため、お客様が読み込んだ写真から
**顔の輪郭・起伏を示す座標情報（顔ランドマーク）を端末内で一時的に検出**します。これは
顔認証や個人の識別を目的としたものではなく、鼻や頬の陰影を写真上に自然に描画するための、
一時的な形状情報としてのみ使用します。

- **収集する顔データ**: 端末内AI処理により算出される、顔の輪郭・起伏を示す座標データ
  （顔ランドマーク）。顔画像そのものの保存や、個人を識別するための特徴量（テンプレート）
  の生成・保存は行いません。
- **利用目的**: ライティングシミュレーション時に、顔の凹凸に沿った自然な陰影（鼻の影など）
  を描画するためにのみ使用します。個人の識別・認証、プロファイリング、広告目的には一切
  使用しません。
- **第三者への共有**: 行いません。検出処理はすべてお客様の端末内（アプリ内の隔離された
  処理領域）で完結し、社外のサーバーや第三者へ送信・共有されることはありません。
- **保存場所・保存期間**: 顔ランドマークデータは端末のメモリ上でのみ一時的に保持され、
  ディスクや外部サーバーには一切保存されません。別の写真へ切り替えた場合、またはアプリを
  終了した場合に自動的に破棄されます。
- **削除**: 上記の通り永続的な保存を行わないため、お客様側で削除操作が必要なデータは
  存在しません。

## 4. 取得する情報と利用目的

| 情報の種類 | 内容 | 利用目的 | 送信の有無 |
|---|---|---|---|
| 写真・画像 | お客様が選択した画像 | 端末内でのボケ/ライティングのシミュレーション | 送信しない（端末内処理） |
| 顔ランドマークデータ | 写真から検出した顔の輪郭・起伏の座標情報 | ライティングの陰影描画（[第3章](#3-顔データ顔ランドマークの取り扱いについて)参照） | 送信しない（端末内処理・非永続） |
| 画像メタデータ（EXIF） | 焦点距離・F値・センサー情報・被写体距離など | レンズ設定の自動入力 | 送信しない（端末内処理） |
| 購入情報 | 購入の有無・取引識別子（Pro解放状態） | アプリ内課金の提供・復元 | 課金事業者（RevenueCat / 各ストア）が処理 |
| 利用状況データ | 画面操作・機能利用などのイベント、端末・利用環境の情報、端末単位の識別子（仮名） | 機能改善・不具合把握 | 分析事業者（PostHog）へ送信 |
| クラッシュ情報 | エラー内容・端末/OS情報・診断情報 | 不具合の検知と修正 | 監視事業者（Sentry）へ送信 |

本アプリはアカウント登録を必要とせず、氏名・メールアドレス等を直接取得しません。

## 5. AIモデルのダウンロードについて

オンデバイス処理に用いるAIモデルは、初回利用時に以下の第三者CDNから端末へ
ダウンロードされ、以降は端末にキャッシュされます。**この通信はモデルファイルの取得であり、
お客様の写真や顔データを送信するものではありません。** ただし、一般的なネットワーク通信と
同様、これらの配信元はリクエストに伴う標準的な情報（IPアドレス等）を取得し得ます。

- jsDelivr / Hugging Face（深度推定・被写体マット用モデル）
- Google（MediaPipe 顔ランドマークモデル）

## 6. 利用する第三者サービス

本アプリは、以下の第三者サービスを利用します。各サービスはそれぞれの目的のために必要な
情報を取得・処理し、取得され得る情報には端末・OSの情報、IPアドレス、端末単位の識別子（仮名）
等が含まれます。各社による取り扱いは各社のプライバシーポリシーに従います。**顔データは
これらのいずれのサービスにも送信・共有されません。**

- **RevenueCat（アプリ内課金管理）** — 購入・復元の処理およびPro状態の判定のため、匿名の
  アプリ利用者ID、購入トランザクション情報、端末・ストア情報等を扱います。 / [RevenueCat Privacy](https://www.revenuecat.com/privacy)
- **PostHog（製品分析）** — 機能改善のため、画面操作などの利用イベント、端末・利用環境の
  情報、端末単位の識別子（仮名）を取得します。当社はこれらを用いて個人を直接特定すること
  はありません。 / [PostHog Privacy](https://posthog.com/privacy)
- **Sentry（クラッシュ監視）** — 不具合の検知・修正のため、クラッシュ時のエラー情報、
  端末・OS情報、診断情報等を取得します。 / [Sentry Privacy](https://sentry.io/privacy/)
- **Apple App Store / Google Play** — 課金の決済・領収・返金処理は各ストアが行います。

これらのサービスを通じて取得される情報の詳細・保存期間は各社のプライバシーポリシーを
ご確認ください。当社のデータ取得内容は、各ストアのプライバシー表示（Apple「Appのプライバシー」／
Google Play「データセーフティ」）にも記載し、本ポリシーと整合させます。

## 7. データの第三者提供

当社は、上記サービスの提供に必要な範囲を除き、お客様の情報を第三者へ販売・提供しません。
法令に基づく開示要請がある場合を除きます。**顔データについては、上記第3章の通り、
いかなる第三者への提供も行いません。**

## 8. データの保管と保存期間

端末内の処理データ（画像・深度・顔ランドマーク・キャッシュ）は処理に必要な期間のみ
端末に保持され、アプリのキャッシュ削除や再処理により破棄されます。第三者サービスが
保持するデータの保存期間は各社のポリシーに従います。

## 9. お客様の選択と権利

- 写真ライブラリへのアクセス許可は、端末の設定からいつでも変更できます。
- 分析・クラッシュ情報の送信は、当該機能が無効な構成では行われません。
- お住まいの地域の法令（GDPR、日本の個人情報保護法 等）に基づくお問い合わせは、
  上記連絡先までご連絡ください。

## 10. 子どものプライバシー

本アプリは一般利用者向けであり、13歳未満の子どもを主たる対象としていません。当社は
13歳未満の子どもから意図的に個人情報を収集しません。保護者の方で、お子様が情報を提供した
可能性がある場合は、上記連絡先までご連絡ください。確認のうえ削除等の対応を行います。
なお、未成年者によるアプリ内課金は、利用規約に定めるとおり親権者等の同意を前提とします。

## 11. 国外へのデータ移転

第三者サービスの利用に伴い、データが提供国以外（例：米国）で処理される場合があります。
**顔データは第三者サービスへ送信されないため、この移転の対象には含まれません。**

## 12. セキュリティ

当社は取得情報の保護に努めますが、インターネット通信や保存の安全性を完全に保証する
ことはできません。

## 13. 本ポリシーの変更

本ポリシーは必要に応じて改定されることがあります。重要な変更はアプリ内またはストア上で
通知します。

## 14. お問い合わせ

本ポリシーに関するご質問は photofieldsim.support@gmail.com までご連絡ください。

---

# Privacy Policy (English) {#english}

This is an English translation of the Japanese policy above. If the two differ, the Japanese version prevails.

**App:** PhotoField Simulator ("the App")<br>
**Provider:** Kosuke Suetsugu (末次厚裕) ("we", "us")<br>
**Contact:** photofieldsim.support@gmail.com<br>
**Last updated:** July 29, 2026 (English translation added December 31, 2026)

## 1. Introduction {#en-1}

This policy explains what information the App obtains and how that information is used and managed.
By using the App, you are deemed to have agreed to the practices described in this policy.

## 2. Our basic approach: photos are processed on your device {#en-2}

The App's core features (depth map estimation, subject matting, face landmark detection, and bokeh and lighting simulation) **all run on your device**.

- **We do not upload or send the photos and images you import, or the results of processing them, to our servers or to any third party.**
- Processing temporarily uses your device's cache storage, and data that is no longer needed is discarded.

## 3. Handling of face data (face landmarks) {#en-3}

To improve the accuracy of the lighting simulation, the App **temporarily detects, on your device, coordinates that describe the contours and relief of the face (face landmarks)** in the photo you import. This is not intended for face recognition or for identifying individuals. The coordinates are used only as temporary shape information, so that the shadows of the nose and cheeks can be drawn naturally on the photo.

- **Face data collected**: Coordinate data describing the contours and relief of the face (face landmarks), calculated by on-device AI processing. We do not store images of the face itself, and we do not generate or store feature data (templates) that could identify an individual.
- **Purpose of use**: Used only to draw natural shadows that follow the shape of the face (such as the shadow of the nose) during lighting simulation. It is never used for identification or authentication, profiling, or advertising.
- **Sharing with third parties**: None. Detection takes place entirely on your device (in an isolated processing area within the App), and the data is never sent to or shared with external servers or third parties.
- **Storage location and retention period**: Face landmark data is held only temporarily in your device's memory and is never saved to disk or to an external server. It is automatically discarded when you switch to another photo or close the App.
- **Deletion**: Because the data is not stored permanently, as described above, there is no data that you need to delete.

## 4. Information obtained and purposes of use {#en-4}

| Type of information | Details | Purpose | Sent off the device? |
|---|---|---|---|
| Photos and images | Images you select | Bokeh and lighting simulation on your device | No (processed on device) |
| Face landmark data | Coordinates describing the contours and relief of the face, detected from the photo | Drawing lighting shadows (see [Section 3](#en-3)) | No (processed on device, not stored) |
| Image metadata (EXIF) | Focal length, f-number, sensor information, subject distance, etc. | Filling in lens settings automatically | No (processed on device) |
| Purchase information | Whether a purchase was made, transaction identifiers (Pro unlock status) | Providing and restoring in-app purchases | Processed by payment providers (RevenueCat / each store) |
| Usage data | Events such as screen operations and feature use, information about the device and environment, a device-level identifier (pseudonymous) | Improving features and understanding problems | Sent to our analytics provider (PostHog) |
| Crash information | Error details, device/OS information, diagnostic information | Detecting and fixing problems | Sent to our monitoring provider (Sentry) |

The App does not require an account and does not directly obtain your name, email address, or similar information.

## 5. Downloading AI models {#en-5}

The AI models used for on-device processing are downloaded to your device from the following third-party CDNs on first use and are then cached on your device. **This communication retrieves model files. It does not send your photos or face data.** However, as with any network communication, these providers may obtain standard information that accompanies a request, such as your IP address.

- jsDelivr / Hugging Face (models for depth estimation and subject matting)
- Google (MediaPipe face landmark model)

## 6. Third-party services we use {#en-6}

The App uses the following third-party services. Each service obtains and processes the information needed for its own purpose. This may include device and OS information, IP addresses, and device-level identifiers (pseudonymous). Each company handles information according to its own privacy policy. **Face data is not sent to or shared with any of these services.**

- **RevenueCat (in-app purchase management)**: Handles an anonymous app user ID, purchase transaction information, and device and store information in order to process and restore purchases and determine Pro status. / [RevenueCat Privacy](https://www.revenuecat.com/privacy)
- **PostHog (product analytics)**: Obtains usage events such as screen operations, information about the device and environment, and a device-level identifier (pseudonymous) in order to improve features. We do not use this information to directly identify individuals. / [PostHog Privacy](https://posthog.com/privacy)
- **Sentry (crash monitoring)**: Obtains error information at the time of a crash, device and OS information, and diagnostic information in order to detect and fix problems. / [Sentry Privacy](https://sentry.io/privacy/)
- **Apple App Store / Google Play**: Each store handles payment, receipts, and refunds.

For details of the information obtained through these services and how long it is kept, please see each company's privacy policy. We also describe the data we obtain in each store's privacy section (Apple "App Privacy" / Google Play "Data safety") and keep it consistent with this policy.

## 7. Providing data to third parties {#en-7}

We do not sell or provide your information to third parties, except to the extent necessary to provide the services above or where disclosure is requested under applicable law. **As stated in Section 3, face data is not provided to any third party.**

## 8. Data storage and retention {#en-8}

Data processed on your device (images, depth, face landmarks, cache) is kept on the device only for as long as processing requires, and is discarded when the App's cache is cleared or the data is processed again. Data held by third-party services is kept according to each company's policy.

## 9. Your choices and rights {#en-9}

- You can change the App's access to your photo library at any time in your device settings.
- Analytics and crash information is not sent in configurations where those features are disabled.
- For inquiries based on the laws of your region (such as the GDPR or Japan's Act on the Protection of Personal Information), please contact us at the address above.

## 10. Children's privacy {#en-10}

The App is intended for a general audience and is not directed primarily at children under 13. We do not knowingly collect personal information from children under 13. If you are a parent or guardian and believe your child may have provided information, please contact us at the address above. We will look into it and take appropriate action, such as deletion. In-app purchases by minors require the consent of a parent or guardian, as set out in the Terms of Use.

## 11. International data transfers {#en-11}

Because we use third-party services, data may be processed outside the country where it was provided (for example, in the United States). **Face data is not included in these transfers because it is not sent to third-party services.**

## 12. Security {#en-12}

We work to protect the information we obtain, but we cannot guarantee the complete security of internet communication or storage.

## 13. Changes to this policy {#en-13}

This policy may be revised as necessary. We will give notice of important changes in the App or on the store.

## 14. Contact {#en-14}

If you have questions about this policy, please contact photofieldsim.support@gmail.com.
