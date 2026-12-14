# FunNow・ThaiHand 掲載のバンコク「ハーブボール（Hot Herbal Compress）」メニュー網羅調査（頭・足の有無／1人999THB以下）

> 調査日・取得日: すべて 2026-12-14。
> 予算基準: 1人 **999 THB以下**（1,000 THB ちょうどは超過扱い）、2人合計 2,000 THB 未満。
> 分類: (A) ハーブボール＋頭＋足すべて明記・≤999 / (B) ハーブボール＋頭か足のどちらか明記・≤999 / (C) ハーブボールのみ明記・≤999 / (D) 予算超過だが注目。
> 「Thai massage」「full body」だけでは頭・足を推定せず **未確認** とした。「Foot Bath（足湯）」は足のマッサージとは別物として扱った。
> 出典ラベル: **[PLATFORM]** = 予約サイト本体の掲載文（メニュー名・含まれるもの・ハイライト・価格）。**[AI要約]** = FunNow ページ上の「AI Summary / Google Review Highlights」（FunNow が作った Google 口コミの要約で、口コミの原文ではない）。**[BLOG]** = ThaiHand 自社ブログ。**[検索抜粋]** = ページそのものではなく、Web 検索ツールが返したページ抜粋。

## 調査範囲・アクセス状況（どこまで網羅できたか）

### Takeaway
FunNow はバンコクの「Massage | Spa」カテゴリ **全196店舗の店舗ページ**（すべて HTTP 200）を取得し、ハーブボール系商品 **50件以上の商品ページ**を直接読んだ（各ページ1回、約1.3秒間隔）。ThaiHand の店舗ページは JavaScript でしか描画されないため、普通の HTTP 取得ではメニューが読めない。そこで ThaiHand は、サーバー側で描画される自社ブログ（2026年10〜11月の掲載データ）と検索抜粋だけで調べた。

