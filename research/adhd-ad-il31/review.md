# 発達障害（ADHD・ASD）× アトピー性皮膚炎 × IL-31 文献レビュー

- 作成日: 2026-11-26
- 検索データベース: PubMed（NCBI E-utilities 経由で検索し、抄録を取得）
- 対象: ADHD・自閉スペクトラム症（ASD）などの神経発達症、アトピー性皮膚炎（AD）、インターロイキン31（IL-31）／IL-31受容体A（IL-31RA）のうち、2つ以上が関係する論文
- 注意: 記述は**PubMedに掲載された抄録**に基づいています。本文までは確認していない論文があります（各文献の「確認範囲」欄に記載）。医療上の判断に使う場合は原著を確認してください。

---

## 1. 要点（結論）

1. **「IL-31がADHDを引き起こす」ことを直接示したヒトの研究は見つかりませんでした。** PubMedで `IL-31 AND ADHD` を検索しても、該当するのは総説の中での言及だけで、原著論文はありませんでした（2026年11月時点）。
2. **ADとADHDの関連は、疫学研究で繰り返し確認されています。** メタ解析では、AD患者がADHDを持つオッズ比は概ね **1.3〜1.6** です[^schmitt2013][^schans2017][^xie2019][^cheng2024][^wang2025][^wang2026]。逆方向（ADHD → AD）の関連も報告されています[^wang2025]。
3. **関連を強めるのは「睡眠障害」と「ADの重症度」です。** 睡眠に問題がある子どもでだけ関連が強くなる、という効果修飾が示されています[^romanos2010][^strom2016]。また、睡眠を介した媒介を示した研究もあります[^camfferman2010]。
4. **IL-31は、AD・かゆみ・睡眠を結ぶ「分子」として位置づけられます。** IL-31は主にTh2細胞が産生し、知覚神経のIL-31RAを介してかゆみを起こします[^dillon2004][^cevikbas2014]。小児ADでは血清IL-31が重症度や「不眠」と相関していました[^raap2012]。抗IL-31RA抗体ネモリズマブは、かゆみに加えて睡眠指標も改善しました[^ruzicka2017][^kabashima2020][^silverberg2024][^igarashi2023]。
5. **つまり現状の根拠は、「IL-31 → かゆみ → 睡眠障害 → 注意・行動の問題」という間接的な経路を示唆するにとどまります。** この経路全体を一つの研究で検証したものはありません。
6. **ASDとIL-31については、小規模な研究が1件あります。** ASD児の末梢血単核球でIL-31の発現が上昇していたという報告です[^ahmad2020]。ただし、AD合併の有無は抄録からは分かりません。
7. **因果関係はまだ分かっていません。** メンデルランダム化（MR）研究の結果は割れています。AD ↔ ADHD の因果を否定する研究[^ng2023][^wu2025]と、弱い因果を示唆する研究[^cao2024]があります。

---

## 2. 検索方法

PubMedで以下の検索式を使いました（2026-11-26 実行）。

| # | 検索式（要約） | ヒット数 |
|---|---|---|
| 1 | (IL-31 OR interleukin-31 OR IL31) AND (ADHD OR attention deficit OR autism OR neurodevelopmental OR developmental disorder) | 6 |
| 2 | (IL-31 …) AND (ADHD OR attention-deficit OR hyperactivity) | 2（どちらも原著ではない） |
| 3 | (atopic dermatitis OR eczema) AND ADHD AND (itch OR pruritus OR sleep) AND (IL-31 OR cytokine OR inflammation OR mechanism) | 20 |
| 4 | (atopic dermatitis OR eczema) AND ADHD AND (meta-analysis OR systematic review) | 約20 |
| 5 | (atopic dermatitis OR eczema) AND (ADHD OR autism) AND mendelian randomization | 8 |
| 6 | nemolizumab AND (sleep OR psychiatric OR ADHD OR quality of life) | 95 |
| 7 | AD動物モデル × 行動異常／脳、IL-31 × 脳・ミクログリア など | 補助的に実施 |

ヒットした論文のタイトルを確認し、テーマに直接関係するものを選んで抄録を読みました。選んだ論文は約50本です。

---

## 3. 根拠の整理

### 3-A. AD と ADHD／神経発達症の疫学的関連

