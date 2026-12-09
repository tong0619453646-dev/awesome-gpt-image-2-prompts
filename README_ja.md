<div align="center">

<a href="https://apiko.app/ja/gpt-image-2-prompts?utm_source=github&utm_medium=banner&utm_campaign=awesome-gpt-image-2-prompts"><img src="assets/banner.jpg" alt="Awesome GPT Image 2 プロンプト集" width="100%"></a>

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey)](LICENSE)
[![Prompts](https://img.shields.io/badge/Prompts-1036_cases-111111)](README_ja.md#menu)
[![Try GPT Image 2 on APIKO](https://img.shields.io/badge/Try_GPT_Image_2-on_APIKO-4F46E5)](https://apiko.app/ja/models/gpt-image-2?utm_source=github&utm_medium=badge&utm_campaign=awesome-gpt-image-2-prompts&utm_content=model_try)
[![GPT Image 2 API docs](https://img.shields.io/badge/GPT_Image_2-API_docs-111111)](https://apiko.app/ja/docs/api-manual/image-series/gpt-image-2/gpt-image-2-image-generation?utm_source=github&utm_medium=badge&utm_campaign=awesome-gpt-image-2-prompts&utm_content=docs)

[![🇺🇸 English](https://img.shields.io/badge/%F0%9F%87%BA%F0%9F%87%B8_English-Default-4F46E5)](README.md)
[![🇨🇳 简体中文](https://img.shields.io/badge/%F0%9F%87%A8%F0%9F%87%B3_%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-%E6%9F%A5%E7%9C%8B-4F46E5)](README_zh-CN.md)
[![🇹🇼 繁體中文](https://img.shields.io/badge/%F0%9F%87%B9%F0%9F%87%BC_%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-%E6%9F%A5%E7%9C%8B-4F46E5)](README_zh-TW.md)
[![🇰🇷 한국어](https://img.shields.io/badge/%F0%9F%87%B0%F0%9F%87%B7_%ED%95%9C%EA%B5%AD%EC%96%B4-%EB%B3%B4%EA%B8%B0-4F46E5)](README_ko.md)
[![🇯🇵 日本語](https://img.shields.io/badge/%F0%9F%87%AF%F0%9F%87%B5_%E6%97%A5%E6%9C%AC%E8%AA%9E-Current-111111)](README_ja.md)

</div>

# Awesome GPT Image 2 プロンプト集

<a id="introduction"></a>
## 🌟 はじめに

**GPT Image 2 のプロンプト集。そのままコピーできる無料プロンプト1036件を生成画像付きで掲載。広告、キャラクター、EC、ポートレート、ポスター、UI まで揃えています。**

そのままコピーできる GPT Image 2 のプロンプトを、生成された画像と一緒に7つのカテゴリに分けています。コピーするか、モデルページに送って使えます。

オンラインでの検索・絞り込み： [apiko.app/gpt-image-2-prompts](https://apiko.app/ja/gpt-image-2-prompts?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-image-2-prompts&utm_content=intro).

> [!NOTE]
> プロンプトは作成者が投稿した原文のまま掲載しているため、多くは英語です。タイトルと解説は私たちが執筆しました。すべての事例に作成者と元の投稿へのリンクを記載しています。

<a id="quick-start"></a>
## 🚀 クイックスタート

**ブラウザで使う：** 各事例の **APIKO で実行** リンクから [apiko.app](https://apiko.app/ja/gpt-image-2-prompts?utm_source=github&utm_medium=quickstart&utm_campaign=awesome-gpt-image-2-prompts&utm_content=browser) の該当ページを開き、**使う** を押すと GPT Image 2 プレイグラウンドにプロンプトが入力されます。

**API で使う：** [APIKO API キー](https://apiko.app/ja/dashboard/apikeys?utm_source=github&utm_medium=quickstart&utm_campaign=awesome-gpt-image-2-prompts&utm_content=api_key) を作成し、非同期タスクを作成して画像が完成するまでステータスをポーリングします。

```bash
export APIKO_API_KEY="your_key_here"

TASK_ID=$(curl -s https://api.apiko.app/v1/images/generations \
  -H "Authorization: Bearer $APIKO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "model": "gpt-image-2",
  "prompt": "A minimalist poster of a paper boat on a calm lake at sunrise, the title \"Morning\" in bold serif type.",
  "size": "16:9",
  "resolution": "1k",
  "quality": "medium",
  "async": true
}' | python3 -c 'import json,sys; print(json.load(sys.stdin)["id"])')

# When status is "completed", the image is at data[0].url (kept for 24 hours).
while :; do
  TASK=$(curl -s https://api.apiko.app/v1/tasks/$TASK_ID \
    -H "Authorization: Bearer $APIKO_API_KEY")
  printf '%s\n' "$TASK"
  printf '%s' "$TASK" | grep -qE '"status": *"(completed|failed)"|"error": *\{' && break
  sleep 5
done
```

エンドポイント: `POST https://api.apiko.app/v1/images/generations` (タスク作成) · `GET https://api.apiko.app/v1/tasks/{id}` (ステータスと結果を取得)

<a id="how-to-write"></a>
## ✍️ GPT Image 2 プロンプトの書き方

下のカードに繰り返し出てくる4つの型です。

- **レイアウトから書く** · `形式 + レイアウト + 被写体 + 正確な文言` — まず画像が何か（2x2 のバナーグリッド、9コマの絵コンテ、ポスター）と、どう分割するかを書きます。次に各パネルの被写体と入れる文言を挙げます。layout や text_labels などのフィールドを持つ JSON で書かれたプロンプトもあります。
- **カメラと光** · `ショット + レンズや光 + 素材 + 雰囲気` — 写真のプロンプトはショットサイズ、レンズやフィルムのルック（35mm フラッシュ、窓明かり、逆光）、表面の仕上げを指定し、最後に雰囲気を1行で書きます。「美しい」と書くより、具体的なルックを名指しするほうがモデルに伝わります。
- **参照・維持・変更** · `参照 + 維持するもの + 変えるもの` — 写真をアップロードしたら、維持するもの（顔、衣装、商品の形）と変えるもの（スタイル、背景、文字）を書きます。参照写真に頼るカードは、プロンプト内でそのことを明記しています。
- **テンプレートの差し込み枠** · `固定のプロンプト + {slots}（差し込み枠）` — 使い回せるプロンプトは {argument name="brand" default="…"} のように波括弧で変数を残しています。default を自分のブランド、都市、商品に置き換え、ほかはそのままにしてください。

**GPT Image 2 のプロンプト例からわかること**

- **文言は引用符で囲む。** 画像に入れる文字は引用符で囲み、多くの場合は位置（「左上：…」）も添えます。ポスターや広告のカードは1行ずつそうしています。
- **パネル数を書く。** グリッドや絵コンテでは、4、9、16 など必要なマスの数を書き、1つずつ順に描写します。
- **比率の行は文脈として扱う。** 多くのプロンプトは「Aspect Ratio: 9:16」のような行で始まります。APIKO では出力の比率は size パラメーターで決まるので、size でも比率を指定してください。
- **最後に避けたいことを書く。** よくある締めくくりは、透かしなし、ぼかしなし、崩れた顔なし、プラスチックのような肌なしといった短い除外リストです。
- **長いプロンプトは普通です。** 1,000文字を超えるカードが多く、1,500文字を超えるものもあります。API は最大8,000文字まで受け付けます。

<a id="menu"></a>
## 📑 目次

- [⭐ おすすめ](#featured) (6)
- [📣 広告](prompts/ad-creative_ja.md) (99) — 見出し、キャッチコピー、価格の文言までプロンプトに書いた、キャンペーンポスター、商品広告、ブランドボードです。
- [🧩 キャラクター](prompts/character_ja.md) (44) — ポーズやコマが変わっても1つのデザインを保つ、設定画、ゲームのキーアート、アニメカードです。
- [🛍️ EC](prompts/ecommerce_ja.md) (39) — 商品ページ向けのメイン画像、スタジオ写真、商品の詳細を伝えるインフォグラフィックと、同じ商品の広告用絵コンテです。
- [📷 ポートレート](prompts/portrait_ja.md) (283) — エディトリアル写真、自撮り、フィルム風、アイドルのグリッド、アニメアバター。多くはカメラやライティングを指定しています。
- [🪧 ポスター](prompts/poster_ja.md) (365) — 旅行、映画、料理、星座のポスター、インフォグラフィック、コラージュなど、レイアウトと文字がデザインの要になるものです。
- [🖥️ UI](prompts/ui_ja.md) (127) — ラベル付きのパネルで構成したインターフェース画面、ブランドボード、絵コンテ、情報グラフィックです。
- [🆚 比較](prompts/comparison_ja.md) (79) — プロンプトの比較テストや細部のショーケースに加え、絵コンテシートやスクリーンショットの模写も集めています。
- [❓ よくある質問](#faq)
- [🔗 関連リンク](#related)

<a id="featured"></a>
## ⭐ おすすめ

<a id="ad-creative-08"></a>
### 8. 高級クロノグラフ腕時計の広告

作成者 [@AlwaveNazca](https://x.com/AlwaveNazca) · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/gpt-image-2-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-gpt-image-2-prompts&utm_content=ad-creative-08#ad-creative-08)** · [元の投稿](https://x.com/AlwaveNazca/status/2048147643809865950)

<a href="https://apiko.app/ja/gpt-image-2-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-gpt-image-2-prompts&utm_content=ad-creative-08#ad-creative-08"><img src="https://media.apiko.app/prompts/gpt-image-2-prompts/ad-creative-08.webp" width="480" alt="高級クロノグラフ腕時計の広告 – GPT Image 2"></a>

**プロンプト:**

```text
A dramatic luxury product advertising image for a motorsport-inspired chronograph wristwatch in a dark studio. Center-left foreground, show a single stainless steel chronograph watch standing upright at a slight three-quarter angle, with a black dial, two red-accent subdials, slim silver hour markers, a tachymeter bezel, and visible crown and pushers on the right side. The watch has a black leather strap with bold red stitching along both edges and a sporty premium finish. To the right of the watch, place one black square presentation box slightly behind it, textured like leather, with red stitching around the lid and a silver embossed eye-shaped logo above the text “NESS STUDIO” and smaller red text “TRACK SURFACE.” At the top center of the composition, add the same silver eye logo with the words “NESS STUDIO” and smaller “BY NICOLAS.” Across the background, place one oversized blurred word, {argument name="headline text" default="PRECISION"}, in large gray capital letters spanning nearly the full width. The scene is set against a deep black background with cinematic red and white horizontal light streaks crossing behind the products from left to right, suggesting speed and racetrack energy. Use a glossy wet ground plane with reflective texture, catching red highlights and mirrorlike reflections beneath the watch and box. At the bottom center, add the text “CHRONOGRAPH SERIES” in clean white spaced capitals with thin red horizontal lines extending on both sides, and below it smaller red capitals reading {argument name="tagline text" default="ALSACE MADE"}. Color palette: black, charcoal gray, silver steel, vivid racing red, and a touch of white. Lighting should be high-contrast and premium, with crisp specular highlights on the metal case, subtle soft fill on the box, and moody shadows. Overall style: ultra-polished commercial product photography, luxury watch campaign, sharp focus on the products, sleek branding, high-end automotive aesthetic.
```

<a id="ad-creative-14"></a>
### 14. 高級感のあるドバイのミニチュア都市模型

作成者 [@silentempiredev](https://x.com/silentempiredev) · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/gpt-image-2-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-gpt-image-2-prompts&utm_content=ad-creative-14#ad-creative-14)** · [元の投稿](https://x.com/silentempiredev/status/2048086378383384773)

<a href="https://apiko.app/ja/gpt-image-2-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-gpt-image-2-prompts&utm_content=ad-creative-14#ad-creative-14"><img src="https://media.apiko.app/prompts/gpt-image-2-prompts/ad-creative-14.webp" width="480" alt="高級感のあるドバイのミニチュア都市模型 – GPT Image 2"></a>

**プロンプト:**

```text
A hyper-detailed cinematic isometric miniature city model of {argument name="landmark tower" default="Burj Khalifa"} rising dramatically from the center of a square architectural master-plan board, presented like a luxury urban planning maquette on a black background. The composition shows one dominant ultra-tall silver skyscraper in the exact center, surrounded by a dense ring of modern high-rise towers, illuminated roads, bridges, and glowing warm city lights. Curving turquoise-blue water features and artificial lakes wrap around the central district in multiple connected pools and canals, with one large circular fountain-like feature near the tower base and several small island shapes visible in the water. In the lower right quadrant, include a large low-rise complex with rounded geometric roofs and subtle green-lit sections, connected by multilane roads and looping interchanges. The entire city sits on one square beige map board engraved with faint street grids and planning lines, with the board edges clearly visible and slightly raised. Viewpoint is a high three-quarter isometric angle, centered and symmetrical, with the tower extending far upward into negative space. Lighting is dramatic and luxurious: warm golden edge lights on buildings and roads, cool reflections in the water, crisp metallic highlights on the central tower, and a deep black void surrounding the model. Style should feel like a photorealistic architectural visualization mixed with a premium collectible scale model, extremely intricate, sharp, polished, and elegant.
```

<a id="poster-95"></a>
### 551. 2つの世紀をまたぐニューヨークのシネマティックポスター

作成者 [@Shinning1010](https://x.com/Shinning1010) · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/gpt-image-2-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-gpt-image-2-prompts&utm_content=poster-95#poster-95)** · [元の投稿](https://x.com/Shinning1010/status/2049460661109879022)

<a href="https://apiko.app/ja/gpt-image-2-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-gpt-image-2-prompts&utm_content=poster-95#poster-95"><img src="https://media.apiko.app/prompts/gpt-image-2-prompts/poster-95.webp" width="320" alt="2つの世紀をまたぐニューヨークのシネマティックポスター – GPT Image 2"></a>

**プロンプト:**

```text
Create a cinematic 3:4 vertical poster of New York City that feels truly epic and unconventional, showing the passage from the 20th century to the 21st century in one seamless image. Place a lone figure at the center of the composition, standing in the middle of the street and looking forward as if witnessing New York across time. The left side should depict 20th-century New York with warm sepia atmosphere, vintage taxis, old newsstands, retro lamps, and landmarks like the Chrysler Building and Empire State Building. The right side should depict 21st-century New York with glass skyscrapers, One World Trade Center, digital billboards, and modern urban energy. Make the transition natural rather than split-screen, with coherent perspective, wet reflective pavement, realistic textures, atmospheric depth, and no text.
```

<a id="poster-176"></a>
### 629. 古代文明のミニチュアジオラマ

作成者 [@Naiknelofar788](https://x.com/Naiknelofar788) · 2:3 · **[▶ APIKO で実行](https://apiko.app/ja/gpt-image-2-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-gpt-image-2-prompts&utm_content=poster-176#poster-176)** · [元の投稿](https://x.com/Naiknelofar788/status/2054221110372405534)

<a href="https://apiko.app/ja/gpt-image-2-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-gpt-image-2-prompts&utm_content=poster-176#poster-176"><img src="https://media.apiko.app/prompts/gpt-image-2-prompts/poster-176.webp" width="320" alt="古代文明のミニチュアジオラマ – GPT Image 2"></a>

**プロンプト:**

```text
A highly detailed miniature diorama of an ancient civilization under construction, displayed directly on top of large rolled-out architectural blueprints spread across a realistic wooden drafting table. The scene features iconic historical architecture from [CIVILIZATION OR LOCATION], including partially completed monuments, temples, towers, walls, palaces, streets, or ceremonial structures at different stages of construction. Tiny craftsmen, builders, engineers, and workers interact naturally throughout the scene using historically accurate tools, scaffolding, ramps, cranes, carts, stone blocks, timber frameworks, and construction platforms.
The miniature terrain blends seamlessly into the printed engineering drawings beneath, combining realistic sand, stone, earth, marble, vegetation, or desert textures with visible architectural floor plans, elevation sketches, measurements, annotations, and cross-sections. Surrounding the workspace are drafting instruments, compasses, rolled parchment plans, books, rulers, brass weights, candles, maps, carving tools, and historical reference materials that enhance the workshop atmosphere.
Soft cinematic lighting with warm natural sunlight from a nearby window, shallow depth of field, ultra realistic textures, handcrafted museum-quality scale model aesthetic, intricate miniature detailing, photoreal materials, atmospheric realism, editorial architectural photography style, clean composition, immersive world-building, vertical composition, extremely high detail, realistic shadows, authentic historical mood.
```

<a id="ui-73"></a>
### 888. 博物館の展示物の分解組立図

作成者 [@Gdgtify](https://x.com/Gdgtify) · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/gpt-image-2-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-gpt-image-2-prompts&utm_content=ui-73#ui-73)** · [元の投稿](https://x.com/Gdgtify/status/2052498708521259162)

<a href="https://apiko.app/ja/gpt-image-2-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-gpt-image-2-prompts&utm_content=ui-73#ui-73"><img src="https://media.apiko.app/prompts/gpt-image-2-prompts/ui-73.webp" width="480" alt="博物館の展示物の分解組立図 – GPT Image 2"></a>

**プロンプト:**

```text
16:9 2x2 grid, do this for cybertruck, reaper drone, james webb telescope, and another complex machine: do this for cybertruck: { "exhibit_type": "physical exploded assembly", "subject": "$complex_invention", // e.g., "an enigma machine", "a mechanical chronometer" "physical_constraints": { "state": "the machine is pulled apart into its 50 primary components along a horizontal axis.", "support_system": "no magical floating. every single floating gear and casing is physically held in the air by taut, thin, steel suspension wires and heavy brass museum clamps.", "background": "a flat, neutral-grey museum wall." }, "lighting_and_shadows": { "setup": "hard spotlighting from the top left.", "shadow_effect": "critical: the floating, separated components and their suspension wires must cast a highly complex, overlapping, beautiful shadow pattern directly onto the grey wall behind them." } }
```

<a id="character-16"></a>
### 114. デフォルメした 3D スケーターキャラクター

作成者 [@iamaiistudio](https://x.com/iamaiistudio) · 4:5 · **[▶ APIKO で実行](https://apiko.app/ja/gpt-image-2-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-gpt-image-2-prompts&utm_content=character-16#character-16)** · [元の投稿](https://x.com/iamaiistudio/status/2062038112398954712)

<a href="https://apiko.app/ja/gpt-image-2-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-gpt-image-2-prompts&utm_content=character-16#character-16"><img src="https://media.apiko.app/prompts/gpt-image-2-prompts/character-16.webp" width="320" alt="デフォルメした 3D スケーターキャラクター – GPT Image 2"></a>

**プロンプト:**

```text
Design a stylized 3D cartoon skater character with a premium animated-film look, mixing Pixar-like polish, Spider-Verse energy, and indie street-art attitude.

Character details:
- exaggerated proportions with long, skinny limbs
- oversized hoodie in customizable pink
- baggy ripped denim jeans
- chunky sneakers
- expressive tired-but-confident face
- messy stylized hair
- large headphones
- backpack covered with pins and patches
- standing naturally on a skateboard

Visual style:
Clean cinematic 3D render with soft global illumination, subtle chromatic aberration, ultra-detailed textures, smooth shading, playful but believable anatomy, high-end character design, stylized streetwear fashion, and urban youth energy.

Pose:
Slightly slouched posture, one hand relaxed, cool bored expression, looking sideways.

Background:
Minimal clean studio background with soft shadows and a centered composition.

Extra details:
Add stickers, embroidered patches, smiley pins, doodles, skate-culture details, early-2000s urban energy, cinematic render quality, and a polished animation-studio finish.

Aspect ratio: 4:5 vertical.
```

- **[📣 「広告」の全 99 件を見る](prompts/ad-creative_ja.md)**
- **[🧩 「キャラクター」の全 44 件を見る](prompts/character_ja.md)**
- **[🛍️ 「EC」の全 39 件を見る](prompts/ecommerce_ja.md)**
- **[📷 「ポートレート」の全 283 件を見る](prompts/portrait_ja.md)**
- **[🪧 「ポスター」の全 365 件を見る](prompts/poster_ja.md)**
- **[🖥️ 「UI」の全 127 件を見る](prompts/ui_ja.md)**
- **[🆚 「比較」の全 79 件を見る](prompts/comparison_ja.md)**

<a id="faq"></a>
## ❓ よくある質問

<details>
<summary><b>これらの GPT Image 2 プロンプトは無料で使えますか？画像の権利は誰にありますか？</b></summary>

コレクションはパブリックドメイン（CC0）で提供されているため、プロンプトはコピー・編集・実行できます。作例の画像の権利は各カードに記載した制作者にあります。自分で生成した画像については、プロンプトに入れたブランド、ロゴ、人物の肖像を使ってよいか確認してください。

</details>

<details>
<summary><b>GPT Image のプロンプトは何語で書けばよいですか？</b></summary>

ここのプロンプトは制作者の原文のまま掲載しており、ほとんどが英語で一部が中国語です。翻訳はしていません。GPT Image 2 は英語と中国語に対応しているので、書きやすいほうを使ってください。

</details>

<details>
<summary><b>API で GPT Image 2 のプロンプトを実行するには？</b></summary>

POST /v1/images/generations に、モデル gpt-image-2、プロンプト、16:9 などの size、1k・2k・4k の resolution、"async": true を付けて送り、GET /v1/tasks/{id} をポーリングします。全パラメーターは API ドキュメントに記載しています。

</details>

<details>
<summary><b>GPT Image 2 はどのアスペクト比とサイズに対応していますか？</b></summary>

比率は 1:1、16:9、9:16、3:2、2:3、4:3、3:4、5:4、4:5、21:9 で、解像度は 1k、2k、4k です。比率と段階ごとに固定のピクセルサイズが返り、そのサイズを WIDTHxHEIGHT 形式で指定することもできます。auto は使えません。

</details>

<details>
<summary><b>参照写真が必要なカードを GPT Image 2 で使うには？</b></summary>

画像を POST /v1/uploads/images にアップロードし、返ってきた公開 HTTPS URL を images に入れて POST /v1/images/edits に送ります。GPT Image 2 は0〜16枚の参照画像を受け付けますが、参照を使うと出力サイズがリクエストどおりになる保証はありません。

</details>

<details>
<summary><b>GPT Image 2 の結果がカードと違って見えるのはなぜですか？</b></summary>

画像モデルは決定的ではないため、同じプロンプトでも実行ごとに結果が変わります。制作者が別のツール、設定、参照画像を使っている場合もあります。

</details>

<details>
<summary><b>ChatGPT 向けに書かれた GPT Image 2 のプロンプトは API でも使えますか？</b></summary>

プレーンテキストなので、そのまま貼り付けて使えます。ChatGPT の中で実行したと書いている制作者もおり、設定が異なるため、同一ではなく近い結果になると考えてください。

</details>

<details>
<summary><b>ポスター、EC、キャラクター向けの GPT Image 2 プロンプトはありますか？</b></summary>

はい。ポスター、EC、キャラクター、広告にはそれぞれ専用のセクションがあり、上のカテゴリ名から直接移動できます。比較セクションには、わずかな言い回しの違いで結果がどう変わるかを示すプロンプトテストを集めています。

</details>

<details>
<summary><b>GPT Image 2 のポスターで文字を正しく出すには？</b></summary>

文言をすべて引用符で囲み、配置を書き、1行を短くします。文字が小さいときは大きな解像度を指定してください。段階が上がるほど文字に使えるピクセルが増えます。

</details>


<a id="related"></a>
## 🔗 関連リンク

- [GPT Image 2 プロンプト集 · apiko.app](https://apiko.app/ja/gpt-image-2-prompts?utm_source=github&utm_medium=related&utm_campaign=awesome-gpt-image-2-prompts)
- [GPT Image 2 を実行](https://apiko.app/ja/models/gpt-image-2?utm_source=github&utm_medium=related&utm_campaign=awesome-gpt-image-2-prompts)
- [GPT Image 2 API ドキュメント](https://apiko.app/ja/docs/api-manual/image-series/gpt-image-2/gpt-image-2-image-generation?utm_source=github&utm_medium=related&utm_campaign=awesome-gpt-image-2-prompts)
- [GPT Image 2.5 Flare](https://apiko.app/ja/models/gpt-image-2.5-flare?utm_source=github&utm_medium=related&utm_campaign=awesome-gpt-image-2-prompts)
- [GPT Image 2.5 プロンプト集](https://apiko.app/ja/gpt-image-2-5-prompts?utm_source=github&utm_medium=related&utm_campaign=awesome-gpt-image-2-prompts)
- [AI 画像生成](https://apiko.app/ja/image-generator?utm_source=github&utm_medium=related&utm_campaign=awesome-gpt-image-2-prompts)
- [APIKO API コード例](https://github.com/tong0619453646-dev/apiko-ai-api-examples)

**その他のプロンプト集**

- [Awesome Seedance 2.5 Prompts](https://github.com/tong0619453646-dev/awesome-seedance-2.5-prompts/blob/main/README_ja.md)
- [Awesome Seedance 2.0 Prompts](https://github.com/tong0619453646-dev/awesome-seedance-2.0-prompts/blob/main/README_ja.md)
- [Awesome Kling 4.0 Prompts](https://github.com/tong0619453646-dev/awesome-kling-4.0-prompts/blob/main/README_ja.md)
- [Awesome GPT Image 2.6 Prompts](https://github.com/tong0619453646-dev/awesome-gpt-image-2.6-prompts/blob/main/README_ja.md)
- [Awesome Nano Banana 2.1 Prompts](https://github.com/tong0619453646-dev/awesome-nano-banana-2.1-prompts/blob/main/README_ja.md)
- [Awesome GPT Image 2.5 Prompts](https://github.com/tong0619453646-dev/awesome-gpt-image-2.5-prompts/blob/main/README_ja.md)
- [Awesome Claude Opus 5.5 Video Prompts](https://github.com/tong0619453646-dev/awesome-claude-opus-5.5-video-prompts/blob/main/README_ja.md)
- [Awesome Claude Fable 5.2 Video Prompts](https://github.com/tong0619453646-dev/awesome-claude-fable-5.2-video-prompts/blob/main/README_ja.md)
- [Awesome Seedream 5.5 Prompts](https://github.com/tong0619453646-dev/awesome-seedream-5.5-prompts/blob/main/README_ja.md)
- [Awesome Wan 3.0 Prompts](https://github.com/tong0619453646-dev/awesome-wan-3.0-prompts/blob/main/README_ja.md)

<a id="license"></a>
## 📄 ライセンスと出典

プロンプトと画像の権利は、各カードに記載した制作者に帰属します。各カードから元の投稿へ移動できます。コレクション自体はパブリックドメイン（CC0）で提供されています。 タイトル・解説・翻訳およびビルドスクリプトは [CC BY 4.0](LICENSE) で公開しています。

この一覧が役に立ったら、⭐ を付けてもらえると他の人にも届きやすくなります。