### Cited Findings
- FunNow バンコク「Massage | Spa」カテゴリは「1 - 20 of 196 results」と表示され、`?page=1..10` で全196店舗の店舗IDを取得できた。 — [FunNow Bangkok Massage | Spa](https://www.myfunnow.com/en/regions/13/categories/11271)
- FunNow 自身のサイト内検索（Bangkok, キーワード "herbal compress"）は46件。突き合わせると、上の196店舗で見つからなかったハーブボール商品はなかった（ヒットした残りの店は説明文に "herbal" を含むだけで、ハーブボール商品はなかった：Mind n Matter Chit Lom、Spring massage Asok/Rama 9、Eden Nana、Relaxing Time Asoke、Cleann Sleep Salon）。 — [FunNow search](https://www.myfunnow.com/en/regions/13/search?filter_keyword=herbal%20compress)
- 他カテゴリ（Facial | Clinic | SPA、Luxury Massage、Value Massage From ฿199）にだけ出てくるマッサージ店が4店あった。うち Gold Hand Massage (Sukhumvit 80) だけがハーブボール商品「Herbal Compress Massage 90/120 Mins」From 750（原価950）を掲載。 — [FunNow Gold Hand Sukhumvit 80](https://www.myfunnow.com/en/branches/3051026253951)
- **注意**: FunNow の店舗ページの「Popular Deals」には、その店の商品がすべて載るわけではない。Bangkok Spa (Siam) の「Thai Compress Massage 90 Mins」（999 THB）と The Hummingbird (Chitlom) の「Thai Herbal Compress + Free DIY Yadom workshop」は、店舗ページの一覧になく、検索経由で見つかった商品ページにだけ存在した。 — [FunNow Bangkok Spa branch](https://www.myfunnow.com/en/branches/3046895795046); [FunNow Bangkok Spa Thai Compress 90](https://www.myfunnow.com/en/products/3662996604386)
- ThaiHand 店舗ページ（例: Pela）は約9.9KB のシェルで、`<title>`・meta description（「Book Pela Thai Massage (Siam Square soi6) … best deals up to 50%」）以外にメニュー本文がない。 — [ThaiHand Pela](https://thaihandmassage.com/en/shop/pela-thai-massage-siam-square-soi6)
- ThaiHand ブログ（WordPress、サーバー描画）は HTTP 200 で本文を取得できた。Siam 記事は「Prices/ratings from ThaiHand partner listings, checked 29 October 2026」、価格記事は「pulled 27 October 2026」と明記。 — [ThaiHand blog: 5 Best Massages Near BTS Siam (2026)](https://thaihandmassage.com/blogs/en/3-recommended-spas-siam-2026/); [ThaiHand blog: How much is a massage in Bangkok? 2026](https://thaihandmassage.com/blogs/en/how-much-is-a-massage-in-bangkok/)

### Inferences
- FunNow の「店舗ページに載っている商品」は事実上すべて確認した。一方で、店舗ページに出ない隠れ商品（Bangkok Spa 999 のような例）は検索経由でしか見つからず、取りこぼしがありうる。
- ThaiHand は、アプリ側の現在価格（時間帯で変わる割引後価格）を直接確認できなかった。ThaiHand 由来の価格は「ブログ掲載時点（10月下旬）のメニュー価格」か「検索抜粋」のどちらか。

### Gaps
- ThaiHand のメニューを返す API ホスト（api.thaihandmassage.com）への通常リクエストは、このセッションの権限判定で**拒否**された。そのため使っていない。ThaiHand の個別店舗メニュー・割引後価格・内容説明は大半が **未確認**。
- ThaiHand ショップページは WebFetch では名前解決できなかった（curl では HTTP 200 だがメニューは JavaScript 描画）。
- 403/429/チャレンジは、FunNow・ThaiHand とも一度も発生しなかった。
- FunNow の利用者口コミ本文は、静的 HTML に含まれていなかった。取れたのは「件数・平均」と Google 口コミの AI 要約だけ。

## FunNow：ハーブボール入り・1人999以下のメニュー（A〜C分類）と内容表記

### Takeaway
FunNow には、**ハーブボール＋頭＋足を3つとも明記して999以下という (A) 該当メニューはなかった**。最有力は **Nikko Thai Massage 1 / 2 / 4 の「Foot & Traditional Thai Massage with Herbal Compress 120 mins」945 THB（通常1,050）** で、ハーブボールと足はメニュー名に明記されているが、頭は **未確認**（B）。サイアムから徒歩圏で予算内なのは、Lek 系の「Thai Massage with (Hot) Herbal Compress」90分（945 または 855）と、Bangkok Spa の「Thai Compress Massage 90 Mins」999（予算上限ぴったり）。どちらも頭・足は未確認（C）。

### Cited Findings

**(B) ハーブボール＋足（明記）・頭は未確認・≤999**

- **Nikko Thai Massage 1 (Phaya Thai)** 「Foot & Traditional Thai Massage with Herbal Compress 120/150/180 mins」
  - [PLATFORM] 価格: 120 Mins「FunNow Price: ฿945 / Original Price: ฿1050」。150分 1,170（通常1,300）、180分 1,350（通常1,500）。2人なら 120分 1,890。
  - [PLATFORM] 含まれるもの: 「Service Include ・Foot Bath ・Thai Massage ・Herbal tea」。
  - [PLATFORM] ハイライト本文は「An ancient massage technique that uses pressure and stretching…」だけで、頭・足の部位説明はない。足はメニュー名の「Foot &」で明記、ハーブボールも名前で明記、**頭は未確認**。
  - 住所: 3/1 Rang Nam Alley, Thanon Phaya Thai, Ratchathewi。「Near BTS Phaya Thai Station, biking distance 6 Mins」。
  - 評価: FunNow 0.0（Review 0）。[AI要約] Google 4.6「Strong, skilled massage brings real relief from tension, and the price feels like a steal.」
  - 条件: 「Please arrive at the shop 10 Mins before service time.」。FAQ の営業時間は毎日 10:00-21:00、予約は30日先まで。新規ユーザー限定の表記なし。部屋タイプの記載なし。
  - — [FunNow Nikko 1 product](https://www.myfunnow.com/en/products/3276409787419); [FunNow Nikko 1 branch](https://www.myfunnow.com/en/branches/3053614051916)
- **Nikko Thai Massage 2 (Phaya Thai)**: 同名メニュー・同価格（120分 945／通常1,050）・同じ内容表記。
  - 住所: 4, 3 Rang Nam Alley, Ratchathewi（BTS Phaya Thai から自転車6分）。
  - [AI要約] Google 4.8「Foot massage lands with perfect pressure; skilled hands, easy value.」「Clean, calming rooms feel like a reset button」。FunNow レビュー0件。
  - — [FunNow Nikko 2 product](https://www.myfunnow.com/en/products/3276489691440); [FunNow Nikko 2 branch](https://www.myfunnow.com/en/branches/3053607085449)
- **Nikko Thai massage 4 (Ratchathewi)**: 同名メニュー・同価格（120分 945／通常1,050）。
  - 住所表記は Nikko 2 と同じ「4, 3 Rang Nam Alley」なのに、最寄りは「Near BTS Ratchathewi Station, walking distance 1 Mins」と書かれている（Nikko 2 の表記と食い違い）。
  - [AI要約] Google 4.8「Perfect-pressure foot massage from skilled hands」。
  - — [FunNow Nikko 4 product](https://www.myfunnow.com/en/products/3668954470750); [FunNow Nikko 4 branch](https://www.myfunnow.com/en/branches/3380464446819)
- **PitiPata Massage (Phloen Chit)** 「Foot Massage + Hot compressed herbal ball (60/90/120mins)」
  - [PLATFORM] 60 Mins「FunNow Price: ฿710 / Original Price: ฿950」→ 2人 1,420。90分 1,060、120分 1,320 はどちらも超過。
  - [PLATFORM] 含まれるもの: 「Foot Bath / Foot Massage / Hot compressed herbal ball / Herbal tea」。ハイライトは「A type of massage that focuses on the feet…」。
  - 足とハーブボールは明記、頭は未確認。60分（希望の下限）。
  - 住所: 888/7-9 Phloen Chit Rd, Lumphini, Pathum Wan、「Near BTS Phloen Chit Station, walking distance 1 Mins」。
  - 評価: FunNow 5.0（2件）、[AI要約] Google 4.6。予約は7日先まで。
  - — [FunNow PitiPata product](https://www.myfunnow.com/en/products/3662236339816); [FunNow PitiPata branch](https://www.myfunnow.com/en/branches/3379290947672)
- **8 Elements Spa Massage (Sukhumvit 39)** 「Thai Herbal Compress (Warm herbal ball combine with Thai Massage) 90/120 Mins」
  - [PLATFORM] 90 Mins「FunNow Price: ฿968 / Original Price: ฿998」→ 2人 1,936。120分 1,298（通常1,398）は超過。
  - [PLATFORM] 「you will receive a complimentary 5-minute foot massage with premium quality foot spa salt」。足は**わずか5分**で明記、頭は未確認。施術前に Thai drink とクールタオル、施術後に hot tea と Thai snacks。ハーブ構成（lemongrass, ginger/galanga, kaffir lime, turmeric, tamarind leaves, camphor）も記載。
  - 住所: 1, 7 Soi Sukhumvit 39、「Near BTS Phrom Phong Station (Exit 2), walking distance 3 Mins」。
  - 評価: FunNow 5.0（24件）。FAQ の営業時間は 10:00-22:00。
  - — [FunNow 8 Elements product](https://www.myfunnow.com/en/products/3202315411980); [FunNow 8 Elements branch](https://www.myfunnow.com/en/branches/3045043709105)

**(C) ハーブボールのみ明記（頭・足は未確認）・≤999 — サイアム周辺**

- **Lek Foot Massage (Siam Square)**（412/3 Siam Square Soi 6、BTS Siam 徒歩3分）「Thai Massage with Herbal Compress 60/90/120 Mins」
  - [PLATFORM] 60分 585（通常650）、**90分 855（通常950）→ 2人 1,710**、120分 1,080（通常1,200）は超過。
  - [PLATFORM] 「Service Include ・Foot Bath ・Massage ・Herbal Tea」、「Thai massage with hot compress, a perfect combination of full body traditional thai massage together with a warm compress」。頭・足のマッサージは未確認（足湯のみ明記）。
  - 評価: FunNow 4.0（1件）、[AI要約] Google 4.7「Foot massage lands just right, with skilled hands…」。
  - — [FunNow product](https://www.myfunnow.com/en/products/3625119261418); [branch](https://www.myfunnow.com/en/branches/3368054799316)
- **Lek Massage (BTS Siam)**（402 Rama 1 Rd、BTS Siam Exit 6 徒歩3分）「Thai Massage with Herbal Compress 60/90/120 Mins」
  - [PLATFORM] 「Thai Massage with Hot Herbal Compress -90 Mins ・FunNow Price: ฿945 ・Original Price: ฿1050」→ 2人 1,890。60分 685（750）、120分 1,170（1,300）は超過。
  - 含まれるものは「Thai Massage with Hot Herbal Compress」のみで、足湯の表記なし。頭・足は未確認。
  - 評価: FunNow 0件、[AI要約] Google 4.8。
  - — [FunNow product](https://www.myfunnow.com/en/products/3626315351353); [branch](https://www.myfunnow.com/en/branches/3368246744671)
- **Lek Massage (Siam Square Soi 6)**（412/8-9 Siam Square soi6、BTS Siam 徒歩2分）: 同じ 90分 945（通常1,050）。FunNow 5.0（1件）、[AI要約] Google 4.9「Skilled Thai and foot massages melt shoulder tension」。 — [FunNow product](https://www.myfunnow.com/en/products/3626524504825)
- **Lek Massage House (BTS National Stadium)**（887/1 Rama I Rd、徒歩2分）: 同じ 90分 945（通常1,050）。FunNow 0件、[AI要約] Google 4.6。 — [FunNow product](https://www.myfunnow.com/en/products/3626442639780)
- **Bangkok Spa (Siam)**（Pathumwan Princess Hotel 8F、BTS National Stadium 徒歩5分）「Thai Compress Massage 90 Mins」
  - 商品ページの構造化データ（JSON-LD）の価格は **999 THB** → 2人 **1,998（上限ぴったりで余裕なし）**。通常価格は本文に表示がなく **未確認**。
  - [PLATFORM] 「Service Include ・Foot Bath ・Thai Compress Massage ・Herbal tea」。頭・足は未確認。
  - **この商品は店舗ページの Popular Deals 一覧に載っていない**。予約できるかは未確認。
  - 評価: FunNow 5.0（16件）、ページ上の表記は「Google 4.6 stars」。
  - — [FunNow product](https://www.myfunnow.com/en/products/3662996604386)
- 同じ Lek チェーン（「Thai Massage with (Hot) Herbal Compress」90分 945・通常1,050、内容表記も同じ）は、ほかに次の店舗にもある: Lek BTS Asok、BTS Phrom Phong、Sukhumvit 22、Lek Massage Gold (Sukhumvit 24)、Lek Massage & Salon (Sukhumvit 24)、Lek Massage & Salon (Nana)、Thonglor（Ekkamai Soi 5）、Sukhumvit 49、The Residence Thonglor、Maison (Sukhumvit 24)、@The Quarter Saladaeng、@The Heritage Chong Nonsi、Chinatown、@The Quarter Hua Lamphong、The Quarter Chaophraya、さらに遠方（Samrong、Ladprao Soi 4、Ramkhamhaeng）。 — 例: [Lek BTS Asok](https://www.myfunnow.com/en/products/3625135743413); [Lek Phrom Phong](https://www.myfunnow.com/en/products/3626510251582); [Lek Chong Nonsi](https://www.myfunnow.com/en/products/3626428386585)
- **Lek Massage (Nana)**（134 Sukhumvit Rd、BTS Nana 徒歩3分）と **Nuch Massage By Lek (Sukhumvit 24)**（BTS Phrom Phong Exit 4 徒歩2分）: Lek Foot Siam と同じ構成（90分 855・通常950、Foot Bath + Herbal Tea 付き）。Nuch は FunNow 4.6（5件）。 — [Lek Nana](https://www.myfunnow.com/en/products/3625027024211); [Nuch](https://www.myfunnow.com/en/products/3626458854511)

**(C) ハーブボールのみ明記・≤999 — 中心部からやや遠い店**

- **Gold Hand Massage (Sukhumvit 71)**（BTS Phra Khanong から自転車5分）「Herbal Compress Massage 90/120 Mins」
  - [PLATFORM] 90分「FunNow Price: 750฿ / Original Price: 950฿」→ 2人 1,500。120分「1000฿」（通常1,200）は**超過**（1,000ちょうど）。含まれるものは「Herbal Compress Massage / Herbal tea」。
  - 評価: FunNow 5.0（3件）。Sukhumvit 80 店も同価格。
  - — [FunNow product](https://www.myfunnow.com/en/products/3248593433441); [Sukhumvit 80](https://www.myfunnow.com/en/branches/3051026253951)
- **Takrai Hom Massage 4 (On Nut)**（Sukhumvit 79、BTS On Nut 徒歩5分）「Herbal Ball Massage 60/90/120 Mins」
  - [PLATFORM] 60分 450、90分 625、**120分 800 → 2人 1,600**。含まれるものは「Foot Bath / Herbal Ball Massage / Herbal tea」。
  - ハイライトには warm oil の説明とハーブボールの説明が並んでいる。頭・足は未確認。
  - 評価: FunNow 5.0（**228件**、今回の候補で最多）。
  - — [FunNow product](https://www.myfunnow.com/en/products/3209706601880)
- **Nut Beauty Massage (Rama 9)**（MRT Phra Ram 9 から自転車5分）: 90分 850。120分 1,000 は超過。FunNow 0件。 — [FunNow product](https://www.myfunnow.com/en/products/3213802440866)
- 遠方（サイアムから30分を超える可能性が高い）の予算内ハーブボール:
  - Cozy Massage (Lad Phrao, MRT Phawana) 90分 800（通常850）、Foot Bath 付き — [link](https://www.myfunnow.com/en/products/3251948367291)
  - Ozone Spa (Wutthakat) 120分 700、Foot Bath 付き — [link](https://www.myfunnow.com/en/products/3206971444561)
  - Wintate (Prawet) 120分 600 — [link](https://www.myfunnow.com/en/products/3225153540447)
  - Baan San Rak (Phet Kasem) 120分 650 — [link](https://www.myfunnow.com/en/products/3208571850277)

**(D) 予算超過だが注目**

- **Nikko 1 / 2 / 4「Foot & Neck Shoulder Back Massage with Balm & Herbal Compress 120/150/180 mins」120分 1,125（通常1,250）→ 超過**。
  - [PLATFORM] ハイライトに「A type of massage that focuses on the feet … + A neck and shoulder massage typically involves … the muscles and tissues of the **head**, neck, and shoulders」とある。**FunNow で唯一、ハーブボール＋足＋頭がすべて本文に出てくる商品**だが、予算を126 THB 超える。
  - — [Nikko 1](https://www.myfunnow.com/en/products/3276413062106); [Nikko 2](https://www.myfunnow.com/en/products/3276492829951); [Nikko 4](https://www.myfunnow.com/en/products/3668957740829)
- Lek 系の120分 1,170（通常1,300）、Lek Foot Siam / Nana / Nuch の120分 1,080（通常1,200）、PitiPata 90分 1,060、8 Elements 120分 1,298 → いずれも超過。 — 上記各商品ページ
- **Khagee Thai Massage (Charoen Krung 83/1)**「Khagee Signature (Thai Massage, Aromatherapy Oil Massage With Herbal Ball Hot Compress) 150 Mins」FunNow 1,020（通常1,600）。
  - [PLATFORM]「Relaxing massage reduces tension and fatigue. from head to toe」。150分で超過、しかも店舗一覧では「Sold out」。
  - — [FunNow product](https://www.myfunnow.com/en/products/3633565721561)
- そのほかの超過ハーブボール商品:
  - Bangkok Spa (Siam) Aroma Oil Massage with Hot Herbal Compress 90分 1,600（通常2,290） — [link](https://www.myfunnow.com/en/products/3653854226516)
  - The Hummingbird (Chitlom, Langsuan) Thai Herbal Compress + DIY Yadom 90分 1,990（通常2,200）／120分 2,390、FunNow 4.9（13件） — [link](https://www.myfunnow.com/en/products/3635450446031)
  - Thailanta Silom 60分 1,425 — [link](https://www.myfunnow.com/en/products/3675542923300)
  - Bangrak Spa 120分 1,180 — [link](https://www.myfunnow.com/en/products/3674267935098)
  - Yumoto Spa (Phrom Phong) 90分 1,680（平日のみ、購入後1か月以内） — [link](https://www.myfunnow.com/en/products/3664292513557)
  - Makkha Marriott Sukhumvit 24 Thai Herbal Ball 60分 1,390
  - Chiva Rak 60分 1,500
  - Krystal Bangna 90分 1,425〜
  - Borisud Mode Sathorn 90分 1,899
  - AvaniSpa Cannabis Compress 90分 2,050

**既知リードの再確認**

- **Nikko Thai Massage 3 (Siam Square)**（392/30 Rama I Rd、BTS Siam 徒歩1分）: 掲載4商品にハーブボールはない。
  - 4商品: Thai Massage with Tiger Balm 60分 405、Foot 30+Shoulder 30 550、Foot Scrub + Foot 60分 550、「Foot Massage + Thai Massage (120 min)」950（通常1,056）。
  - 950 の商品は「Service Include ・Foot Massage ・Thai Massage ・Herbal tea」で、足は明記・頭は未確認・ハーブボールなし。
  - [AI要約]「private or couple rooms available」。
  - — [FunNow Nikko 3 product](https://www.myfunnow.com/en/products/3630785226951); [branch](https://www.myfunnow.com/en/branches/3368949953286)
- **Mata Boutique Massage & Spa (Chula 12)**: 該当するのは「Private Onsen (60 mins) & Thai Massage (60 mins) - Couple Package (Till 5 pm.)」だけで、ハーブボールなし。 — [FunNow Mata](https://www.myfunnow.com/en/products/3653573174257)
- **Lek Massage (BTS Siam)**: ハーブボール 90分 945 を確認（上記）。

### Inferences
- 既知の情報「Nikko 1/2 の120分 945（通常1,050）」は FunNow 上で現在も正しい。ただし「頭を含む」根拠は掲載文にない。予約前に店へ「頭（ヘッド）も含むか」を確認する必要がある。
- 移動時間の目安（推定）:
  - Nikko 1/2: BTS Phaya Thai → Siam が2駅＋自転車距離6分、計約15〜20分。
  - Nikko 4: BTS Ratchathewi → Siam が1駅。
  - Lek Siam 系・Nikko 3 は HONO（Siam Center 2F）へ徒歩数分。
  - Gold Hand (Phra Khanong) と Takrai Hom (On Nut) は BTS でサイアムまで約20〜25分＋徒歩・自転車。
- Bangkok Spa 999 は2人で1,998。チップや追加料金が1つでも付けば2,000を超える。

### Gaps
- FunNow 掲載文から、**どの商品でも「頭」を明記したものは見つからなかった**（予算超過の Nikko「Foot & Neck Shoulder Back…」を除く）。施術内容の詳細は店への問い合わせが必要。
- FunNow のキャンセル・変更ポリシー本文、店舗ごとの正確な営業時間は、静的 HTML から読めなかった。FAQ の「10:00-21:00」はほぼ全店で同じで、テンプレートの可能性がある。
- 部屋タイプ（個室・カップル同室）は、ほとんどの商品で記載なし。

## FunNow：同じ店で2商品を組み合わせ、ハーブボール＋頭＋足（または2要素）を1人999以下にできるか

### Takeaway
ハーブボール＋頭＋足の3要素を2商品で揃え、かつ999以下に収まる組み合わせは**見つからなかった**。2要素なら次の組み合わせがある。
- サイアム: **Lek Foot Massage (Siam Square)「ハーブボール60分 585」＋「Aromatic Foot Massage 60分 405」＝ 990（計120分、2人1,980）**。ハーブボール＋足。ただし後者の商品ページは中身が「Aroma Oil Massage」と書かれており、表記が食い違う。
- Phrom Phong: **Nuch Massage By Lek「ハーブボール60分 585」＋「Head & Shoulder Massage 60分 360」＝ 945**。ハーブボール＋頭。

### Cited Findings
- Lek Foot Massage (Siam Square) の掲載商品は4つ。
  - [PLATFORM]: Aroma Oil Massage 60/90/120（From 765）、Thai Massage with Herbal Compress 60/90/120（From 585、60分 585・通常650）、Thai Massage 60 Mins（405、通常450）、Aromatic Foot Massage 60 Mins（405、通常450）。 — [FunNow branch](https://www.myfunnow.com/en/branches/3368054799316)
- 「Aromatic Foot Massage 60 Mins」（Lek Foot Siam）の商品ページ本文:
  - [PLATFORM] 「Service Include ・Aroma Oil Massage」「Package Detail – Aroma Oil Massage -60 Mins ・FunNow Price: ฿405 ・Original Price: ฿450」「Uses essential oils and scents…」。
  - **タイトル（足）と中身（アロマオイル）が一致しない**。足のマッサージが含まれるかは要確認。
  - — [FunNow product](https://www.myfunnow.com/en/products/3629819108481)
- Lek Massage (Nana) でも同じ組み合わせ（ハーブボール60分 585 ＋ Aromatic Foot Massage 60分 405 ＝ 990）が可能。
  - ただし Nana の「Aromatic Foot Massage」本文は「AROMA OIL MASSAGE - A whole body Swedish-style massage using aroma oil」で、こちらも足とは矛盾する。
  - — [FunNow Lek Nana foot](https://www.myfunnow.com/en/products/3629825779727); [Lek Nana branch](https://www.myfunnow.com/en/branches/3368031481430)
- Nuch Massage By Lek (Sukhumvit 24) の「Head & Shoulder Massage 60 Mins」360。
  - [PLATFORM]「A therapeutic massage to relieve stress, headaches, and tiredness around the eyes, neck, and shoulder areas」。90分 520、120分 640。
  - 同じ店のハーブボール60分 585 と合わせて **945**（2人1,890）。ハーブボール側は「Foot Bath / Massage / Herbal Tea」付き。足のマッサージは未確認。
  - 3商品（ハーブボール60＋ヘッド60＋フット60）は 585＋360＋405＝1,350 で超過。
  - — [FunNow Nuch head](https://www.myfunnow.com/en/products/3626455588512); [Nuch branch](https://www.myfunnow.com/en/branches/3368267673240)
- Lek BTS Siam / Siam Square Soi 6 / National Stadium は、ハーブボール60分 685 ＋ Aromatic Foot 500 ＝ 1,185 で超過。 — [Lek BTS Siam branch](https://www.myfunnow.com/en/branches/3368246744671); [Lek Siam Soi 6 branch](https://www.myfunnow.com/en/branches/3368305239713)
- PitiPata は、フット＋ハーブボール60分 710 に別商品（最安550）を足すと超過。Nikko 1/2/4 は 945 の商品にほかを足すと必ず超過。 — [PitiPata branch](https://www.myfunnow.com/en/branches/3379290947672)

### Inferences
- 2商品を連続で予約し、同じ担当者・同じベッドで続けて受けられるかは FunNow の掲載から読めない（未確認）。2人同時に計4枠が必要になる。
- 「Aromatic Foot Massage」の掲載内容の矛盾から、FunNow の Lek 系商品文はテンプレートの流用と思われる。足の施術かアロマ全身かを、店で確認する価値がある。

### Gaps
- 組み合わせ予約が FunNow で実際にできるか（同じ時間帯の連続枠）は、ログインが必要な予約画面なので確認していない。

## ThaiHand：ハーブボール入りメニュー（ブログ・検索抜粋ベース）

### Takeaway
ThaiHand でサイアム徒歩圏かつ予算内のハーブボールは **Pela Thai Massage (Siam Square Soi 6)「Signature Thai with herbal compress」90分**。ブログ掲載のメニュー価格は **950**（2人1,900）、検索抜粋では ThaiHand 価格 **760（通常950）**、120分は 920（通常1,150・割引依存）。頭・足は掲載文から **未確認**（C）。ThaiHand では (A)(B) にあたるメニューを確認できなかった。

### Cited Findings

**Pela Thai Massage (Siam Square Soi 6)**
- [BLOG] 基本情報: BTS Siam から約140m、10:00–24:00。評価 4.6★（250 ratings、ambience 4.60 / cleanliness 4.64 / staff 4.59）。「App deal: up to 50% off on ThaiHand, varies by time slot」。
- [BLOG] 「Signature Thai with herbal compress ฿750 (60) / ฿950 (90) / ฿1,150 (120)」。そのほか 3 in 1 massage 450/690、Pela Signature Thai 550/750/950、Original foot massage 490/690/850。
- [BLOG] 「you can add a hot herbal compress for ฿200 more」。部屋については「a "Thai Modern" look with private rooms」。
- [BLOG] 口コミ引用: 「The skills of the therapists are good but the bed and towels are a bit oily.」。
- [BLOG] 注意書き: 「the therapist didn't check pressure at the start」（4つ星レビュー2件）。
- — [ThaiHand blog Siam 2026](https://thaihandmassage.com/blogs/en/3-recommended-spas-siam-2026/)
- [検索抜粋] ThaiHand 店舗ページの表示: 「60 Min ฿675 750 / 90 Min ฿760 950 / 120 Min ฿920 1,150」（前の数字が ThaiHand 価格、後ろが通常価格と解釈）。
  - 同じ抜粋の内容説明は「Thai Massage with herbal compress for stretching massage flexing the fascia tendon muscles to loosen by applying pressure on the entire body」。頭・足の明記はない。
  - — [ThaiHand Pela](https://thaihandmassage.com/en/shop/pela-thai-massage-siam-square-soi6)
- [検索抜粋] Pela の「6 in 1 Therapy」（feet, head, back, neck, shoulders, hands）は ThaiHand で 60分 585（通常650）。ハーブボールは含まない。
  - ハーブボール60分 675 と組み合わせると 1,260 で超過。
  - — [ThaiHand Pela](https://thaihandmassage.com/en/shop/pela-thai-massage-siam-square-soi6)

**Lek Massage（Siam）・Lek Foot Massage (Siam Square Soi 6)**
- [BLOG] Lek Massage（Siam、BTS Siam から約140m、10:00–22:30、4.7★/47）: 「The Massage with Herbal compress ฿750 / ฿1,050 / ฿1,300」（60/90/120）。予算内は60分 750 だけ。
  - Thai／Aromatic Foot／head & shoulder は60分 550。割引は最大15%。
  - — [ThaiHand blog Siam 2026](https://thaihandmassage.com/blogs/en/3-recommended-spas-siam-2026/)
- [検索抜粋] Lek Foot Massage (Siam Square Soi 6) の ThaiHand ページに「The Massage with Herbal compress」90 Min の表示。数字は ฿945 / 1,050 と読めるが、抜粋の文字列が崩れていて対応関係は**未確認**。 — [ThaiHand Lek Foot Siam](https://thaihandmassage.com/en/shop/lek-foot-massage-siam-square-soi-6?typeId=5fe3898b793e913157d6eac8)

**ThaiThai Massage BTS Siam Flagship**
- [BLOG] 4.7★/227、10:00–24:00、割引は最大20%。ブログのメニュー表にハーブボール商品はない（3 in 1、Signature 5 in 1、Tiger Balm、Office Syndrome、Thai Aroma、Siamese Aromatherapy Oil の6種）。
- [BLOG] 「The house signature is a 5-in-1 that works head, neck, shoulders, hands and feet」（60分 650／90分 950）。頭・足は明記されているが、ハーブボールは明記されていない。
- ThaiHand 上の ThaiThai Siam のハーブボール商品は**未確認**。
- — [ThaiHand blog Siam 2026](https://thaihandmassage.com/blogs/en/3-recommended-spas-siam-2026/)

**Nature Thai Massage（BTS Asoke／Sukhumvit 24）**
- [BLOG] BTS Asoke 店（Quant Building, Soi 25、BTS Asok から約420〜430m、4.8★/34、10:00–24:00、割引は最大50%）。
  - 「Bangkok Experience Massage (Thai massage + hot herbal compress) 60 min ฿790」→ 予算内だが60分。
  - 「[Limited Deal] Traditional Thai Massage + Herbal Compress 120 min ฿1,490」（「up to 40% on a limited Thai massage + herbal compress deal」）。40%割引が付けば約894になるが、時間帯次第で**未確認**。
  - 「5-in-1 Therapy (head, neck, shoulders, hands, feet) ฿690 / 90 min ฿890」。
  - 「private rooms, a changing room」。
- [BLOG] Sukhumvit 24 店も同じメニュー・同じ価格。別ブログでは Bangkok Experience が「฿790 / ฿1,180」（60/90）。
- — [ThaiHand blog Asok](https://thaihandmassage.com/blogs/en/massage-near-asok-station/); [ThaiHand blog late-night Sukhumvit](https://thaihandmassage.com/blogs/en/late-night-massage-bangkok-sukhumvit/); [ThaiHand blog one day Sukhumvit](https://thaihandmassage.com/blogs/en/one-day-sukhumvit-itinerary-asok-phrom-phong-thonglor/)

**その他（Asok・Sukhumvit 方面）**
- [BLOG] Lek Massage Asoke（4.6★/71、割引は最大15%）: 「Herbal compress massage 60 min ฿750」。 — [ThaiHand blog Asok](https://thaihandmassage.com/blogs/en/massage-near-asok-station/)
- [BLOG] Oasis Spa Sukhumvit 31: 「Thai Herbal Hot Compress 60 min ฿1,413」→ 超過 (D)。 — [ThaiHand blog late-night](https://thaihandmassage.com/blogs/en/late-night-massage-bangkok-sukhumvit/)
- [検索抜粋] Golden Massage (Sommerset Hotel): 「Thai massage with herbal ball hot compresses」90分 ฿900。所在地・最寄り駅・内容は**未確認**。 — [ThaiHand Golden Massage](https://thaihandmassage.com/en/shop/golden-massage-1)

**相場（ThaiHand 価格記事）**
- [BLOG] バンコク317店の掲載価格（2026-10-27時点）で、ハーブボールの中央値は 60分 ฿750 / 90分 ฿1,050 / 120分 ฿1,350。「Thai herbal compress … Most shops charge ฿720 – ฿1,000」（60分）。「Prices are partner-listed menu prices before app discounts」「Most Bangkok massage prices don't include a tip」。 — [ThaiHand blog prices](https://thaihandmassage.com/blogs/en/how-much-is-a-massage-in-bangkok/)

### Inferences
- 相場（90分中央値 1,050、120分中央値 1,350）から見て、ハーブボール90〜120分を999以下で受けるには、割引のある予約サイト経由か、相場より安い店（Lek 系、Pela、郊外店）を選ぶ必要がある。
- Pela 90分 950（ブログ記載のメニュー価格）は、割引がなくても上限内。2人1,900（チップ別）。

### Gaps
- ThaiHand の現在の割引価格・在庫・新規ユーザー限定の有無・バウチャー有効期限・部屋タイプは、JavaScript 描画のため取得できず **未確認**。
- ThaiHand の Nature Thai Massage Siam Soi 5 / Soi 6、ThaiThai Siam、Health Land、Perception などのハーブボール商品の有無・価格は **未確認**。
- ThaiHand ブログの価格は10月下旬時点。12月14日時点で変わっている可能性がある。

## 分類サマリー表（1人価格、2人合計。≤999 の判定は表示価格のみ、チップ別）

### Takeaway
(A) 該当はゼロ。サイアムに最も近い有力候補は次の3つ。
- **Nikko 1/2/4 の120分 945**（ハーブボール＋足、頭は未確認。Phaya Thai／Ratchathewi）
- **Lek Siam 系 90分 855〜945**（ハーブボール）
- **ThaiHand の Pela 90分 950（または760）**（ハーブボール）

### Cited Findings
| 分類 | 予約サイト / 店（最寄り） | メニュー | 分 | 1人 | 2人 | 頭 | 足 | 出典 |
|---|---|---|---|---|---|---|---|---|
| B | FunNow / Nikko 1 (BTS Phaya Thai) | Foot & Traditional Thai Massage with Herbal Compress | 120 | 945（通常1,050） | 1,890 | 未確認 | 有（名称）＋足湯 | [link](https://www.myfunnow.com/en/products/3276409787419) |
| B | FunNow / Nikko 2 (BTS Phaya Thai) | 同上 | 120 | 945（1,050） | 1,890 | 未確認 | 有 | [link](https://www.myfunnow.com/en/products/3276489691440) |
| B | FunNow / Nikko 4 (BTS Ratchathewi) | 同上 | 120 | 945（1,050） | 1,890 | 未確認 | 有 | [link](https://www.myfunnow.com/en/products/3668954470750) |
| B | FunNow / PitiPata (BTS Phloen Chit) | Foot Massage + Hot compressed herbal ball | 60 | 710（950） | 1,420 | 未確認 | 有 | [link](https://www.myfunnow.com/en/products/3662236339816) |
| B | FunNow / 8 Elements (BTS Phrom Phong) | Thai Herbal Compress | 90 | 968（998） | 1,936 | 未確認 | 5分のみ明記 | [link](https://www.myfunnow.com/en/products/3202315411980) |
| C | FunNow / Lek Foot Massage Siam Square (BTS Siam) | Thai Massage with Herbal Compress | 90 | 855（950） | 1,710 | 未確認 | 足湯のみ | [link](https://www.myfunnow.com/en/products/3625119261418) |
| C | FunNow / Lek BTS Siam, Lek Siam Soi 6, Lek House National Stadium | Thai Massage with Hot Herbal Compress | 90 | 945（1,050） | 1,890 | 未確認 | 未確認 | [link](https://www.myfunnow.com/en/products/3626315351353) |
| C | FunNow / Bangkok Spa Siam (BTS National Stadium) | Thai Compress Massage | 90 | 999（通常は未確認） | 1,998 | 未確認 | 足湯のみ | [link](https://www.myfunnow.com/en/products/3662996604386) |
| C | FunNow / Gold Hand (Sukhumvit 71/80) | Herbal Compress Massage | 90 | 750（950） | 1,500 | 未確認 | 未確認 | [link](https://www.myfunnow.com/en/products/3248593433441) |
| C | FunNow / Takrai Hom 4 (BTS On Nut) | Herbal Ball Massage | 120 | 800 | 1,600 | 未確認 | 足湯のみ | [link](https://www.myfunnow.com/en/products/3209706601880) |
| C | ThaiHand / Pela Siam Soi 6 (BTS Siam) | Signature Thai with herbal compress | 90 | 950（ブログ記載の価格）／760（検索抜粋の割引価格） | 1,900／1,520 | 未確認 | 未確認 | [blog](https://thaihandmassage.com/blogs/en/3-recommended-spas-siam-2026/) |
| C（割引時のみ） | ThaiHand / Pela | 同上 | 120 | 920（通常1,150） | 1,840 | 未確認 | 未確認 | [shop](https://thaihandmassage.com/en/shop/pela-thai-massage-siam-square-soi6) |
| 組合せ | FunNow / Lek Foot Siam | ハーブボール60分＋Aromatic Foot 60分 | 120 | 990 | 1,980 | 未確認 | 名称上は有（中身はアロマと表記） | [branch](https://www.myfunnow.com/en/branches/3368054799316) |
| 組合せ | FunNow / Nuch by Lek (BTS Phrom Phong) | ハーブボール60分＋Head & Shoulder 60分 | 120 | 945 | 1,890 | 有 | 足湯のみ | [branch](https://www.myfunnow.com/en/branches/3368267673240) |
| D | FunNow / Nikko 1/2/4 | Foot & Neck Shoulder Back Massage with Balm & Herbal Compress | 120 | 1,125（1,250）超過 | 2,250 | 本文に「head」 | 有 | [link](https://www.myfunnow.com/en/products/3276413062106) |

### Inferences
- 頭・足・ハーブボールを全部欲しい場合の候補は次のとおり。
  - ① Nikko の120分 945 を予約し、施術の中で頭を入れてもらえるか店に確認する。
  - ② Nikko の「Foot & Neck Shoulder Back…」（本文に head 記載）を受け入れる。ただし1人1,125で予算超過なので、予算の緩和が必要になる。

### Gaps
- どの候補も、頭が含まれるかは店への確認が必要。予約サイトの掲載文だけでは確定できない。
