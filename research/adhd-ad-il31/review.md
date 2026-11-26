# 発達障害（ADHD・ASD）× アトピー性皮膚炎 × IL-31 文献レビュー

- 作成日: 2026-11-26（敵対的レビューを反映した改訂版）
- 検索データベース: PubMed（NCBI E-utilities で検索・抄録取得）。DOIは Crossref で実在を確認。
- 対象: ADHD・自閉スペクトラム症（ASD）などの神経発達症、アトピー性皮膚炎（AD）、インターロイキン31（IL-31）／IL-31受容体A（IL-31RA）のうち、2つ以上が関係する論文
- 注意: 記述は**PubMedに掲載された抄録**に基づいています。本文は確認していません。抄録がない文献は「書誌情報のみ」と明記しています。医療上の判断に使う場合は原著を確認してください。

---

## 1. 要点（結論）

1. **IL-31とADHDを直接結びつけた原著論文は、PubMedの抄録レベルでは見つかりませんでした。**
   - PubMedで `IL-31 AND ADHD` と検索すると2件ヒットしますが、どちらも直接の研究ではありません。1件はADの系統的レビューを集めた総説、もう1件は結節性痒疹の症例報告です。
   - ADHD患者のサイトカインを測った研究[^chang2022]はありますが、測定項目にIL-31は含まれていません。
   - ただし、マルチプレックス測定の結果が本文にしか載っていない論文は、この検索では拾えません。

2. **ADとADHDの関連は、疫学研究で繰り返し確認されています。**
   - メタ解析では、AD患者がADHDを持つオッズ比（OR）は **1.28〜1.56** でした[^schmitt2013][^schans2017][^xie2019][^cheng2024][^wang2025][^wang2026]。
   - 逆方向（ADHD児にADが多い）の関連も報告されています[^miyazaki2017][^wang2025]。
   - ただし、すべて観察研究です。異質性と検出バイアスがあります。

3. **睡眠障害とADの重症度がある群ほど、関連が強くなります。**
   - 睡眠障害がある群では関連がより強くなる、という効果修飾が報告されています[^romanos2010][^strom2016]。
   - 横断研究で、睡眠を介した媒介と矛盾しない結果も出ています[^camfferman2010]。
   - 一方で反証もあります。睡眠に大きな影響が出ている思春期ADでも、客観的な注意検査は正常でした[^paller2024]。また、かゆみや睡眠の自己評価はADHD症状と関連しませんでした[^schmitt2018]。

4. **IL-31は、ADと「かゆみ・睡眠」を結ぶ候補分子です。ただし、ヒトでの根拠は限られています。**
   - IL-31は主にTh2細胞が作り、知覚神経のIL-31RAを介してかゆみを起こします[^dillon2004][^cevikbas2014]。
   - 小児AD（外因性60人）では、血清IL-31が重症度・不眠と相関しました。一方、かゆみの強さとは相関しませんでした[^raap2012]。
   - 抗IL-31RA抗体ネモリズマブは、睡眠指標も改善しました[^kabashima2018][^kabashima2020][^silverberg2024]。

5. **現在の根拠で言えるのは、「IL-31 → かゆみ・皮膚炎 → 睡眠障害 → 注意・行動の問題」という間接的な経路が「ありうる」ところまでです。**
   - この経路の各段階には、反証や結果の不一致があります。
   - 経路全体を一つの研究で検証した例はありません。

6. **ASDとIL-31の結果は、研究によって矛盾しています。**
   - ASD児の末梢血単核球でIL-31の発現が上昇していた、という横断研究があります[^ahmad2020]。
   - 一方で、ASD児の血清IL-31は対照群と差がなかった、という研究もあります[^tsilioni2015]。
   - どちらの研究も、AD合併の有無を抄録に書いていません。

7. **因果関係は分かっていません。**
   - メンデルランダム化（MR）研究の多くは、AD → ADHD の因果を支持していません[^ng2023][^wu2025][^antonatos2025]。
   - Cao 2024[^cao2024]では、ADHD → AD の方向が強く出ました。逆因果に左右されないと判断されたのは AD → ASD だけでした。

---

## 2. 検索方法

PubMedで以下の検索式を使いました（2026-11-26 実行）。その後、敵対的レビューで追加の検索を行っています。

| # | 検索式（要約） | ヒット数 |
|---|---|---|
| 1 | (IL-31 OR interleukin-31 OR IL31) AND (ADHD OR attention deficit OR autism OR neurodevelopmental OR developmental disorder) | 6 |
| 2 | (IL-31 …) AND (ADHD OR attention-deficit OR hyperactivity) | 2（総説1件、結節性痒疹の症例報告1件） |
| 3 | (atopic dermatitis OR eczema) AND ADHD AND (itch OR pruritus OR sleep) AND (IL-31 OR cytokine OR inflammation OR mechanism) | 20 |
| 4 | (atopic dermatitis OR eczema) AND ADHD AND (meta-analysis OR systematic review) | 約20 |
| 5 | (atopic dermatitis OR eczema) AND (ADHD OR autism) AND mendelian randomization | 8 |
| 6 | nemolizumab AND (sleep OR psychiatric OR ADHD OR quality of life) | 95 |
| 7 | AD動物モデル × 行動異常／脳、IL-31 × 脳・ミクログリア、IL31RA × 精神疾患 など | 補助的に実施 |

ヒットした論文のタイトルを見て、テーマに直接関わる約60本を選び、抄録を読みました。

---

## 3. 根拠の整理

### 3-A. AD と ADHD／神経発達症の疫学的関連