| 文献 | デザイン・対象 | 主な結果 |
|---|---|---|
| Schmitt 2009 JAMA[^schmitt2009] | 独・人口ベース（Research Letter） | AD と ADHD の関連を初期に報告（抄録なし） |
| Schmitt 2010 Allergy[^schmitt2010] | 系統的レビュー（20研究、170,175人） | アトピー性疾患のうち、ADHDと独立して関連していたのは湿疹だけ。喘息とADHDの関連は湿疹による交絡が一因とみられる。鼻炎とIgEは関連なし |
| Romanos 2010 JECH[^romanos2010] | 独 KiGGS、3–17歳 13,318人 | OR 1.54（1.24–1.93）。**睡眠障害がある群では OR 2.67、ない群では OR 1.24（有意差なし）** |
| Schmitt 2010 JACI（GINIplus）[^schmitt2010jaci] | 出生コホート 2,916人 | 乳児期発症の湿疹は、10歳時の精神的な問題（SDQ）と関連した（OR 1.49） |
| Schmitt 2011 Allergy（LISAplus）[^schmitt2011] | 出生コホート 1,578人 | 乳児期の湿疹は、10歳時の多動・不注意と関連した（OR 1.78）。湿疹に睡眠障害が重なると情緒・行為の問題が増えた |
| Schmitt 2013（独語メタ解析）[^schmitt2013] | 4研究の統合 | 統合 OR 1.43（1.25–1.64） |
| Strom 2016 BJD[^strom2016] | 米国の全国調査、小児354,416人＋成人34,613人 | 小児 aOR 1.14、成人 aOR 1.61。**重症AD かつ 十分に眠れた夜が週0–3日の小児では OR 16.83** |
| Schans 2017 Neurosci Biobehav Rev[^schans2017] | 縦断研究のメタ解析 | 湿疹 OR 1.32（1.20–1.45）、異質性は低い |
| Miyazaki 2017 BMC Psychiatry[^miyazaki2017] | ADHD児におけるアレルギー疾患のメタ解析（5研究、日本の国立成育医療研究センター） | 喘息 OR 1.80。AD も ADHD 群でやや多いが、異質性が大きい |
| Xie 2019 Front Psychol[^xie2019] | メタ解析（37研究、206万人） | AD 児の ADHD OR 1.56、睡眠障害 OR 2.10、ASD OR 2.57 |
| Cheng 2024 Dermatology[^cheng2024] | メタ解析（24研究、7,137万人） | ADHD OR 1.28、ASD OR 1.87。重症ADと学童・思春期で関連が強い |
| Wang 2025 Ann Med[^wang2025] | 双方向メタ解析（49研究） | AD → ADHD OR 1.34、ADHD → AD OR 1.45。重症AD（OR 2.62）・睡眠障害合併（OR 2.43）で関連が強い |
| Wang 2026 Front Med[^wang2026] | 小児の神経発達症メタ解析（39研究） | ADHD OR 1.34、ASD OR 2.11、学習障害 OR 1.71。検出バイアスと異質性に注意が必要、と著者自身が明記 |

**反対方向・慎重な結果**

- Paller 2024[^paller2024]: ADHDと診断されていない中等症〜重症ADの思春期患者44人に客観的な注意検査（CPT-3）を行ったところ、一般集団との差は**ありませんでした**。
- Zhu 2026 系統的レビュー[^zhu2026]: 思春期ではADHDに関する結果が「不均一」で、関連を確認できなかった研究もありました。
- Schmitt 2018[^schmitt2018]: AD児のADHD症状は、**現在の皮疹の重症度とは関連しませんでした**。一方、過去の抗ヒスタミン薬使用とは関連しました（OR 1.88）。鎮静性抗ヒスタミン薬が交絡因子や媒介因子になっている可能性があります。

### 3-B. 媒介因子としての睡眠

- Camfferman 2010[^camfferman2010]: 構造方程式モデリングでは、湿疹が多動・ADHD指標・反抗的行動に与える影響は**睡眠を介したもので、直接の効果はありませんでした**。
- Romanos 2010[^romanos2010]、Strom 2016[^strom2016]、Wang 2025[^wang2025]: いずれも睡眠障害がある群で関連が強まりました。
- Radtke 2023 総説[^radtke2023]: 提案されている機序のうち、比較的詳しく調べられているのは「睡眠」だけだとまとめています。

### 3-C. IL-31 の生物学（かゆみ・神経・睡眠）

