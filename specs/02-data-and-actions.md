# 02 データモデルとアクション契約

アクション名は固定です。公開アクション（UI から使う）と内部アクション（ホストの Muse が使う）を分けます。

## データモデル（概念）

- **regions**：地域マスタ。id、key、表示名、アクセント色、並び順。タブはこのマスタから動的生成する。
- **sources**：情報源。regionId、名前、URL、種別（rss / page）、専用パーサの有無。収集はこのマスタを読む（固定リストを持たない）。
- **articles**：収集した記事。sourceId、region（city key）、タイトル、リード、本文、画像、公開日時、カテゴリ、shopType（開店・閉店系の判定用）、収集日時（createdAt：新着判定に使う）。保持期間 45 日。
- **events**：イベント。articleId（候補）と 1 対 1。タイトル、開始日、終了日、時刻テキスト、会場、city、カテゴリ。終了後 30 日まで保持。
- **candidates**：イベント候補（未処理／処理済みの状態を持つ）。1 記事につき代表イベント 1 件。
- **stores**：スーパー店舗マスタ。店名、city、地区、住所、営業時間、公式 URL、チラシ URL、Instagram URL、X URL、照合キーワード、座標、並び順。
- **store_candidates**：未登録の候補店舗（地図表示用）。店名、住所、営業時間、座標、公式 URL。
- **social_posts**：店舗・チェーンのセール系 SNS 投稿。platform（x / instagram）、storeName、本文、URL、投稿日時。URL で重複排除。
- **favorites**：行きたいを付けたイベント。
- **calendar_reflections**：カレンダー反映を押したイベントの記録（冪等）。
- **venue_coords**：会場名キー → 座標。主要会場を登録する。
- **app_settings**：天気の対象地域、距離の基準地点（どちらも名前＋座標）。未設定時は構築時に決めた既定値。

## 公開アクション

- `getCalendar({days})`：今日（Asia/Tokyo）から指定日数分の日別イベント。複数日イベントは各日に含み、開催中／最終日フラグを付ける。終了時刻が読み取れて過ぎているイベントは除く。
- `getCityFeed({city})`：地域の記事を新しい順に最大 60 件。
- `getShopNews()`：全地域横断の開店・閉店・休業・移転記事を最大 80 件。
- `getArticle({articleId})`：記事詳細（本文つき）。紐づくイベントがあれば開催日時・会場も返す（記事の公開日と混同しないこと）。
- `getTodayDigest()`：「今日の天気」カード用。対象地域の今日の天気（Open-Meteo、30 分キャッシュ。時間別は現在時刻から先のみ）と明日の予報、今日の本人の予定（行きたい＋カレンダー反映済みのうち今日開催のもの。無ければその部分は空）、今日のお買い得（今日公開のセール記事と今日の SNS 投稿、最大 3 件）。
- `getSupermarkets()`：店舗一覧＋セール記事（店舗名を照合して付ける）＋SNS 投稿。
- `getStoreLocations()`：全店舗の座標。未取得で住所がある店舗は国土地理院 API で引いて保存してから返す。
- `getStoreCandidates()`：未登録の候補店舗。登録済みと同一視できる候補は除く。
- `getFavorites()`：行きたい一覧（開催日順、終了分には ended フラグ）。
- `getNewCounts({since})`：指定時刻より後に増えた記事・イベント・SNS 投稿のタブ別件数（新着バッジ用）。
- `toggleFavorite({eventId})`、`recordCalendarReflection({eventId})`
- `refreshLocal({scheduled})`：情報源マスタの全ソースを取得し、新規記事とイベント候補を登録。保持期間を過ぎた記事・イベントを削除。
- `getStatus()`：最終収集時刻と結果サマリ、記事数・イベント数・未処理候補数。
- 地域・情報源の管理：`getRegions`、`addRegion`、`removeRegion`（配下の情報源・記事・イベントも削除）、`getSourceAdmin`、`addSource`（保存前に URL へ実際にアクセスして確認し、読めなければ ok=false と理由を返して保存しない）、`removeSource`。
- 店舗の管理：`addStore`（店名のみ必須。座標が無ければ住所から引く。リンク類が空欄なら登録後に自動調査タスクを起動する）、`updateStore`（住所が変わったら座標を引き直す）、`removeStore`、`reorderStores`。
- 設定：`getAppSettings`、`setPlaceSetting({kind: weather|base, ...})`（住所・地名・駅名から座標を引く。引けなければエラーで設定は変えない）、`resetPlaceSetting({kind})`。

## 内部アクション（ホスト Muse 用）

- `getEventBacklog()`：未処理のイベント候補（タイトル＋本文冒頭、ページ候補は抽出テキスト・日付表記・会場表記つき）。
- `applyEventInfo(...)`：候補ごとにイベント確定情報を投入。candidateId で upsert し、isEvent=false ならイベント化せず処理済みにする（既存イベントがあれば削除）。
- `addSocialPosts({platform, storeName, text, url, postedAt})`：SNS 投稿の投入。URL で重複排除。
- `addStoreCandidates(...)`：候補店舗の投入。実在確認できた店舗だけを渡す。登録済み・既存候補と店名が一致するものはスキップ。
- `applyStoreLinks({storeId, url?, flyerUrl?, instagramUrl?, xUrl?, hours?})`：店舗リンクの紐付け。空欄の項目だけを埋め、入力済みは上書きしない。実際に確認できた値だけを渡す。
- `setVenueCoord({venueKey, lat, lng})`：会場座標の登録・更新。実在確認できた場合のみ。
- `seedVenueCoords()` / `seedStores()`：初期データの冪等投入（構築時のみ）。

## イベントカテゴリ

10 種：グルメ／マルシェ・市場／季節・祭り／音楽／スポーツ・健康／展示・文化／子ども・親子／自然・公園／講座・学習／その他。タイトルと会場から自動判定する。フィルタチップは「カテゴリ」「地域」の小ラベル付きで、折り返し表示（横スクロールにしない）。複数選択でき、両方の条件は AND で効く。**絞り込みの意味は「何も選択していない状態＝全表示」とし、チップを選んだときだけその条件で絞る。** 初期状態で全チップが選択済み扱いになり、外すと消える方式は分かりにくいので採用しない。