| 文献 | デザイン・対象 | 主な結果 |
|---|---|---|
| Schmitt 2009 JAMA[^schmitt2009] | 独・人口ベース（Research Letter） | AD と ADHD の関連を初期に報告（抄録なし、書誌情報のみ） |
| Schmitt 2010 Allergy[^schmitt2010] | 系統的レビュー（20研究、170,175人） | 湿疹だけがADHDと独立して関連した。喘息とADHDの関連は、湿疹による交絡で一部説明される。研究の多くは横断研究で、症例定義も不十分 |
| Romanos 2010 JECH[^romanos2010] | 独 KiGGS、3–17歳 13,318人 | 全体の OR 1.54（1.24–1.93）。**3–11歳のサブグループ（6,484人）**で、睡眠障害との交互作用が見られた（OR 2.02、95%CI 1.03–3.97、p=0.04）。睡眠障害あり群 OR 2.67、なし群 OR 1.24（有意差なし） |
| Schmitt 2010 JACI（GINIplus）[^schmitt2010jaci] | 出生コホート 2,916人 | 乳児期発症の湿疹 → 10歳時の精神的問題（SDQ総得点）OR 1.49 |
| Schmitt 2011 Allergy（LISAplus）[^schmitt2011] | 出生コホート 1,578人 | 乳児期の湿疹 → 10歳時の多動・不注意 OR 1.78（1.02–3.09）。湿疹に睡眠障害が重なると、情緒・行為の問題が増えた |
| Schmitt 2013（ドイツ語のメタ解析）[^schmitt2013] | 4研究を統合 | 統合 OR 1.43（1.25–1.64） |
| Strom 2016 BJD[^strom2016] | 米国の全国調査、小児354,416人・成人34,613人 | 小児 aOR 1.14、成人 aOR 1.61。**重症AD かつ 十分に眠れた夜が週0–3日**の小児では OR 16.83（7.02–40.33）。ただし、軽症〜中等症ADだけでも OR 1.56 だった（横断調査のサブグループ解析で、CIが広い） |
| Schans 2017 Neurosci Biobehav Rev[^schans2017] | 縦断研究のメタ解析 | 湿疹 OR 1.32（1.20–1.45）、異質性は低い |
| Miyazaki 2017 BMC Psychiatry[^miyazaki2017] | **ADHD児**のアレルギー疾患のメタ解析（5研究） | 喘息 OR 1.80。ADもADHD群でやや多かったが、異質性が大きい |
| Xie 2019 Front Psychol[^xie2019] | メタ解析（37研究、206万人） | AD児のADHD OR 1.56（1.38–1.77）、睡眠障害 OR 2.10、ASD OR 2.57。※抄録には "no significant difference in risks for ADHD…" とあるが、これは疾患間の異質性検定（Qb, p=0.138）の結果。ADHDとの関連がなかったという意味ではない |
| Cheng 2024 Dermatology[^cheng2024] | メタ解析（24研究、7,137万人） | ADHD OR 1.28（1.18–1.40）、ASD OR 1.87。重症ADと学童・思春期で関連が強い |
| Wang 2025 Ann Med[^wang2025] | 双方向メタ解析（49研究） | AD → ADHD OR 1.34、ADHD → AD OR 1.45。重症AD（OR 2.62）・睡眠障害合併（OR 2.43）で関連が強い |
| Wang 2026 Front Med[^wang2026] | 小児の神経発達症のメタ解析（39研究） | ADHD OR 1.34、ASD OR 2.11、学習障害 OR 1.71。著者自身が、異質性・検出バイアス・観察研究であることによる限界を明記 |

**反対の結果・慎重な結果**

- **Paller 2024**[^paller2024]
  - 対象: ADHDと診断されていない中等症〜重症ADの思春期患者 44人
  - 結果: 睡眠・QOLへの影響は大きかったものの、客観的な注意検査（CPT-3）の成績は一般集団の基準値と同等でした。
  - 限界: 同時に比較する対照群はありません。ADHD診断者は除外されています。研究資金は Regeneron／Sanofi です。
- **Schmitt 2018**[^schmitt2018]
  - 対象: ADのみ 42人、ADHDのみ 34人、両方 31人、健常児 47人
  - 結果: AD児のADHD症状は、**現在の皮疹の重症度とも、かゆみ・睡眠障害のVASとも関連しませんでした**。関連したのは、過去の抗ヒスタミン薬の使用です（OR 1.88、1.04–3.39）。
  - 解釈: 著者は、抗ヒスタミン薬の使用が「過去の重症度や睡眠障害の代わりの指標」になっている可能性を挙げています。
- **Zhu 2026（系統的レビュー）**[^zhu2026]
  - 思春期のADHDについては結果が不均一で、関連を確認できなかった研究もあります。
- **Chang 2022**[^chang2022]
  - ADHD・アトピー性疾患の有無で4群に分けた187人の研究です。
  - アトピー性疾患の有病率は、ADHDの有無で差がありませんでした。

### 3-B. 媒介因子としての睡眠

- **Camfferman 2010**[^camfferman2010]（湿疹 77人、対照 30人の横断研究）
  - 構造方程式モデリングでは、湿疹が多動・ADHD指標・反抗的行動に与える影響は睡眠を介しており、直接の効果はありませんでした。
  - ただし横断研究なので、媒介を「証明した」とは言えません。媒介と「矛盾しない」結果です。
- **Romanos 2010**[^romanos2010]、**Strom 2016**[^strom2016]、**Wang 2025**[^wang2025]
  - いずれも、睡眠障害がある群で関連が強くなりました。
- **Radtke 2023（総説）**[^radtke2023]
  - 提案されている機序のうち、比較的詳しく調べられているのは睡眠だけだと述べています。
- **反証**
  - Paller 2024[^paller2024]: 睡眠障害があっても、注意検査は正常でした。
  - Schmitt 2018[^schmitt2018]: 睡眠障害のVASとADHD症状は関連しませんでした。

### 3-C. IL-31 の生物学（かゆみ・神経・睡眠）

| 文献 | 内容 |
|---|---|
| Dillon 2004 Nat Immunol[^dillon2004] | IL-31を同定した論文。Th2細胞が作り、受容体はIL-31RAとOSMRの複合体。過剰発現マウスでは強いかゆみ・脱毛・皮膚炎が起きた |
| Raap 2008 JACI[^raap2008] | 成人ADで血清IL-31が重症度と相関（レターのため抄録なし、書誌情報のみ） |
| Raap 2012 PAI[^raap2012] | 外因性AD 60人・内因性AD 5人・健常児 20人。IL-31はどちらのAD型でも上昇していた。**外因性ADでは、SCORAD・不眠（p<0.05）・IL-4・IL-13と相関したが、かゆみの強さ・IgE・ECPとは相関しなかった**。抄録には、重症度で調整したかどうかの記載はない |
| Cevikbas 2014 JACI[^cevikbas2014] | ヒトとマウスの後根神経節（DRG）神経がIL-31RAを発現していた。IL-31によるかゆみはTRPV1/TRPA1に依存し、脊髄腔内に投与してもかゆみが起きた |
| Feld 2016 JACI[^feld2016] | IL-31が知覚神経線維を伸ばし、枝分かれを増やした（STAT3依存）。皮膚の神経線維密度も増えた |
| Kunimura 2021 総説[^kunimura2021] | IL-31の産生にはEPAS1が、IL-31によるかゆみの伝達にはニューロキニンB（NKB）が関わる |
| Matsuo 2021 Allergy[^matsuo2021] | 中枢神経系でERK2を欠くマウスでは、IL-31による機械的かゆみが軽くなった |
| Kabashima 2021 総説[^kabashima2021] | IL-31は治療標的として重要。かゆみが睡眠や精神的健康にも負担をかけることに触れている |

**中枢神経系での IL-31 に関する断片的なデータ**（AD・神経発達症とは別の文脈です）

- **Che 2020**[^che2020]: マウスのミクログリア細胞株が、LPSで刺激するとIL-31を作りました（in vitro）。
- **Jiang 2024**[^jiang2024]: 高齢者の脳出血後、アストロサイト由来のIL-31がミクログリアのIL-31Rを介して神経炎症を悪化させました。
- **Ban 2008**[^ban2008]: 韓国人の統合失調症218人と対照379人で、IL31RA遺伝子の多型と統合失調症が関連しました。単一研究で、再現されていません。
- 限界: これらはどれも、末梢（皮膚）のIL-31や、発達中の脳への影響を示すものではありません。また、抗体医薬であるネモリズマブが脳に移行するかどうかを扱った文献は見つかりませんでした。

### 3-D. 抗IL-31RA抗体（ネモリズマブ）と睡眠・中枢関連の所見