| 文献 | 内容 |
|---|---|
| Dillon 2004 Nat Immunol[^dillon2004] | IL-31を同定した論文。Th2細胞が産生し、受容体はIL-31RAとOSMRの複合体。過剰発現マウスでは強いかゆみ・脱毛・皮膚炎が起きた |
| Raap 2008 JACI[^raap2008] | 成人ADで血清IL-31が重症度と相関（レター、抄録なし） |
| Raap 2012 PAI[^raap2012] | **小児AD（65人）で血清IL-31が上昇し、SCORAD・「不眠（sleeplessness）」・IL-4・IL-13と相関。ただし、かゆみの強さとは相関しなかった** |
| Cevikbas 2014 JACI[^cevikbas2014] | ヒトとマウスの後根神経節（DRG）神経がIL-31RAを発現。IL-31によるかゆみはTRPV1/TRPA1に依存する。脊髄腔内に投与してもかゆみが起きた |
| Feld 2016 JACI[^feld2016] | IL-31が知覚神経線維を伸ばし、枝分かれを促す（STAT3依存）。皮膚の神経線維密度も増えた |
| Kunimura 2021 総説[^kunimura2021] | IL-31の産生にEPAS1が、かゆみの伝達（脊髄）にニューロキニンBが関わる |
| Matsuo 2021 Allergy[^matsuo2021] | IL-31による機械的かゆみには、中枢神経系のERK2が必要 |
| Kabashima 2021 総説[^kabashima2021] | IL-31は治療標的として臨床的に重要。かゆみが睡眠や精神的健康に負担を与えることにも言及 |

**中枢神経系での IL-31 に関する断片的なデータ**（ADHDとは別の文脈）

- Che 2020[^che2020]: マウスのミクログリア細胞株がLPS刺激でIL-31を産生した（in vitro）。
- Jiang 2024[^jiang2024]: 脳出血後、アストロサイト由来のIL-31がミクログリアのIL-31Rを介して神経炎症を悪化させた（高齢者と若年者の比較）。
- → いずれも**ADや神経発達症とは関係しない文脈**です。ただ、「IL-31は皮膚と末梢神経だけで働く分子ではない」ことを示します。

### 3-D. 抗IL-31RA抗体（ネモリズマブ）と睡眠

| 文献 | 対象 | かゆみ | 睡眠 |
|---|---|---|---|
| Ruzicka 2017 NEJM[^ruzicka2017] | 成人AD、第2相（264人） | VAS −43.7〜−63.1%（プラセボ −20.9%） | 抄録には記載なし |
| Kabashima 2020 NEJM[^kabashima2020] | 日本人AD（13歳以上）、第3相（215人） | VAS −42.8%（プラセボ −21.4%） | **ISI ≤7 の割合: 55% vs 21%** |
| Silverberg 2024 Lancet（ARCADIA 1/2）[^silverberg2024] | 12歳以上、1,728人 | 第1週から改善 | **睡眠障害NRSの4点以上の改善が第16週で有意** |
| Sidbury 2022[^sidbury2022] | 12–17歳、非盲検（20人） | PP-NRS −43.2% | 睡眠障害NRS −53.5% |
| Igarashi 2023 BJD[^igarashi2023] | **日本人小児 6–12歳**、第3相（89人） | 5段階かゆみスコアで有意に改善 | 抄録には個別の数値なし（副次評価項目は良好と記載） |
| Horimukai 2025 症例報告[^horimukai2025] | 16歳男性 | 皮疹は改善 | **投与のたびに翌日から日中の眠気が増え（ESS上昇）、中止すると消失**。IL-31阻害の中枢作用の可能性を考察 |

- **重要な限界:** ネモリズマブの試験で、**注意や多動を評価項目にしたものは見つかりませんでした**。「睡眠が改善する → ADHD症状が減る」は検証されていない仮説です。

### 3-E. ASD と IL-31

- Ahmad 2020 J Neuroimmunol[^ahmad2020]: ASD児の末梢血単核球で、CXCR1+IL-31+ 細胞が増え、IL-31のmRNAとタンパク質も増えていました。**AD合併の有無と症例数は抄録に記載がありません。** IL-31を直接ASDに結びつけた唯一の原著です。
- Shin 2021 BMC Neurosci[^shin2021]: ASDモデル（バルプロ酸胎仔曝露）のマウスで、皮膚と脳の両方にAD様のセラミド変化と、IL-4/5/13・IFNγ・マスト細胞の増加が見られました。IL-31は測定されていません。

### 3-F. 動物モデル：AD様皮膚炎と脳・行動（IL-31以外の経路）