| 文献 | 対象 | かゆみ | 睡眠・その他 |
|---|---|---|---|
| Ruzicka 2017 NEJM[^ruzicka2017] | 成人AD、第2相（264人） | VAS −43.7〜−63.1%（プラセボ −20.9%） | 抄録に睡眠データなし |
| Kabashima 2018 JACI[^kabashima2018] | 上記試験の52週延長（191人） | 64週まで効果が維持された | 背景の記述で、第2相の part A は「かゆみ・皮膚炎・睡眠を改善した」と要約されている |
| Kabashima 2020 NEJM[^kabashima2020] | 日本人AD（13歳以上）、第3相（215人） | VAS −42.8%（プラセボ −21.4%） | ISI ≤7 の割合: 55% vs 21%（副次評価項目。抄録にp値・CIの記載なし） |
| Silverberg 2024 Lancet（ARCADIA 1/2）[^silverberg2024] | 12歳以上 1,728人 | 第1週から改善 | 睡眠障害NRSの4点以上改善が第16週で有意（主要な副次評価項目） |
| Sidbury 2022[^sidbury2022] | 12–17歳、非盲検・対照なし（20人） | PP-NRS −43.2% | 睡眠障害NRS −53.5% ± 47.8%（ばらつきが大きい） |
| Igarashi 2023 BJD[^igarashi2023] | **日本人小児 6–12歳**、第3相（89人） | 5段階かゆみスコアで有意に改善 | 抄録に睡眠の数値なし |
| Igarashi 2025 BJD[^igarashi2025] | 上記試験の68週延長 | 改善が維持された | 家族のQOL評価（DFI）で**家族の睡眠の質**が改善した。本人の睡眠の数値は抄録になし |
| Horimukai 2025 症例報告[^horimukai2025] | 16歳男性 | 皮疹は改善した | 投与の翌日から日中の眠気が増し（ESS上昇）、中止で消えた。著者は、概日リズムの変化とIL-31阻害の中枢作用の両方を可能性として挙げている |
| Chen 2025 FAERS[^chen2025] | 市販後の有害事象報告（不均衡分析） | ― | 「睡眠障害」が新しいシグナルとして検出された（自発報告なので因果は不明） |
| Katagiri 2025[^katagiri2025] | カニクイザルの出生前後・幼若期の試験 | ― | 神経系の評価を含め、出生後の身体・機能の発達に影響はなかった |

- **重要な限界:** ネモリズマブの試験で、**注意・多動・神経発達を評価項目にしたものは見つかりませんでした**。「睡眠が良くなればADHD症状も減る」は、まだ検証されていない仮説です。
- 睡眠への影響は、改善（試験全体）と眠気（症例報告・FAERS）の両方向で報告されています。

### 3-E. ASD と IL-31

| 文献 | 内容 | 注意点 |
|---|---|---|
| Ahmad 2020 J Neuroimmunol[^ahmad2020] | ASD児の末梢血単核球で、CXCR1+IL-31+ 細胞と IL-31 の mRNA・タンパクが増えていた | 横断研究で、表現量の比較のみ。抄録に症例数やAD合併の記載はない。タイトルの「contributes to」は因果を示唆するが、データは因果を示していない |
| Tsilioni 2015 Transl Psychiatry[^tsilioni2015] | ASD児の**血清IL-31は対照と差がなかった**（IL-6・TNFは上昇） | 測ったのは血清で、Ahmad 2020（細胞内の発現）とは測定対象が違う |
| Shin 2021 BMC Neurosci[^shin2021] | ASDモデル（胎仔期バルプロ酸曝露）のマウスで、皮膚と脳の両方にAD様のセラミド変化とIL-4/5/13・IFNγ・マスト細胞の増加が見られた | IL-31は測っていない。著者の一人に関連特許の利益相反がある |
| Cao 2024 MR[^cao2024] | AD → ASD（OR 1.131）は、逆因果に左右されないと判断された | 遺伝的な傾向のレベルでの結果。IL-31は扱っていない |

### 3-F. 動物モデル：AD様皮膚炎と脳・行動（IL-31以外の経路）

- **Park 2018 Sci Rep**[^park2018]
  - NC/NgaマウスのAD様皮膚炎で、HPA軸が過剰に活性化しました。前頭前皮質・線条体・青斑核では、ドパミンとノルアドレナリンの調節が乱れました。メラトニンで抑えられました。
  - 著者は「ADHD様現象」と呼んでいますが、抄録の範囲では神経化学的な所見だけで、行動試験の記載はありません。
- **Zhang 2026 BBI**[^zhang2026]
  - MC903で起こしたAD様皮膚炎で、血液脳関門が壊れ、不安・抑うつ・認知障害が出ました。抗IL-17A抗体で改善しました。
- **Matsuda 2026 Transl Psychiatry**[^matsuda2026]
  - NC/Tndマウスで、血中のIL-6とsIL-6Rαが海馬の神経新生を抑え、抑うつ様行動を起こしました。
- まとめ: 皮膚の炎症が中枢に影響する経路については、**IL-31よりもIL-6・IL-17の根拠が先行しています**。

### 3-G. 遺伝学・因果推論

| 文献 | 方法 | AD ↔ ADHD に関する結論 |
|---|---|---|
| Ng 2023 Exp Dermatol[^ng2023] | 双方向2標本MR（欧州系） | **どちらの方向にも因果は見られなかった**（AD → ADHD OR 1.02） |
| Cao 2024 BMC Psychiatry[^cao2024] | 双方向MR | ADHD → AD が強い（OR 1.112、P=9.2×10⁻⁴⁰）。AD → ADHD（OR 1.116、P=0.033）は逆因果の影響を除けない。逆因果に左右されないのは AD → ASD のみ |
| Wu 2025 Acta Derm Venereol[^wu2025] | 双方向MR（8疾患） | ADHD・ASD との因果はなし（AD → 不安のみ有意） |
| Antonatos 2025 Hum Genomics[^antonatos2025] | ゲノム全体の多面発現解析とMR | AD と ADHD の間に**正の遺伝相関**がある。一方、MRで有意だったのは、うつ病・双極性障害の遺伝的傾向が AD を増やす方向だけで、ADHDとの因果は示されていない |

- Antonatos 2025 は、AD と5つの精神神経疾患にまたがって37の多面発現遺伝子座を見つけ、TNF や JAK-STAT3 経路を AD の創薬標的候補として挙げています。ただし、**ADHD と共有する遺伝子座に限った話ではありません**。
- STAT3 は IL-31 だけでなく、IL-6・OSM・IL-22 など多くのサイトカインのシグナルの下流にあります。したがって、この結果から IL-31 の関与を推測することはできません。

### 3-H. 治療介入と精神・神経発達のアウトカム（参考：IL-4/13経路）

- **Tsai 2024 Allergy**[^tsai2024]（小児AD）
  - デュピルマブを使った群は、他の全身療法（全身ステロイドを含む）の群に比べ、ADHDの新規診断が少なくなっていました（RR 0.54、0.38–0.75）。
- **Lin 2025 AAAI**[^lin2025]（成人AD）
  - 不安・抑うつ・睡眠障害は減りましたが、ADHDは有意差なし（HR 0.92）でした。