- Park 2018 Sci Rep[^park2018]: NC/NgaマウスのAD様皮膚炎で、HPA軸が過剰に活性化し、前頭前皮質・線条体・青斑核のドパミンとノルアドレナリンが乱れました（著者は「ADHD様現象」と表現）。メラトニンで抑えられました。
- Zhang 2026 BBI[^zhang2026]: MC903誘発のAD様皮膚炎で、血液脳関門が破綻し、不安・抑うつ・認知障害が起きました。抗IL-17A抗体で改善しました。
- Matsuda 2026 Transl Psychiatry[^matsuda2026]: NC/Tndマウスで、血中のIL-6とsIL-6Rαが海馬の神経新生を抑え、抑うつ様行動を起こしました。
- → **中枢への影響を担う分子としては、IL-31よりもIL-6・IL-17などの根拠が先行しています。**

### 3-G. 遺伝学・因果推論

| 文献 | 方法 | AD ↔ ADHD の結論 |
|---|---|---|
| Ng 2023 Exp Dermatol[^ng2023] | 双方向2標本MR（欧州系） | **どちらの方向にも因果なし**（AD → ADHD OR 1.02） |
| Cao 2024 BMC Psychiatry[^cao2024] | 双方向MR | AD → ADHD OR 1.116（P=0.033）、ADHD → AD OR 1.112。逆因果に左右されなかったのは AD → ASD のみ |
| Wu 2025 Acta Derm Venereol[^wu2025] | 双方向MR（8疾患） | ADHD・ASDとの因果はなし（AD → 不安のみ有意） |
| Antonatos 2025 Hum Genomics[^antonatos2025] | ゲノムワイドの多面発現解析 | AD と ADHD の間に**正の遺伝相関**。共有する遺伝子座はTNFやJAK-STAT3などの炎症経路に集まっていた |

- JAK-STAT3は、IL-31受容体の下流シグナルでもあります（Feld 2016でSTAT3依存の神経伸長が示されています）。ただし、この共通点は**著者たちがIL-31と関連づけて論じたものではありません**。レビュー作成者による推測です。

### 3-H. 治療介入と精神・神経発達のアウトカム（参考：IL-4/13経路）

- Tsai 2024 Allergy[^tsai2024]: 小児ADで、デュピルマブを使った群は他の全身療法の群よりADHDの新規診断が少なくなっていました（RR 0.54）。
- Lin 2025 AAAI[^lin2025]: 成人ADでは、不安・抑うつ・睡眠障害は減りましたが、ADHDは有意差なし（HR 0.92）。
- → どちらも後ろ向きの電子カルテ研究で、適応による交絡が残ります。IL-31を直接阻害する薬（ネモリズマブ）で同じ解析をした研究は見つかりませんでした。

---

## 4. 仮説の整理（文献から組み立てた経路）

```
          [遺伝的共有素因: 炎症経路 / JAK-STAT3 など]  (Antonatos 2025)
                     │                         │
                     ▼                         ▼
  Th2炎症 ──► IL-31 ──► DRG神経 IL-31RA ──► かゆみ・掻破 ──► 睡眠障害 ──► 注意・多動症状
   (AD)    (Dillon 2004)  (Cevikbas 2014)                (Raap 2012:      (Romanos 2010,
                     │                                     IL-31と不眠が相関)  Camfferman 2010)
                     │                                                    ▲
                     └─(中枢作用? 根拠は乏しい: Horimukai 2025, Jiang 2024)─┘
  その他の経路: IL-6 / IL-17 による血液脳関門の破綻・神経炎症 (Matsuda 2026, Zhang 2026)
               心理的ストレス → HPA軸・カテコールアミン (Park 2018, Buske-Kirschbaum 2013)
               鎮静性抗ヒスタミン薬 (Schmitt 2018)
```

Buske-Kirschbaum 2013[^buske2013]は、次の3つのモデルを提唱しています。
(1) AD の炎症やストレスが前頭前野の成熟を妨げる
(2) ADHD によるストレスが AD を悪化させる
(3) 両者が共通の素因を持つ

IL-31は(1)の中の「かゆみ → 睡眠」の部分に当てはまる候補ですが、検証はまだです。

---

## 5. 根拠の限界と研究ギャップ