- 注意点
  - どちらも電子カルテを使った後ろ向き研究です。どの薬を選ぶかが患者の状態で決まるため、その偏り（チャネリングバイアス）や適応による交絡が残ります。
  - Tsai 2024 の抄録には因果を示す言い回しがありますが、研究デザインからは因果は言えません。
  - IL-31を直接阻害するネモリズマブで同じ解析をした研究は見つかりませんでした。

---

## 4. 仮説の整理（文献から組み立てた経路と、その弱点）

```
 Th2炎症 ──► IL-31 ──► DRG神経 IL-31RA ──► かゆみ・掻破 ──► 睡眠障害 ──► 注意・多動症状
  (AD)    (Dillon 2004)  (Cevikbas 2014)                              (Romanos 2010, Strom 2016,
            │                                                          Camfferman 2010)
            └── 血清IL-31は「不眠」と相関するが、                         ✕ 反証: Paller 2024
                「かゆみ」とは相関しない (Raap 2012)                        ✕ 反証: Schmitt 2018
                → かゆみを経由しない経路、または交絡の可能性

 IL-31の中枢作用: 方向も含めて不明
   ・IL-31RAを阻害すると日中の眠気が出た例 (Horimukai 2025, FAERS: Chen 2025)
   ・脳出血でのアストロサイト由来IL-31 (Jiang 2024)。ADや発達中の脳とは別の文脈
   ・サルの発達毒性試験では神経系への影響なし (Katagiri 2025)

 IL-31以外の経路（根拠はこちらが先行）:
   ・IL-6／IL-17 による血液脳関門の破綻・神経炎症 (Matsuda 2026, Zhang 2026)
   ・心理的ストレス → HPA軸・カテコールアミン (Park 2018, Buske-Kirschbaum 2013)
   ・抗ヒスタミン薬（過去の重症度の代わりの指標の可能性） (Schmitt 2018)
   ・遺伝的な共通素因（非特異的。IL-31とは結びつかない） (Antonatos 2025)
```

Buske-Kirschbaum 2013[^buske2013]は、ADとADHDの関係について3つのモデルを示しています。

1. ADの炎症やストレスが、前頭前野の成熟を妨げる
2. ADHDによるストレスが、ADを悪化させる
3. 両者に共通の素因がある

IL-31は、1のうち「かゆみ・皮膚炎 → 睡眠」の部分に入る候補の一つです。ただし、この部分にも反証があり、まだ検証されていません。

---

## 5. 根拠の限界と研究ギャップ

1. **IL-31 × ADHD を直接調べた研究がありません。**
   - ADHD児の血清IL-31を測った研究や、IL-31と注意・行動の指標の相関を見た研究は見つかりませんでした。
   - ADHDとアトピーのサイトカインを調べた研究[^chang2022]でも、IL-31は測定項目に入っていません。
2. **疫学研究の多くは横断研究です。**
   - ADHDの判定には、保護者の報告とカルテの診断が混在しています。
   - 受診の多い子どもほど診断されやすいという検出バイアスがあります。Wang 2026 の著者もこの点を明記しています。
3. **交絡因子があります。**
   - 抗ヒスタミン薬[^schmitt2018]、睡眠、心理社会的ストレス、他のアレルギー疾患です。
4. **MR研究の結論は一致しておらず、多くは AD → ADHD の因果を支持していません**[^ng2023][^cao2024][^wu2025][^antonatos2025]。
   - 使われたデータは主に欧州系の集団です。
5. **「IL-31 → かゆみ → 睡眠」の経路は、ヒトのデータと完全には合っていません。**
   - Raap 2012 では、IL-31は「不眠」と相関しましたが、「かゆみ」とは相関しませんでした。
   - Schmitt 2018 では、かゆみと睡眠障害のVASがADHD症状と関連しませんでした。
6. **ネモリズマブの臨床試験には、神経発達・注意の評価項目がありません。**
   - 小児（6–12歳）の第3相試験と68週延長試験[^igarashi2023][^igarashi2025]があるので、睡眠や行動について追加解析をする余地があります。
7. **中枢作用を示す材料は、方向がばらばらで量も少ないです。**
   - 症例報告[^horimukai2025]、自発報告[^chen2025]、ADとは別の文脈の研究[^jiang2024][^che2020][^ban2008]、そしてサルの試験での陰性結果[^katagiri2025]だけです。
8. **ASDとIL-31の結果は矛盾しており**[^ahmad2020][^tsilioni2015]、どちらもAD合併を考慮していません。

---

## 6. 文献一覧（書誌事項とリンク）

表記: 著者. タイトル. 雑誌. 年;巻(号):頁. DOI / PMID。リンクは PubMed と DOI の2種類です。全てのPMIDとDOIの組み合わせを PubMed と Crossref で照合済みです。GitHubでは、脚注は本文中で最初に引用された順に番号が振られ、ページ末尾に並びます。