1. **IL-31 × ADHD の直接の研究がありません。** ADHD児の血清IL-31を測った研究や、IL-31と注意・行動の指標の相関を見た研究は見つかりませんでした。
2. **疫学研究のほとんどは横断研究で、ADHDの診断は保護者の報告に頼っています。** 受診が多い子どもほど診断されやすいという検出バイアスもあります（Wang 2026、Schmitt 2010が指摘）。
3. **交絡因子があります。** 鎮静性抗ヒスタミン薬[^schmitt2018]、睡眠、心理社会的ストレス、ほかのアレルギー疾患です。
4. **MR研究の結論が一致していません**[^ng2023][^cao2024][^wu2025]。また、使われたデータは欧州系の集団に偏っています。
5. **Raap 2012 では、IL-31が「不眠」とは相関した一方で、「かゆみ」とは相関しませんでした。** IL-31 → かゆみ → 睡眠という単純な経路では説明しきれない可能性があります。
6. **ネモリズマブの臨床試験には、神経発達・注意の評価項目がありません。** 小児（6–12歳）の第3相試験[^igarashi2023]はあるので、睡眠や行動の副次解析ができる余地があります。
7. **中枢作用を示す材料は、症例報告1件**[^horimukai2025]**と、ADとは別の文脈の研究**[^jiang2024][^che2020]**だけです。**

---

## 6. 文献一覧（書誌事項とリンク）

表記: 著者. タイトル. 雑誌. 年;巻(号):頁. DOI / PMID。リンクは PubMed と DOI の2種類です。

### 疫学・メタ解析

[^schmitt2009]: Schmitt J, Romanos M, Schmitt NM, Meurer M, Kirch W. Atopic eczema and attention-deficit/hyperactivity disorder in a population-based sample of children and adolescents. *JAMA*. 2009;301(7):724-726. doi:[10.1001/jama.2009.136](https://doi.org/10.1001/jama.2009.136) / PMID: [19224748](https://pubmed.ncbi.nlm.nih.gov/19224748/)（確認範囲: 書誌情報のみ）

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

### 機序・総説

[^radtke2023]: Radtke S, Grossberg AL, Wan J. Mental health comorbidity in youth with atopic dermatitis: A narrative review of possible mechanisms. *Pediatr Dermatol*. 2023;40(6):977-982. doi:[10.1111/pde.15410](https://doi.org/10.1111/pde.15410) / PMID: [37665064](https://pubmed.ncbi.nlm.nih.gov/37665064/)

[^buske2013]: Buske-Kirschbaum A, Schmitt J, Plessow F, Romanos M, Weidinger S, Roessner V. Psychoendocrine and psychoneuroimmunological mechanisms in the comorbidity of atopic eczema and attention deficit/hyperactivity disorder. *Psychoneuroendocrinology*. 2013;38(1):12-23. doi:[10.1016/j.psyneuen.2012.09.017](https://doi.org/10.1016/j.psyneuen.2012.09.017) / PMID: [23141851](https://pubmed.ncbi.nlm.nih.gov/23141851/)

### IL-31 の基礎

[^dillon2004]: Dillon SR, Sprecher C, Hammond A, et al. Interleukin 31, a cytokine produced by activated T cells, induces dermatitis in mice. *Nat Immunol*. 2004;5(7):752-760. doi:[10.1038/ni1084](https://doi.org/10.1038/ni1084) / PMID: [15184896](https://pubmed.ncbi.nlm.nih.gov/15184896/)

[^raap2008]: Raap U, Wichmann K, Bruder M, et al. Correlation of IL-31 serum levels with severity of atopic dermatitis. *J Allergy Clin Immunol*. 2008;122(2):421-423. doi:[10.1016/j.jaci.2008.05.047](https://doi.org/10.1016/j.jaci.2008.05.047) / PMID: [18678344](https://pubmed.ncbi.nlm.nih.gov/18678344/)（確認範囲: 書誌情報のみ）

[^raap2012]: Raap U, Weißmantel S, Gehring M, Eisenberg AM, Kapp A, Fölster-Holst R. IL-31 significantly correlates with disease activity and Th2 cytokine levels in children with atopic dermatitis. *Pediatr Allergy Immunol*. 2012;23(3):285-288. doi:[10.1111/j.1399-3038.2011.01241.x](https://doi.org/10.1111/j.1399-3038.2011.01241.x) / PMID: [22509760](https://pubmed.ncbi.nlm.nih.gov/22509760/)

[^cevikbas2014]: Cevikbas F, Wang X, Akiyama T, et al. A sensory neuron-expressed IL-31 receptor mediates T helper cell-dependent itch: Involvement of TRPV1 and TRPA1. *J Allergy Clin Immunol*. 2014;133(2):448-460. doi:[10.1016/j.jaci.2013.10.048](https://doi.org/10.1016/j.jaci.2013.10.048) / PMID: [24373353](https://pubmed.ncbi.nlm.nih.gov/24373353/)

[^feld2016]: Feld M, Garcia R, Buddenkotte J, et al. The pruritus- and TH2-associated cytokine IL-31 promotes growth of sensory nerves. *J Allergy Clin Immunol*. 2016;138(2):500-508.e24. doi:[10.1016/j.jaci.2016.02.020](https://doi.org/10.1016/j.jaci.2016.02.020) / PMID: [27212086](https://pubmed.ncbi.nlm.nih.gov/27212086/)

[^kunimura2021]: Kunimura K, Fukui Y. The molecular basis for IL-31 production and IL-31-mediated itch transmission: from biology to drug development. *Int Immunol*. 2021;33(12):731-736. doi:[10.1093/intimm/dxab065](https://doi.org/10.1093/intimm/dxab065) / PMID: [34491348](https://pubmed.ncbi.nlm.nih.gov/34491348/)

[^matsuo2021]: Matsuo S, Hashimoto T, Matsuura F, et al. Central, but not peripheral, nervous system ERK2 is essential for itch signals in murine allergic skin inflammation. *Allergy*. 2021;76(11):3422-3432. doi:[10.1111/all.14867](https://doi.org/10.1111/all.14867) / PMID: [33884632](https://pubmed.ncbi.nlm.nih.gov/33884632/)

[^kabashima2021]: Kabashima K, Irie H. Interleukin-31 as a Clinical Target for Pruritus Treatment. *Front Med (Lausanne)*. 2021;8:638325. doi:[10.3389/fmed.2021.638325](https://doi.org/10.3389/fmed.2021.638325) / PMID: [33644103](https://pubmed.ncbi.nlm.nih.gov/33644103/)

[^che2020]: Che DN, Cho BO, Kim JS, Shin JY, Kang HJ, Jang SI. Effect of Luteolin and Apigenin on the Production of Il-31 and Il-33 in Lipopolysaccharides-Activated Microglia Cells and Their Mechanism of Action. *Nutrients*. 2020;12(3):811. doi:[10.3390/nu12030811](https://doi.org/10.3390/nu12030811) / PMID: [32204450](https://pubmed.ncbi.nlm.nih.gov/32204450/)

[^jiang2024]: Jiang R, Lu Z, Wang C, et al. Astrocyte-derived Interleukin-31 causes poor prognosis in elderly patients with intracerebral hemorrhage. *Brain Pathol*. 2024;34(5):e13245. doi:[10.1111/bpa.13245](https://doi.org/10.1111/bpa.13245) / PMID: [38354695](https://pubmed.ncbi.nlm.nih.gov/38354695/)

### 抗IL-31RA抗体（ネモリズマブ）

[^ruzicka2017]: Ruzicka T, Hanifin JM, Furue M, et al; XCIMA Study Group. Anti-Interleukin-31 Receptor A Antibody for Atopic Dermatitis. *N Engl J Med*. 2017;376(9):826-835. doi:[10.1056/NEJMoa1606490](https://doi.org/10.1056/NEJMoa1606490) / PMID: [28249150](https://pubmed.ncbi.nlm.nih.gov/28249150/)

[^kabashima2020]: Kabashima K, Matsumura T, Komazaki H, Kawashima M; Nemolizumab-JP01 Study Group. Trial of Nemolizumab and Topical Agents for Atopic Dermatitis with Pruritus. *N Engl J Med*. 2020;383(2):141-150. doi:[10.1056/NEJMoa1917006](https://doi.org/10.1056/NEJMoa1917006) / PMID: [32640132](https://pubmed.ncbi.nlm.nih.gov/32640132/)

[^silverberg2024]: Silverberg JI, Wollenberg A, Reich A, et al; ARCADIA 1 and ARCADIA 2 Study Investigators. Nemolizumab with concomitant topical therapy in adolescents and adults with moderate-to-severe atopic dermatitis (ARCADIA 1 and ARCADIA 2): results from two replicate, double-blind, randomised controlled phase 3 trials. *Lancet*. 2024;404(10451):445-460. doi:[10.1016/S0140-6736(24)01203-0](https://doi.org/10.1016/S0140-6736(24)01203-0) / PMID: [39067461](https://pubmed.ncbi.nlm.nih.gov/39067461/)

[^sidbury2022]: Sidbury R, Alpizar S, Laquer V, et al. Pharmacokinetics, Safety, Efficacy, and Biomarker Profiles During Nemolizumab Treatment of Atopic Dermatitis in Adolescents. *Dermatol Ther (Heidelb)*. 2022;12(3):631-642. doi:[10.1007/s13555-021-00678-7](https://doi.org/10.1007/s13555-021-00678-7) / PMID: [35088348](https://pubmed.ncbi.nlm.nih.gov/35088348/)

[^igarashi2023]: Igarashi A, Katsunuma T, Matsumura T, Komazaki H; Nemolizumab-JP04 Study Group. Efficacy and safety of nemolizumab in paediatric patients aged 6-12 years with atopic dermatitis with moderate-to-severe pruritus: results from a phase III, randomized, double-blind, placebo-controlled, multicentre study. *Br J Dermatol*. 2023;190(1):20-28. doi:[10.1093/bjd/ljad268](https://doi.org/10.1093/bjd/ljad268) / PMID: [37522351](https://pubmed.ncbi.nlm.nih.gov/37522351/)

[^horimukai2025]: Horimukai K, Kinoshita M, Takahata N. Severe Atopic Dermatitis With Increasing Daytime Sleepiness Following Nemolizumab Administration: A Case Report. *Cureus*. 2025;17(1):e78214. doi:[10.7759/cureus.78214](https://doi.org/10.7759/cureus.78214) / PMID: [40026924](https://pubmed.ncbi.nlm.nih.gov/40026924/)

### ASD・動物モデル

[^ahmad2020]: Ahmad SF, Ansari MA, Nadeem A, et al. Upregulation of interleukin (IL)-31, a cytokine producing CXCR1 peripheral immune cells, contributes to the immune abnormalities of autism spectrum disorder. *J Neuroimmunol*. 2020;349:577430. doi:[10.1016/j.jneuroim.2020.577430](https://doi.org/10.1016/j.jneuroim.2020.577430) / PMID: [33130460](https://pubmed.ncbi.nlm.nih.gov/33130460/)

[^shin2021]: Shin KO, Crumrine DA, Kim S, et al. Phenotypic overlap between atopic dermatitis and autism. *BMC Neurosci*. 2021;22(1):43. doi:[10.1186/s12868-021-00645-0](https://doi.org/10.1186/s12868-021-00645-0) / PMID: [34157971](https://pubmed.ncbi.nlm.nih.gov/34157971/)

[^park2018]: Park G, Jung YS, Park MK, Yang CH, Kim YU. Melatonin inhibits attention-deficit/hyperactivity disorder caused by atopic dermatitis-induced psychological stress in an NC/Nga atopic-like mouse model. *Sci Rep*. 2018;8(1):14981. doi:[10.1038/s41598-018-33317-x](https://doi.org/10.1038/s41598-018-33317-x) / PMID: [30297827](https://pubmed.ncbi.nlm.nih.gov/30297827/)

[^zhang2026]: Zhang Z, Li H, Yang J, et al. Interleukin-17 plays a crucial role in atopic Dermatitis-Associated Blood-Brain barrier disruption and cognitive impairment. *Brain Behav Immun*. 2026;136:106564. doi:[10.1016/j.bbi.2026.106564](https://doi.org/10.1016/j.bbi.2026.106564) / PMID: [41895669](https://pubmed.ncbi.nlm.nih.gov/41895669/)

[^matsuda2026]: Matsuda K, Muko R, Moon C, et al. Blood IL-6 is a critical trigger of depressive symptoms in a mouse model for human atopic dermatitis. *Transl Psychiatry*. 2026;16(1):439. doi:[10.1038/s41398-026-04211-2](https://doi.org/10.1038/s41398-026-04211-2) / PMID: [42321187](https://pubmed.ncbi.nlm.nih.gov/42321187/)

### 遺伝学・因果推論

[^ng2023]: Ng W, Loh M, Yew YW. Investigating causal relationships between genetically determined increased risk of attention-deficit/hyperactivity disorder (ADHD) and atopic dermatitis (AD): A Mendelian randomization analysis. *Exp Dermatol*. 2023;32(9):1468-1475. doi:[10.1111/exd.14851](https://doi.org/10.1111/exd.14851) / PMID: [37317926](https://pubmed.ncbi.nlm.nih.gov/37317926/)

[^cao2024]: Cao S, Zhang Z, Liu L, et al. Causal relationships between atopic dermatitis and psychiatric disorders: a bidirectional two-sample Mendelian randomization study. *BMC Psychiatry*. 2024;24(1):16. doi:[10.1186/s12888-023-05478-1](https://doi.org/10.1186/s12888-023-05478-1) / PMID: [38172785](https://pubmed.ncbi.nlm.nih.gov/38172785/)

[^wu2025]: Wu Z, Wu C, Chen X, Qian Q, Yao Z. Bidirectional Relationship Between Atopic Dermatitis and Psychiatric Comorbidities in Individuals of European Ancestry: A Mendelian Randomization Study. *Acta Derm Venereol*. 2025;105:adv43133. doi:[10.2340/actadv.v105.43133](https://doi.org/10.2340/actadv.v105.43133) / PMID: [40375535](https://pubmed.ncbi.nlm.nih.gov/40375535/)

[^antonatos2025]: Antonatos C, Pontikas A, Akritidis A, et al. A genome-wide pleiotropy study between atopic dermatitis and neuropsychiatric disorders. *Hum Genomics*. 2025;19(1):86. doi:[10.1186/s40246-025-00801-1](https://doi.org/10.1186/s40246-025-00801-1) / PMID: [40713851](https://pubmed.ncbi.nlm.nih.gov/40713851/)

### 治療介入とアウトカム（参考）

[^tsai2024]: Tsai SY, Gaffin JM, Hawryluk EB, et al. Evaluation of dupilumab on the disease burden in children and adolescents with atopic dermatitis: A population-based cohort study. *Allergy*. 2024;79(10):2748-2758. doi:[10.1111/all.16265](https://doi.org/10.1111/all.16265) / PMID: [39166365](https://pubmed.ncbi.nlm.nih.gov/39166365/)

[^lin2025]: Lin TL, Fan YH, Fan KS, Juan CK, Chen YJ, Wu CY. Dupilumab impact on psychiatric and sleep disorder risk reduction in atopic dermatitis: A population-based cohort study. *Ann Allergy Asthma Immunol*. 2025;134(3):333-340.e6. doi:[10.1016/j.anai.2024.11.016](https://doi.org/10.1016/j.anai.2024.11.016) / PMID: [39613228](https://pubmed.ncbi.nlm.nih.gov/39613228/)

### その他の関連総説（本文では引用していないが、参考になるもの）

- Ma X, Chen Z, Anstey A, Wan P, Deng D. The Interplay Between Pediatric Atopic Dermatitis and Neurodevelopmental Disorders: Emerging Evidence, Mechanistic Insights, and Clinical Implications. *Int J Mol Sci*. 2026;27(20):9270. doi:[10.3390/ijms27209270](https://doi.org/10.3390/ijms27209270) / PMID: [42942038](https://pubmed.ncbi.nlm.nih.gov/42942038/)
- Zhao Q, Liang Y, Liu Y, et al. Atopic dermatitis and attention-deficit/hyperactivity disorder comorbidity in children and adolescents: Epidemiology, mechanisms, and clinical management. *Pediatr Investig*. 2026（オンライン先行公開）. doi:[10.1002/ped4.70083](https://doi.org/10.1002/ped4.70083) / PMID: [42668711](https://pubmed.ncbi.nlm.nih.gov/42668711/)
- Zhou Y, Sun Y, Hu W, et al. The potential of targeted IL-4 therapy for the comorbidity of atopic dermatitis and attention-deficit/hyperactivity disorder in children via the skin-brain axis. *Front Allergy*. 2026;7:1887240. doi:[10.3389/falgy.2026.1887240](https://doi.org/10.3389/falgy.2026.1887240) / PMID: [42500597](https://pubmed.ncbi.nlm.nih.gov/42500597/)
- Artusa S, Mazzuca G, Piacentini G, et al. Paediatric Atopic Dermatitis: The Unexpected Impact on Life with a Specific Look at the Molecular Level. *Int J Mol Sci*. 2024;25(9):4778. doi:[10.3390/ijms25094778](https://doi.org/10.3390/ijms25094778) / PMID: [38731996](https://pubmed.ncbi.nlm.nih.gov/38731996/)（IL-31を含むサイトカインと、睡眠・注意・学習への影響を論じた総説）