[^schmitt2009]: Schmitt J, Romanos M, Schmitt NM, Meurer M, Kirch W. Atopic eczema and attention-deficit/hyperactivity disorder in a population-based sample of children and adolescents. *JAMA*. 2009;301(7):724-726. doi:[10.1001/jama.2009.136](https://doi.org/10.1001/jama.2009.136) / PMID: [19224748](https://pubmed.ncbi.nlm.nih.gov/19224748/)（抄録なし、書誌情報のみ）

[^schmitt2010]: Schmitt J, Buske-Kirschbaum A, Roessner V. Is atopic disease a risk factor for attention-deficit/hyperactivity disorder? A systematic review. *Allergy*. 2010;65(12):1506-1524. doi:[10.1111/j.1398-9995.2010.02449.x](https://doi.org/10.1111/j.1398-9995.2010.02449.x) / PMID: [20716320](https://pubmed.ncbi.nlm.nih.gov/20716320/)

[^romanos2010]: Romanos M, Gerlach M, Warnke A, Schmitt J. Association of attention-deficit/hyperactivity disorder and atopic eczema modified by sleep disturbance in a large population-based sample. *J Epidemiol Community Health*. 2010;64(3):269-273. doi:[10.1136/jech.2009.093534](https://doi.org/10.1136/jech.2009.093534) / PMID: [19692717](https://pubmed.ncbi.nlm.nih.gov/19692717/)

[^schmitt2010jaci]: Schmitt J, Apfelbacher C, Chen CM, et al. Infant-onset eczema in relation to mental health problems at age 10 years: results from a prospective birth cohort study (German Infant Nutrition Intervention plus). *J Allergy Clin Immunol*. 2010;125(2):404-410. doi:[10.1016/j.jaci.2009.10.055](https://doi.org/10.1016/j.jaci.2009.10.055) / PMID: [20159252](https://pubmed.ncbi.nlm.nih.gov/20159252/)

[^schmitt2011]: Schmitt J, Chen CM, Apfelbacher C, et al. Infant eczema, infant sleeping problems, and mental health at 10 years of age: the prospective birth cohort study LISAplus. *Allergy*. 2011;66(3):404-411. doi:[10.1111/j.1398-9995.2010.02487.x](https://doi.org/10.1111/j.1398-9995.2010.02487.x) / PMID: [21029113](https://pubmed.ncbi.nlm.nih.gov/21029113/)

[^schmitt2013]: Schmitt J, Apfelbacher C, Heinrich J, Weidinger S, Romanos M. [Association of atopic eczema and attention-deficit/hyperactivity disorder – meta-analysis of epidemiologic studies]（ドイツ語）. *Z Kinder Jugendpsychiatr Psychother*. 2013;41(1):35-42. doi:[10.1024/1422-4917/a000208](https://doi.org/10.1024/1422-4917/a000208) / PMID: [23258436](https://pubmed.ncbi.nlm.nih.gov/23258436/)

[^strom2016]: Strom MA, Fishbein AB, Paller AS, Silverberg JI. Association between atopic dermatitis and attention deficit hyperactivity disorder in U.S. children and adults. *Br J Dermatol*. 2016;175(5):920-929. doi:[10.1111/bjd.14697](https://doi.org/10.1111/bjd.14697) / PMID: [27105659](https://pubmed.ncbi.nlm.nih.gov/27105659/)

[^schans2017]: Schans JV, Çiçek R, de Vries TW, Hak E, Hoekstra PJ. Association of atopic diseases and attention-deficit/hyperactivity disorder: A systematic review and meta-analyses. *Neurosci Biobehav Rev*. 2017;74(Pt A):139-148. doi:[10.1016/j.neubiorev.2017.01.011](https://doi.org/10.1016/j.neubiorev.2017.01.011) / PMID: [28111269](https://pubmed.ncbi.nlm.nih.gov/28111269/)

[^miyazaki2017]: Miyazaki C, Koyama M, Ota E, et al. Allergic diseases in children with attention deficit hyperactivity disorder: a systematic review and meta-analysis. *BMC Psychiatry*. 2017;17(1):120. doi:[10.1186/s12888-017-1281-7](https://doi.org/10.1186/s12888-017-1281-7) / PMID: [28359274](https://pubmed.ncbi.nlm.nih.gov/28359274/)

[^xie2019]: Xie QW, Dai X, Tang X, Chan CHY, Chan CLW. Risk of Mental Disorders in Children and Adolescents With Atopic Dermatitis: A Systematic Review and Meta-Analysis. *Front Psychol*. 2019;10:1773. doi:[10.3389/fpsyg.2019.01773](https://doi.org/10.3389/fpsyg.2019.01773) / PMID: [31447731](https://pubmed.ncbi.nlm.nih.gov/31447731/)

[^cheng2024]: Cheng Y, Lu JW, Wang JH, Loh CH, Chen TL. Associations of Atopic Dermatitis with Attention Deficit/Hyperactivity Disorder and Autism Spectrum Disorder: A Systematic Review and Meta-Analysis. *Dermatology*. 2024;240(1):13-25. doi:[10.1159/000533366](https://doi.org/10.1159/000533366) / PMID: [37939694](https://pubmed.ncbi.nlm.nih.gov/37939694/)

[^wang2025]: Wang HF, Liu S, Cao Y, Li QS. Bidirectional association between atopic dermatitis and attention deficit hyperactivity disorder: a systematic review and meta-analysis. *Ann Med*. 2025;57(1):2483370. doi:[10.1080/07853890.2025.2483370](https://doi.org/10.1080/07853890.2025.2483370) / PMID: [40159827](https://pubmed.ncbi.nlm.nih.gov/40159827/)

[^wang2026]: Wang HF, Ma CX, Chen ZJ, et al. Neurodevelopmental disorders in pediatric patients with atopic dermatitis: a systematic review and meta-analysis. *Front Med (Lausanne)*. 2026;13:1975921. doi:[10.3389/fmed.2026.1975921](https://doi.org/10.3389/fmed.2026.1975921) / PMID: [43021869](https://pubmed.ncbi.nlm.nih.gov/43021869/)

[^schmitt2018]: Schmitt J, Buske-Kirschbaum A, Tesch F, et al. Increased attention-deficit/hyperactivity symptoms in atopic dermatitis are associated with history of antihistamine use. *Allergy*. 2018;73(3):615-626. doi:[10.1111/all.13326](https://doi.org/10.1111/all.13326) / PMID: [28975640](https://pubmed.ncbi.nlm.nih.gov/28975640/)

[^paller2024]: Paller AS, Gonzalez ME, Barnum S, et al. Attentiveness and mental health in adolescents with moderate-to-severe atopic dermatitis without ADHD. *Arch Dermatol Res*. 2024;316(8):497. doi:[10.1007/s00403-024-03210-x](https://doi.org/10.1007/s00403-024-03210-x) / PMID: [39080094](https://pubmed.ncbi.nlm.nih.gov/39080094/)

[^zhu2026]: Zhu Z, He J, Lin Z, et al. Atopic dermatitis and psychological disorders in children and adolescents: a systematic review on comorbidities and mechanism. *BMC Psychiatry*. 2026;26(1):154. doi:[10.1186/s12888-026-07785-9](https://doi.org/10.1186/s12888-026-07785-9) / PMID: [41555295](https://pubmed.ncbi.nlm.nih.gov/41555295/)

[^camfferman2010]: Camfferman D, Kennedy JD, Gold M, Martin AJ, Winwood P, Lushington K. Eczema, sleep, and behavior in children. *J Clin Sleep Med*. 2010;6(6):581-588. PMID: [21206547](https://pubmed.ncbi.nlm.nih.gov/21206547/)（DOIは未登録。PMCID: PMC3014245）

[^radtke2023]: Radtke S, Grossberg AL, Wan J. Mental health comorbidity in youth with atopic dermatitis: A narrative review of possible mechanisms. *Pediatr Dermatol*. 2023;40(6):977-982. doi:[10.1111/pde.15410](https://doi.org/10.1111/pde.15410) / PMID: [37665064](https://pubmed.ncbi.nlm.nih.gov/37665064/)

[^buske2013]: Buske-Kirschbaum A, Schmitt J, Plessow F, Romanos M, Weidinger S, Roessner V. Psychoendocrine and psychoneuroimmunological mechanisms in the comorbidity of atopic eczema and attention deficit/hyperactivity disorder. *Psychoneuroendocrinology*. 2013;38(1):12-23. doi:[10.1016/j.psyneuen.2012.09.017](https://doi.org/10.1016/j.psyneuen.2012.09.017) / PMID: [23141851](https://pubmed.ncbi.nlm.nih.gov/23141851/)

[^dillon2004]: Dillon SR, Sprecher C, Hammond A, et al. Interleukin 31, a cytokine produced by activated T cells, induces dermatitis in mice. *Nat Immunol*. 2004;5(7):752-760. doi:[10.1038/ni1084](https://doi.org/10.1038/ni1084) / PMID: [15184896](https://pubmed.ncbi.nlm.nih.gov/15184896/)

[^raap2008]: Raap U, Wichmann K, Bruder M, et al. Correlation of IL-31 serum levels with severity of atopic dermatitis. *J Allergy Clin Immunol*. 2008;122(2):421-423. doi:[10.1016/j.jaci.2008.05.047](https://doi.org/10.1016/j.jaci.2008.05.047) / PMID: [18678344](https://pubmed.ncbi.nlm.nih.gov/18678344/)（抄録なし、書誌情報のみ）

[^raap2012]: Raap U, Weißmantel S, Gehring M, Eisenberg AM, Kapp A, Fölster-Holst R. IL-31 significantly correlates with disease activity and Th2 cytokine levels in children with atopic dermatitis. *Pediatr Allergy Immunol*. 2012;23(3):285-288. doi:[10.1111/j.1399-3038.2011.01241.x](https://doi.org/10.1111/j.1399-3038.2011.01241.x) / PMID: [22509760](https://pubmed.ncbi.nlm.nih.gov/22509760/)

[^cevikbas2014]: Cevikbas F, Wang X, Akiyama T, et al. A sensory neuron-expressed IL-31 receptor mediates T helper cell-dependent itch: Involvement of TRPV1 and TRPA1. *J Allergy Clin Immunol*. 2014;133(2):448-460. doi:[10.1016/j.jaci.2013.10.048](https://doi.org/10.1016/j.jaci.2013.10.048) / PMID: [24373353](https://pubmed.ncbi.nlm.nih.gov/24373353/)

[^feld2016]: Feld M, Garcia R, Buddenkotte J, et al. The pruritus- and TH2-associated cytokine IL-31 promotes growth of sensory nerves. *J Allergy Clin Immunol*. 2016;138(2):500-508.e24. doi:[10.1016/j.jaci.2016.02.020](https://doi.org/10.1016/j.jaci.2016.02.020) / PMID: [27212086](https://pubmed.ncbi.nlm.nih.gov/27212086/)

[^kunimura2021]: Kunimura K, Fukui Y. The molecular basis for IL-31 production and IL-31-mediated itch transmission: from biology to drug development. *Int Immunol*. 2021;33(12):731-736. doi:[10.1093/intimm/dxab065](https://doi.org/10.1093/intimm/dxab065) / PMID: [34491348](https://pubmed.ncbi.nlm.nih.gov/34491348/)

[^matsuo2021]: Matsuo S, Hashimoto T, Matsuura F, et al. Central, but not peripheral, nervous system ERK2 is essential for itch signals in murine allergic skin inflammation. *Allergy*. 2021;76(11):3422-3432. doi:[10.1111/all.14867](https://doi.org/10.1111/all.14867) / PMID: [33884632](https://pubmed.ncbi.nlm.nih.gov/33884632/)

[^kabashima2021]: Kabashima K, Irie H. Interleukin-31 as a Clinical Target for Pruritus Treatment. *Front Med (Lausanne)*. 2021;8:638325. doi:[10.3389/fmed.2021.638325](https://doi.org/10.3389/fmed.2021.638325) / PMID: [33644103](https://pubmed.ncbi.nlm.nih.gov/33644103/)

[^che2020]: Che DN, Cho BO, Kim JS, Shin JY, Kang HJ, Jang SI. Effect of Luteolin and Apigenin on the Production of Il-31 and Il-33 in Lipopolysaccharides-Activated Microglia Cells and Their Mechanism of Action. *Nutrients*. 2020;12(3):811. doi:[10.3390/nu12030811](https://doi.org/10.3390/nu12030811) / PMID: [32204450](https://pubmed.ncbi.nlm.nih.gov/32204450/)

[^jiang2024]: Jiang R, Lu Z, Wang C, et al. Astrocyte-derived Interleukin-31 causes poor prognosis in elderly patients with intracerebral hemorrhage. *Brain Pathol*. 2024;34(5):e13245. doi:[10.1111/bpa.13245](https://doi.org/10.1111/bpa.13245) / PMID: [38354695](https://pubmed.ncbi.nlm.nih.gov/38354695/)

[^ruzicka2017]: Ruzicka T, Hanifin JM, Furue M, et al; XCIMA Study Group. Anti-Interleukin-31 Receptor A Antibody for Atopic Dermatitis. *N Engl J Med*. 2017;376(9):826-835. doi:[10.1056/NEJMoa1606490](https://doi.org/10.1056/NEJMoa1606490) / PMID: [28249150](https://pubmed.ncbi.nlm.nih.gov/28249150/)

[^kabashima2020]: Kabashima K, Matsumura T, Komazaki H, Kawashima M; Nemolizumab-JP01 Study Group. Trial of Nemolizumab and Topical Agents for Atopic Dermatitis with Pruritus. *N Engl J Med*. 2020;383(2):141-150. doi:[10.1056/NEJMoa1917006](https://doi.org/10.1056/NEJMoa1917006) / PMID: [32640132](https://pubmed.ncbi.nlm.nih.gov/32640132/)

[^silverberg2024]: Silverberg JI, Wollenberg A, Reich A, et al; ARCADIA 1 and ARCADIA 2 Study Investigators. Nemolizumab with concomitant topical therapy in adolescents and adults with moderate-to-severe atopic dermatitis (ARCADIA 1 and ARCADIA 2): results from two replicate, double-blind, randomised controlled phase 3 trials. *Lancet*. 2024;404(10451):445-460. doi:[10.1016/S0140-6736(24)01203-0](https://doi.org/10.1016/S0140-6736(24)01203-0) / PMID: [39067461](https://pubmed.ncbi.nlm.nih.gov/39067461/)

[^sidbury2022]: Sidbury R, Alpizar S, Laquer V, et al. Pharmacokinetics, Safety, Efficacy, and Biomarker Profiles During Nemolizumab Treatment of Atopic Dermatitis in Adolescents. *Dermatol Ther (Heidelb)*. 2022;12(3):631-642. doi:[10.1007/s13555-021-00678-7](https://doi.org/10.1007/s13555-021-00678-7) / PMID: [35088348](https://pubmed.ncbi.nlm.nih.gov/35088348/)

[^igarashi2023]: Igarashi A, Katsunuma T, Matsumura T, Komazaki H; Nemolizumab-JP04 Study Group. Efficacy and safety of nemolizumab in paediatric patients aged 6-12 years with atopic dermatitis with moderate-to-severe pruritus: results from a phase III, randomized, double-blind, placebo-controlled, multicentre study. *Br J Dermatol*. 2023;190(1):20-28. doi:[10.1093/bjd/ljad268](https://doi.org/10.1093/bjd/ljad268) / PMID: [37522351](https://pubmed.ncbi.nlm.nih.gov/37522351/)

[^horimukai2025]: Horimukai K, Kinoshita M, Takahata N. Severe Atopic Dermatitis With Increasing Daytime Sleepiness Following Nemolizumab Administration: A Case Report. *Cureus*. 2025;17(1):e78214. doi:[10.7759/cureus.78214](https://doi.org/10.7759/cureus.78214) / PMID: [40026924](https://pubmed.ncbi.nlm.nih.gov/40026924/)

[^ahmad2020]: Ahmad SF, Ansari MA, Nadeem A, et al. Upregulation of interleukin (IL)-31, a cytokine producing CXCR1 peripheral immune cells, contributes to the immune abnormalities of autism spectrum disorder. *J Neuroimmunol*. 2020;349:577430. doi:[10.1016/j.jneuroim.2020.577430](https://doi.org/10.1016/j.jneuroim.2020.577430) / PMID: [33130460](https://pubmed.ncbi.nlm.nih.gov/33130460/)

[^shin2021]: Shin KO, Crumrine DA, Kim S, et al. Phenotypic overlap between atopic dermatitis and autism. *BMC Neurosci*. 2021;22(1):43. doi:[10.1186/s12868-021-00645-0](https://doi.org/10.1186/s12868-021-00645-0) / PMID: [34157971](https://pubmed.ncbi.nlm.nih.gov/34157971/)

[^park2018]: Park G, Jung YS, Park MK, Yang CH, Kim YU. Melatonin inhibits attention-deficit/hyperactivity disorder caused by atopic dermatitis-induced psychological stress in an NC/Nga atopic-like mouse model. *Sci Rep*. 2018;8(1):14981. doi:[10.1038/s41598-018-33317-x](https://doi.org/10.1038/s41598-018-33317-x) / PMID: [30297827](https://pubmed.ncbi.nlm.nih.gov/30297827/)

[^zhang2026]: Zhang Z, Li H, Yang J, et al. Interleukin-17 plays a crucial role in atopic Dermatitis-Associated Blood-Brain barrier disruption and cognitive impairment. *Brain Behav Immun*. 2026;136:106564. doi:[10.1016/j.bbi.2026.106564](https://doi.org/10.1016/j.bbi.2026.106564) / PMID: [41895669](https://pubmed.ncbi.nlm.nih.gov/41895669/)

[^matsuda2026]: Matsuda K, Muko R, Moon C, et al. Blood IL-6 is a critical trigger of depressive symptoms in a mouse model for human atopic dermatitis. *Transl Psychiatry*. 2026;16(1):439. doi:[10.1038/s41398-026-04211-2](https://doi.org/10.1038/s41398-026-04211-2) / PMID: [42321187](https://pubmed.ncbi.nlm.nih.gov/42321187/)

[^ng2023]: Ng W, Loh M, Yew YW. Investigating causal relationships between genetically determined increased risk of attention-deficit/hyperactivity disorder (ADHD) and atopic dermatitis (AD): A Mendelian randomization analysis. *Exp Dermatol*. 2023;32(9):1468-1475. doi:[10.1111/exd.14851](https://doi.org/10.1111/exd.14851) / PMID: [37317926](https://pubmed.ncbi.nlm.nih.gov/37317926/)

[^cao2024]: Cao S, Zhang Z, Liu L, et al. Causal relationships between atopic dermatitis and psychiatric disorders: a bidirectional two-sample Mendelian randomization study. *BMC Psychiatry*. 2024;24(1):16. doi:[10.1186/s12888-023-05478-1](https://doi.org/10.1186/s12888-023-05478-1) / PMID: [38172785](https://pubmed.ncbi.nlm.nih.gov/38172785/)

[^wu2025]: Wu Z, Wu C, Chen X, Qian Q, Yao Z. Bidirectional Relationship Between Atopic Dermatitis and Psychiatric Comorbidities in Individuals of European Ancestry: A Mendelian Randomization Study. *Acta Derm Venereol*. 2025;105:adv43133. doi:[10.2340/actadv.v105.43133](https://doi.org/10.2340/actadv.v105.43133) / PMID: [40375535](https://pubmed.ncbi.nlm.nih.gov/40375535/)

[^antonatos2025]: Antonatos C, Pontikas A, Akritidis A, et al. A genome-wide pleiotropy study between atopic dermatitis and neuropsychiatric disorders. *Hum Genomics*. 2025;19(1):86. doi:[10.1186/s40246-025-00801-1](https://doi.org/10.1186/s40246-025-00801-1) / PMID: [40713851](https://pubmed.ncbi.nlm.nih.gov/40713851/)

[^tsai2024]: Tsai SY, Gaffin JM, Hawryluk EB, et al. Evaluation of dupilumab on the disease burden in children and adolescents with atopic dermatitis: A population-based cohort study. *Allergy*. 2024;79(10):2748-2758. doi:[10.1111/all.16265](https://doi.org/10.1111/all.16265) / PMID: [39166365](https://pubmed.ncbi.nlm.nih.gov/39166365/)

[^lin2025]: Lin TL, Fan YH, Fan KS, Juan CK, Chen YJ, Wu CY. Dupilumab impact on psychiatric and sleep disorder risk reduction in atopic dermatitis: A population-based cohort study. *Ann Allergy Asthma Immunol*. 2025;134(3):333-340.e6. doi:[10.1016/j.anai.2024.11.016](https://doi.org/10.1016/j.anai.2024.11.016) / PMID: [39613228](https://pubmed.ncbi.nlm.nih.gov/39613228/)

[^chang2022]: Chang SJ, Kuo HC, Chou WJ, Tsai CS, Lee SY, Wang LJ. Cytokine Levels and Neuropsychological Function among Patients with Attention-Deficit/Hyperactivity Disorder and Atopic Diseases. *J Pers Med*. 2022;12(7):1155. doi:[10.3390/jpm12071155](https://doi.org/10.3390/jpm12071155) / PMID: [35887652](https://pubmed.ncbi.nlm.nih.gov/35887652/)

[^kabashima2018]: Kabashima K, Furue M, Hanifin JM, et al. Nemolizumab in patients with moderate-to-severe atopic dermatitis: Randomized, phase II, long-term extension study. *J Allergy Clin Immunol*. 2018;142(4):1121-1130.e7. doi:[10.1016/j.jaci.2018.03.018](https://doi.org/10.1016/j.jaci.2018.03.018) / PMID: [29753033](https://pubmed.ncbi.nlm.nih.gov/29753033/)

[^igarashi2025]: Igarashi A, Katsunuma T, Nagano Y, Komazaki H. Long-term (68 weeks) administration of nemolizumab in paediatric patients aged 6-12 years with atopic dermatitis with moderate-to-severe pruritus: efficacy and safety data from a phase III study. *Br J Dermatol*. 2025;192(5):837-844. doi:[10.1093/bjd/ljae458](https://doi.org/10.1093/bjd/ljae458) / PMID: [39607831](https://pubmed.ncbi.nlm.nih.gov/39607831/)

[^chen2025]: Chen M, Ke C, Huang Y. Disproportionality Analysis of Nemolizumab in Patients with Atopic Dermatitis: A Real-World Pharmacovigilance Study. *Dermatitis*. 2025（オンライン先行公開、2025-11-18）. doi:[10.1177/17103568251395743](https://doi.org/10.1177/17103568251395743) / PMID: [41253388](https://pubmed.ncbi.nlm.nih.gov/41253388/)

[^katagiri2025]: Katagiri R, Matsuo S, Ikegami H, et al. Pre- and Postnatal Development Study of Nemolizumab, a Humanized Anti-Interleukin-31 Receptor A Monoclonal Antibody, in Cynomolgus Monkey. *Birth Defects Res*. 2025;117(2):e2442. doi:[10.1002/bdr2.2442](https://doi.org/10.1002/bdr2.2442) / PMID: [39868832](https://pubmed.ncbi.nlm.nih.gov/39868832/)

[^tsilioni2015]: Tsilioni I, Taliou A, Francis K, Theoharides TC. Children with autism spectrum disorders, who improved with a luteolin-containing dietary formulation, show reduced serum levels of TNF and IL-6. *Transl Psychiatry*. 2015;5(9):e647. doi:[10.1038/tp.2015.142](https://doi.org/10.1038/tp.2015.142) / PMID: [26418275](https://pubmed.ncbi.nlm.nih.gov/26418275/)

[^ban2008]: Ban JY, Kim SK, Kim HJ, et al. Association between Interleukin 31 Receptor A Gene Polymorphism and Schizophrenia in Korean Population. *Korean J Physiol Pharmacol*. 2008;12(4):205-209. doi:[10.4196/kjpp.2008.12.4.205](https://doi.org/10.4196/kjpp.2008.12.4.205) / PMID: [19967057](https://pubmed.ncbi.nlm.nih.gov/19967057/)

---

## 7. その他の関連総説（本文では引用していない参考文献）

- Ma X, Chen Z, Anstey A, Wan P, Deng D. The Interplay Between Pediatric Atopic Dermatitis and Neurodevelopmental Disorders: Emerging Evidence, Mechanistic Insights, and Clinical Implications. *Int J Mol Sci*. 2026;27(20):9270. doi:[10.3390/ijms27209270](https://doi.org/10.3390/ijms27209270) / PMID: [42942038](https://pubmed.ncbi.nlm.nih.gov/42942038/)
- Zhao Q, Liang Y, Liu Y, et al. Atopic dermatitis and attention-deficit/hyperactivity disorder comorbidity in children and adolescents: Epidemiology, mechanisms, and clinical management. *Pediatr Investig*. 2026（オンライン先行公開）. doi:[10.1002/ped4.70083](https://doi.org/10.1002/ped4.70083) / PMID: [42668711](https://pubmed.ncbi.nlm.nih.gov/42668711/)
- Zhou Y, Sun Y, Hu W, et al. The potential of targeted IL-4 therapy for the comorbidity of atopic dermatitis and attention-deficit/hyperactivity disorder in children via the skin-brain axis. *Front Allergy*. 2026;7:1887240. doi:[10.3389/falgy.2026.1887240](https://doi.org/10.3389/falgy.2026.1887240) / PMID: [42500597](https://pubmed.ncbi.nlm.nih.gov/42500597/)
- Artusa S, Mazzuca G, Piacentini G, et al. Paediatric Atopic Dermatitis: The Unexpected Impact on Life with a Specific Look at the Molecular Level. *Int J Mol Sci*. 2024;25(9):4778. doi:[10.3390/ijms25094778](https://doi.org/10.3390/ijms25094778) / PMID: [38731996](https://pubmed.ncbi.nlm.nih.gov/38731996/)（IL-31を含むサイトカインと、睡眠・注意・学習への影響を論じた総説）
- Hale G, et al. What's new in atopic eczema? An analysis of systematic reviews published in 2017. Part 2. *Clin Exp Dermatol*. 2019. doi:[10.1111/ced.14075](https://doi.org/10.1111/ced.14075) / PMID: [31502320](https://pubmed.ncbi.nlm.nih.gov/31502320/)（`IL-31 AND ADHD` 検索でヒットした総説）

---

## 8. 敵対的レビューの記録

初稿を書いた後、別のエージェントに敵対的レビューを依頼しました。依頼内容は、全ての引用を PubMed と Crossref で照合すること、主張が抄録と一致しているか確認すること、見落とした論文を探すことです。結果と対応は次のとおりです。

**書誌事項**
- 50件のPMIDと49件のDOIを照合しました。著者・年・雑誌・巻号・頁・タイトル・PMIDとDOIの組み合わせに誤りはありませんでした。
- Camfferman 2010 は DOI が登録されていないため、照合の対象外です。
- 細かな表記の違い（Crossrefはオンライン公開年を記録しているなど）はありましたが、誤りではありません。

**指摘を受けて修正した点**

| # | 重大度 | 指摘 | 対応 |
|---|---|---|---|
| 1 | 大 | ASD×IL-31は「唯一の原著」ではない。Tsilioni 2015 で、ASD児の血清IL-31は対照と差がなかった | Tsilioni 2015 を追加し、「結果が矛盾している」と書き直した |
| 2 | 大 | Ahmad 2020 を「小規模」と書いたが、抄録に症例数がない。因果を示す言い回しも過大 | 「小規模」を削除。横断研究で表現量の比較のみ、と明記 |
| 3 | 大 | 睡眠改善の根拠に、抄録に睡眠データがない Ruzicka 2017 と Igarashi 2023 を挙げていた | Kabashima 2018 に差し替え。ISIは副次評価項目である点も追記 |
| 4 | 大 | Schmitt 2018 で、かゆみ・睡眠のVASも関連がなかったことを省いていた。「鎮静性」は抄録にない | 結果を全部書き、「鎮静性」を削除。代わりの指標である可能性も追記 |
| 5 | 大 | 睡眠障害がある群で「だけ」関連が強まる、は言い過ぎ。Romanos 2010 はサブグループ解析 | 「より強く」に修正。CI・サブグループ・Strom 2016 の軽症〜中等症での OR を明記 |
| 6 | 大 | Cao 2024 の解釈が不正確。Antonatos 2025 のMR結果を集計から漏らしていた | 解釈を修正し、Antonatos 2025 のMR結果を追加 |
| 7 | 大 | JAK-STAT3 と IL-31 を結びつけたのは推測の行き過ぎ | 削除し、STAT3は多くのサイトカインに共通する経路だと明記 |
| 8 | 大 | 中枢作用の矢印。Horimukai 2025 は逆方向の所見で、ネモリズマブの脳移行も検討していない | 「方向も含めて不明」として図を書き直し、陰性の安全性試験も追加 |
| 9 | 大 | Raap 2012 を「かゆみ → 睡眠」の矢印に置いたのは自己矛盾 | 図の位置を変更し、外因性AD 60人のサブグループであることを明記 |
| 10 | 大 | Paller 2024 は睡眠 → 注意の段階への反証なのに、図で扱っていなかった | 図と本文に反証として明記。研究の限界も追記 |
| 11–16 | 小 | ORの範囲、Xie 2019 の抄録の文言、検出バイアスの出典、Camfferman 2010 の「媒介」、Matsuo 2021・Kunimura 2021・Park 2018・Sidbury 2022・Tsai 2024 の表現、`IL-31 AND ADHD` のヒット内容 | それぞれ修正 |

**見落としとして追加した論文:** Tsilioni 2015、Kabashima 2018、Igarashi 2025、Chen 2025（FAERS）、Katagiri 2025、Chang 2022、Ban 2008

**参照したが本文には加えなかった論文**

小児の実臨床報告や症例報告などです。いずれも抄録がないか、テーマとの関係が間接的なため加えませんでした。

- Fujita 2026（PMID 42282925、抄録なし）
- Sakai 2026（PMID 42482493）
- Hagino 2026（PMID 42556738）
- Takahashi 2026（PMID 41273031）
- Mima 2026（PMID 42541278）
- Andoh 2026（PMID 42927937）
- Bando 2006（PMID 16926070）
- Bain 2020（PMID 30980732）
- Romantowski 2025（PMID 39859245：肥満細胞症で、血清IL-31と認知・抑うつ尺度の関連がなかった）
