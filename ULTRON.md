C:\Users\OMER\OpenUltron>type "%USERPROFILE%\Downloads\16122026_GEMINI.md"
# ARFEZ AI v7.0 ÔÇö GEMINI N─░HA─░ SENTEZ VE KARAR DESTEK RAPORU (`16122026_GEMINI.md`)

## 1. Ajan Kimli─şi, Rol ve Dosya Kimli─şi
- **Ajan / Rol:** `Gemini` (`agent_id: A5_GEMINI` | A┼şama 7: Nihai Sentez ve Karar Destek Uzman─▒ ÔÇö `OPERATIONAL_MULTI_AGENT`)
- **Hedef Dosya:** `16122026_GEMINI.md` *(Yerel ├ğal─▒┼şma alan─▒na yaz─▒lm─▒┼şt─▒r; GitHub yazma eri┼şimi/token bulunmad─▒─ş─▒ndan `write_capability: LOCAL_WORKSPACE_ONLY` ÔÇö depoya push edilmemi┼ştir)*
- **Mimari / `AK-10` Notu:** `OPERATIONAL_MULTI_AGENT` ak─▒┼ş─▒ yaln─▒zca operasyonel prompt senkronizasyonudur; `ARFEZ_AI_v7.0.md` ana ┼şartnamesini ve depodaki `0 .py` (`RUNTIME_UNVERIFIED`) uygulama durumunu de─şi┼ştirmez.

## 2. Ba─şlay─▒c─▒ ┼Şartname S├╝r├╝m├╝, Dosya Kimli─şi, Normatif Hiyerar┼şi ve ├çal─▒┼şma Modu Beyan─▒
- **Do─şrulanm─▒┼ş Ba─şlay─▒c─▒ Kaynak:** `ARFEZ_AI_v7.0.md` *(Kanonik: `https://github.com/ArfezAI/ARFEZ_AI_v6.2.1_FINAL/blob/main/ARFEZ_AI_v7.0.md`, Blob SHA: `c35f106f2deb05b1498ce7d619b1e1e5d04ad4de`, 11.573 sat─▒r / 971.731 bayt; yerel ┼şablondaki eski `ARFEZ_AI_v7.0.md` yerine GitHub g├╝ncel s├╝r├╝m├╝ do─şrulanm─▒┼şt─▒r)*
- **S├╝r├╝m ─░├ğ Referans─▒:** `DOCUMENT_VERSION = 7.0 / 2026-12-11` + `EK-F config/thresholds.yaml v6.2.1-REV-D`
- **Normatif Katman (`Y├Ânetici ├ûzeti Madde 5`):** `KISIM VI (B├Âl├╝m 74ÔÇô87)` + `EK-F` + onayl─▒ `EK-J / EK-M`; `EK-G` prototip; `EK-E [E.2.5.3, E.3.1, E.3.2, E.5] / EK-H / EK-I..O` bilgilendirici (`E.2.5.3` hari├ğ `E.1ÔÇôE.2.6` ve `E.4` tarihsel); `KISIM IÔÇôV / EK-A..D` tarihsel; `AK-01..AK-10` ve `ODR-01..ODR-12` pasif/ertelenmi┼ş.
- **├çal─▒┼şma Modu (`workflow_mode`):** `OPERATIONAL_MULTI_AGENT` *(Aktif s─▒ra: `A0 [Google AI_3] ÔåÆ A1 [Google AI_1] ÔåÆ A2 [Google AI_2] ÔåÆ A3 [Google AI_4] ÔåÆ A4 [Google AI_5] ÔåÆ A0 [Google AI_3 ├çapraz Denetim] ÔåÆ A5 [Gemini] ÔåÆ A0 [Google AI_3 Son Denetim]`)*

## 3. Zaman Damgalar─▒ ve Oturum Kimlikleri
- **`analysis_id`:** `ARFEZ-20261216-0755Z-01` | **`session_id`:** `SES-20261216-16122026-V70`
- **`decision_time`:** `2026-12-16T07:55:19Z` (`2026-12-16 02:55:19 ET` / `2026-12-16 10:55:19 TRT`)
- **`asof_date`:** `2026-12-14` *(tamamlanm─▒┼ş son ABD EOD bar─▒; `2026-12-15` Yahoo bar─▒ `close: None` d├Ând├╝rm├╝┼şt├╝r)* | **`data_timestamp`:** `2026-12-14T21:00:00Z` *(SEC EDGAR PIT bildirimleri `<= 2026-12-15T22:14:44Z <= decision_time_utc` dahil)*

## 4. ├çal─▒┼şma Modlar─▒, 8 G├╝venlik Kilidi ve Kalibrasyon / ├ûn Onay Durumu
- **`workflow_mode`:** `OPERATIONAL_MULTI_AGENT` | **`execution_mode`:** `MANUAL_PORTFOLIO` | **`data_mode`:** `EOD`
- **`calibration_mode` (`┬ğ75.2ÔÇô75.4`):** `COLD_START` *(kan─▒t durumu: `UNVERIFIED_DEFAULT_COLD_START` ÔÇö s─▒f─▒r kapal─▒ OOS i┼şlem, s─▒f─▒r ├╝retim backtesti, `MODEL_NOT_IMPLEMENTED`)*
- **8 De─şi┼şmez Kilit (`ARFEZ_AI_v7.0`):** `LIVE_EXECUTION_ALLOWED=false`, `AUTO_EXECUTE_DEFAULT=false`, `PHASE_1_CORE_ONLY=true`, `ENABLE_PYRAMIDING=false`, `ENABLE_ASYMMETRIC_TPSL=false`, `ENABLE_CAPITAL_ROTATION=false`, `ENABLE_S_VOLUME_INST=false`, `ENABLE_S_VALUATION=false`
- **4 Aktif Faz-1 Bayra─ş─▒ & 3 Ayr─▒ Sistem Parametresi:** `ENABLE_PORTFOLIO_STATE_STORE=true`, `ENABLE_CHANDELIER_EXIT=true`, `ENABLE_PROFIT_FLOOR=true`, `ENABLE_TRIM_COOLDOWN=true` | `KELLY_ENABLED=false`, `L2_L3_DATA_AVAILABLE=false`, `CASH_DEFAULT="T-BILL_4W"` (`cash_classification_only: true`, `actual_bond_purchase: false`)
- **`A0 (Google AI_3)` A┼şama-6 ├ûn Onay Durumu:** **`READY_WITH_LIMITATIONS`** (`16122026_GOOGLE_AI_3_CAPRAZDENETCI.md` `hard_blocks_for_a5`: a├ğ─▒k ABD pozisyonlar─▒ en fazla `HOLD`, uygun adaylar `WAIT`, evren d─▒┼ş─▒ 18 sembol `REJECT`; `BUY_CANDIDATE`, `TRIM_*`, `EXIT` veya say─▒sal `Q_final`/`Exit_Risk_Score` ├╝retimi yasakt─▒r).

## 5. K├╝resel Piyasa Rejimi, Siyah Ku─şu Kriterleri, `macro_quality_status` ve `macro_context_status`
- **Ana Piyasa Rejimi (`┬ğ76.10A`, `38.3`):** **`HIGH_VOLATILITY`** *(Kademe ├Ânceli─şi: `CRISIS_STRESS > RISK_OFF > HIGH_VOLATILITY > TRANSITION > RISK_ON / NEUTRAL`)*
  - **Siyah Ku─şu / `CRISIS_STRESS` Kontrol├╝ (`>=2` kriter gerekir ÔåÆ `0/4`):** `VIX = 24.61 < 40`, 1G `VIX` art─▒┼ş─▒ `+%5.85 < +30%`, `SPY` 1G getiri sert ├ğ├Âk├╝┼ş (`<= -%3.5`) yok, `HY OAS` ikincil kaynak `~%3.85 < %6.00` ÔåÆ **`CRISIS_STRESS` aktif de─şil**.
  - **`HIGH_VOLATILITY` Tetikleyicileri (`TAMAM`):** `CBOE VIX` ard─▒┼ş─▒k 2 EOD g├╝n├╝ `[22, 40]` band─▒nda (`12-11: 23.25`, `12-14: 24.61`; `252G medyan = 17.485`) VE `SPY ATR14 / Close = %1.872 > P80 (%1.402)` + `SPY ($697.43) < SMA50 ($747.47) & < SMA200 ($735.39)` + `DX-Y.NYB = 105.92 (z_20d > +2¤â)`. `RISK_OFF` ise `VIX <= 25` ve `NH-NL` eksikli─şi nedeniyle kesin do─şrulanamad─▒─ş─▒ndan **`HIGH_VOLATILITY`** atanm─▒┼şt─▒r.
- **`macro_quality_status` (`7` etiket):** **`MISSING`** *(CBOE `VIX_History.csv` ve US Treasury g├╝nl├╝k e─şri `VALID`; ancak `NH-NL`, `%>50SMA`, `%>200SMA` piyasa geni┼şli─şi ve CBOE `totalpc.csv` `MISSING`, FRED `BAMLH0A0HYM2` 252G CSV serisi ortamda zaman a┼ş─▒m─▒na u─şrad─▒─ş─▒ndan `VALID` kabul edilmez)*.
- **`macro_context_status` (`INDPRO / PAYEMS / CPI`):** **`WARNING`**
  - **FOMC (`2026-12-09`):** Politika faizi `+25 bps` art─▒┼şla **`%4.00ÔÇô%4.25`** band─▒na ├ğekildi (`12ÔÇô0` oy).
  - **BLS CPI (`Kas─▒m 2026`, yay─▒n `2026-12-10T13:30Z`):** Man┼şet `-0.1% MoM` / **`%3.7 YoY`**; ├çekirdek `+0.2% MoM` / **`%2.9 YoY`**.
  - **BLS ─░stihdam (`Kas─▒m 2026`, yay─▒n `2026-12-04T13:30Z`):** Tar─▒m d─▒┼ş─▒ istihdam `-6.000` (Eyl├╝lÔÇôEkim toplam `-78.000` revizyon), i┼şsizlik `%4.0`.
  - **Fed G.17 Sanayi ├£retimi (`WARNING` nedeni):** Kas─▒m 2026 G.17 yay─▒n─▒ **`2026-12-16 14:15Z`** (`> decision_time_utc 07:55:19Z`) oldu─şundan PIT-ge├ğerli son veri Ekim 2026 (`-0.4% MoM`, kapasite kullan─▒m─▒ `~%76.4`) olup FRED makine-okur CSV u├ğ noktalar─▒ ortamda zaman a┼ş─▒m─▒na u─şram─▒┼şt─▒r.

## 6. Makroekonomik Ko┼şullar, ├çapraz-Varl─▒k G├Âr├╝n├╝m├╝ ve `┬ğ78.6` / `┬ğ78A.6` Skorlar─▒
> **B├Âl├╝m 74.4 & ┬ğ78A.6 (`P0-05`) Kural─▒:** Do─şrulanm─▒┼ş ├╝retim Python/SQL motoru ├ğal─▒┼şmad─▒─ş─▒ndan (`RUNTIME_UNVERIFIED`) ve `macro_quality_status = MISSING` (`NH-NL` yok; FRED `BAMLH0A0HYM2` 252G `med/IQR` yok) oldu─şundan normatif nihai skorlar **`null` (`NOT_COMPUTED`)** b─▒rak─▒lm─▒┼şt─▒r; eksik Boolean modifikat├Ârler asla `False` say─▒lmaz.

| Bile┼şen / Fakt├Âr | A─ş─▒rl─▒k (`w`) | Do─şrulanm─▒┼ş PIT Girdileri (`asof_date = 2026-12-14`) | Ara / K─▒smi Tan─▒ Hesab─▒ (`┬ğ78.6` / `┬ğ78A.6`) | Kanonik Motor Skoru | Kalite & Blokaj Durumu |
|---|---:|---|---|---:|---|
| **`S_macro_regime` (`┬ğ78.6`)** | `0.13` | `VIX = 24.61` (`252G med 17.485`), `US 10Y = %4.86`, `2Y = %4.72` (`+14 bps`), `HY OAS` ikincil `~%3.85` (252G CSV yok) | `s_vix = -0.3073`, `s_curve = +0.0933`, `s_hy = NOT_COMPUTED` | **`null`** | **`NOT_COMPUTED / RUNTIME_UNVERIFIED`** *(FRED 252G IQR `MISSING`)* |
| **`S_cross_asset` (`┬ğ78.6`)** | `0.08` | `SPY = $697.43` (`R20d -%7.55`), `RSP = $210.23` (`R20d -%4.94`), `DXY = 105.92` (`z20 = +2.024/+2.077/+2.36`), `breadth_pct = MISSING` | `s_eqw = +0.6535`, `s_dxy = -0.8097` *(DXY >+2¤â)*, `s_breadth = MISSING` | **`null`** | **`NOT_COMPUTED / WAIT("DATA_QUALITY")`** *(`breadth_pct` eksik)* |
| **`S_Regime` (`┬ğ78A.6`, SAT)** | `0.16129` *(norm)* | Taban `HIGH_VOLATILITY = 50`; `VIX<=25` (`+0`), `^GSPC 6984.58 < SMA50 7494.91` (`+5`), `DXY >+2¤â` (`+10`), **`NH-NL = MISSING`** | `P0-05` gere─şi `macro_quality_status = MISSING` iken sessiz `False` yasakt─▒r | **`null`** | **`BLOCKED`** *(`REGIME_MACRO_DATA_MISSING_BLOCKED`)* |

## 7. Sekt├Âr, Alt-Sekt├Âr ve Rekabet G├Âr├╝n├╝m├╝ (`B├Âl├╝m 78.7` ÔÇö `S_sector`, `w = 0.09`)
- **GICS Sekt├Âr ETF 60G G├Âreceli Performans (`SPY R_60d = -8.44%`, `2026-12-14`):** `XLV +5.94%` (Savunma lideri), `XLY +3.96%`, `XLU +2.55%`, `XLC -1.77%`, `XLB -1.78%`, `XLF -3.94%`, `XLI -4.48%`, **`XLK -19.20%`** (Teknoloji sert geride). T├╝m 25 sembolda GICS sekt├Âr medyan `OpMargin_sector_median / MAD` serisi mevcut olmad─▒─ş─▒ndan kanonik **`S_sector = null` (`NOT_COMPUTED / RUNTIME_UNVERIFIED`)** b─▒rak─▒lm─▒┼şt─▒r.

| Sembol | GICS Sekt├Âr & ETF | `Stock R_60d` | `ETF R_60d` | `Stock - ETF` (`60G`) | Kanonik `S_sector` (`┬ğ78.7`) |
|---|---|---:|---:|---:|---|
| **GOOGL** | Communication Services (`XLC`) | `-23.73%` | `-1.77%` | `-21.96%` | **`null` (`NOT_COMPUTED`)** *(sekt├Âr medyan/MAD eksik)* |
| **META** | Communication Services (`XLC`) | `-0.99%` | `-1.77%` | `+0.78%` | **`null` (`NOT_COMPUTED`)** *(sekt├Âr medyan/MAD eksik)* |
| **SKHY** | Information Technology (`XLK`) | `-33.79%` | `-19.20%` | `-14.59%` | **`null` (`NOT_COMPUTED`)** *(sekt├Âr medyan/MAD eksik)* |
| **MU** | Information Technology (`XLK`) | `-27.19%` | `-19.20%` | `-7.98%` | **`null` (`NOT_COMPUTED`)** *(sekt├Âr medyan/MAD eksik)* |
| **CRM** | Information Technology (`XLK`) | `-30.86%` | `-19.20%` | `-11.66%` | **`null` (`NOT_COMPUTED`)** *(sekt├Âr medyan/MAD eksik)* |
| **COF** | Financials (`XLF`) | `-16.94%` | `-3.94%` | `-13.00%` | **`null` (`NOT_COMPUTED`)** *(sekt├Âr medyan/MAD eksik)* |
| **ETR** | Utilities (`XLU`) | `-1.54%` | `+2.55%` | `-4.09%` | **`null` (`NOT_COMPUTED`)** *(sekt├Âr medyan/MAD eksik)* |
| **LNT** | Utilities (`XLU`) | `+6.42%` | `+2.55%` | `+3.86%` | **`null` (`NOT_COMPUTED`)** *(sekt├Âr medyan/MAD eksik)* |
| **INTC** | Information Technology (`XLK`) | `-52.25%` | `-19.20%` | `-33.04%` | **`null` (`NOT_COMPUTED`)** *(sekt├Âr medyan/MAD eksik)* |
| **XEL** | Utilities (`XLU`) | `+6.47%` | `+2.55%` | `+3.92%` | **`null` (`NOT_COMPUTED`)** *(sekt├Âr medyan/MAD eksik)* |
| **MCHP** | Information Technology (`XLK`) | `-22.67%` | `-19.20%` | `-3.47%` | **`null` (`NOT_COMPUTED`)** *(sekt├Âr medyan/MAD eksik)* |
| **AEE** | Utilities (`XLU`) | `+3.47%` | `+2.55%` | `+0.92%` | **`null` (`NOT_COMPUTED`)** *(sekt├Âr medyan/MAD eksik)* |
| **CG** | Financials (`XLF`) | `-11.05%` | `-3.94%` | `-7.11%` | **`null` (`NOT_COMPUTED`)** *(sekt├Âr medyan/MAD eksik)* |
| **TTMI** | Information Technology (`XLK`) | `-49.18%` | `-19.20%` | `-29.98%` | **`null` (`NOT_COMPUTED`)** *(sekt├Âr medyan/MAD eksik)* |
| **BGC** | Financials (`XLF`) | `-10.88%` | `-3.94%` | `-6.95%` | **`null` (`NOT_COMPUTED`)** *(sekt├Âr medyan/MAD eksik)* |
| **CENX** | Materials (`XLB`) | `-31.07%` | `-1.78%` | `-29.29%` | **`null` (`NOT_COMPUTED`)** *(sekt├Âr medyan/MAD eksik)* |
| **SONO** | Consumer Discretionary (`XLY`) | `+18.29%` | `+3.96%` | `+14.32%` | **`null` (`NOT_COMPUTED`)** *(sekt├Âr medyan/MAD eksik)* |
| **RUN** | Industrials (`XLI`) | `-16.88%` | `-4.48%` | `-12.40%` | **`null` (`NOT_COMPUTED`)** *(sekt├Âr medyan/MAD eksik)* |
| **VRNS** | Information Technology (`XLK`) | `+4.50%` | `-19.20%` | `+23.70%` | **`null` (`NOT_COMPUTED`)** *(sekt├Âr medyan/MAD eksik)* |
| **SYNA** | Information Technology (`XLK`) | `+24.58%` | `-19.20%` | `+43.79%` | **`null` (`NOT_COMPUTED`)** *(sekt├Âr medyan/MAD eksik)* |
| **PAYO** | Financials (`XLF`) | `+0.84%` | `-3.94%` | `+4.78%` | **`null` (`NOT_COMPUTED`)** *(sekt├Âr medyan/MAD eksik)* |
| **CRWV** | Information Technology (`XLK`) | `-51.39%` | `-19.20%` | `-32.19%` | **`null` (`NOT_COMPUTED`)** *(sekt├Âr medyan/MAD eksik)* |
| **GLXY** | Financials (`XLF`) | `-63.87%` | `-3.94%` | `-59.93%` | **`null` (`NOT_COMPUTED`)** *(sekt├Âr medyan/MAD eksik)* |
| **TPG** | Financials (`XLF`) | `-7.12%` | `-3.94%` | `-3.18%` | **`null` (`NOT_COMPUTED`)** *(sekt├Âr medyan/MAD eksik)* |
| **ABCL** | Health Care (`XLV`) | `-14.33%` | `+5.94%` | `-20.28%` | **`null` (`NOT_COMPUTED`)** *(sekt├Âr medyan/MAD eksik)* |

## 8. Girdi/Ajan Dosya Kontrol├╝, ─░sim Standard─▒ ve `A4 (GOOGLE AI_5)` Ba─ş─▒ms─▒z Risk Denetim Modu
| Ajan / Rol | Kanonik Dosya Ad─▒ (`PORMPT_GEMINI`) | Depodaki Ger├ğek Dosya Ad─▒ | Dosya Durumu & ─░sim Standard─▒ |
|---|---|---|---|
| `A0` (Koordinat├Âr & A┼şama-6) | `16122026_GOOGLE_AI_3.md` | `16122026_GOOGLE_AI_3_KOORDINATOR.md` & `_CAPRAZDENETCI.md` | `FOUND` (`NAMING_STANDARD_DEVIATION`) |
| `A1` (Temel & Olaylar) | `16122026_GOOGLE.md` | `16122026_GOOGLE_AI_1.md` | `FOUND` (`NAMING_STANDARD_DEVIATION`) |
| `A2` (De─şerleme & EDGE) | `16122026_GOOGLE_2.md` | `16122026_GOOGLE_AI_2.md` | `FOUND` (`NAMING_STANDARD_DEVIATION`) |
| `A3` (Teknik & Stop) | `16122026_GOOGLE_AI_4.md` | `16122026_GOOGLE_AI_4.md` | `FOUND` (`STANDARD_OK`) |
| `A4` (Risk & Mutabakat) | `16122026_GOOGLE_AI_5.md` | `16122026_GOOGLE_AI_5.md` | `FOUND` (`STANDARD_OK`; JSON ge├ğerli, dosya sonunda eksik kapatma ` ``` ` fark edildi) |
- **Oturum Uyumu:** T├╝m 6 dosyada `analysis_id = ARFEZ-20261216-0755Z-01`, `session_id = SES-20261216-16122026-V70` ve `asof_date = 2026-12-14` birebir e┼şle┼şti─şinden durum **`NAMING_STANDARD_DEVIATION`** (*`CONFLICT` de─şil*) olarak kilitlenmi┼ştir.
- **`A4 (GOOGLE AI_5)` Risk Denetimi & Sa─şlay─▒c─▒ Ba─ş─▒ms─▒zl─▒─ş─▒ (`ODR-12`):** `audit_mode_a4 = BLIND_AUDIT_EXECUTED`, **`independent_verification_status = NOT_INDEPENDENTLY_VERIFIED`** *(A0ÔÇôA5 t├╝m ajanlar Google sa─şlay─▒c─▒ ailesindedir; `SOURCE_CONSISTENCY_REVIEW` + `SPEC_COMPLIANCE_REVIEW` uyguland─▒)*. A4 vetolar─▒ (`RECONCILIATION_REQUIRED`, `Q_final = null`, `Kill Switch BLOCKED_BY_RECONCILIATION`) A5 taraf─▒ndan a┼ş─▒lmam─▒┼şt─▒r.

## 9. Kaynak / Ajan ├çeli┼şkileri, `SPEC_CONFLICT` Kay─▒tlar─▒ ve ├ç├Âz├╝m Hiyerar┼şisi
> *Tek-Ana-Yer: 1) Normatif ┼Şartname (`KISIM VI + EK-F + onayl─▒ EK-J/EK-M`) > 2) Katman-1 Kaynak > 3) PIT (`available_at <= decision_time`) > 4) Alan Otoritesi & `A4/A0` Veto > 5) Muhafazak├ór Taraf.*

| Kaynak / Konu | Tespit Edilen ├çeli┼şki veya `SPEC_CONFLICT` | Ba─şlay─▒c─▒ ┼Şartname H├╝km├╝ & ├ç├Âz├╝m |
|---|---|---|
| `B├Âl├╝m 76.5 vs 80` (`WEEKLY_LOSS_STRUCTURAL = -0.10`) | `76.5` `-10%` haftal─▒k zarar tetikleyicisi yazarken `80` ge├ği┼ş tablosunda otomatik Kill Switch ge├ği┼ş kural─▒ yoktur. | **`SPEC_CONFLICT` korunur**; haftal─▒k zarar otomatik Kill Switch ge├ği┼şi say─▒lmad─▒. |
| `B├Âl├╝m 79.1/79.2 vs EK-F / 79B.1` (`Spread_avg`) | `0.10 * mean((H-L)/C)` ile `1.0 * (H-L)/C` aras─▒nda `10├ù` spread fark─▒ mevcuttur. | **`SPEC_CONFLICT` korunur**; `INFERRED` spread NBBO say─▒lmad─▒, `c_norm_ex_comm` iki bant notuyla raporland─▒. |
| `B├Âl├╝m 77 Ad─▒m 10 vs 79B.2` (`0.002` EDGE) | `P50_net > 0` ile `P50_net >= 0.002` aras─▒nda `0 <= P50_net < 0.002` ├ğeli┼şkisi vard─▒r. | **`SPEC_CONFLICT` korunur**; zaten `P50_net = NOT_COMPUTABLE` (`COLD_START`). |
| `B├Âl├╝m 76.9 vs EK-O.1.4` (`QualityEnum`) | `76.9` `7` etiket (`UNKNOWN` dahil), `EK-O.1.4` `6` etiket tan─▒mlar. | **`SPEC_CONFLICT` korunur**; `UNKNOWN` yaln─▒z global/makro istisnalar─▒nda tutulup `field_quality` alanlar─▒na atanmad─▒. |
| `B├Âl├╝m 76.9 vs 78.3` (`<= 0` & `Cash Runway`) | Negatif `EPS/FCF` kural─▒ ile `Cash Runway` form├╝l (`y─▒l`) vs metin (`ay`) birim ├ğeli┼şkisi + `78.8` `age_days` (`first_published` vs `available_at`). | **`SPEC_CONFLICT` korunur**; negatif veriler `78.3` sekt├Âr adapt├Âr├╝ne al─▒nd─▒, `Cash Runway` ham y─▒l (`y`) cinsinden b─▒rak─▒ld─▒. |
| `B├Âl├╝m E.5 (14 madde)` & `79.1` `Stop_ATR` ├çarpan─▒ | `SAT` alt motorlar─▒ i├ğin `14` ├ğ├Âz├╝m bekleyen `E.5` ├ğeli┼şkisi + `79.1` `low/mid/high_vol` s─▒n─▒rlar─▒n─▒n normatif yoklu─şu. | **`OWNER_DECISION_REQUIRED` / `Stop_ATR = null`**, `Exit_Risk_Score = null`. |
| `A0/A4`: Portf├Ây Maliyet Birimi & `16.12` Canl─▒ vs `12-14` EOD | Kullan─▒c─▒n─▒n `$297 / $198 / $198` (`16.11` OHLCV aral─▒─ş─▒yla ├ğeli┼şir) ve `16.12 10:44 TRT` g├Âr├╝nt├╝s├╝ (`$2,113.40`) vs `12-14 EOD` (`$1,849.59` ABD / `~$2,119.62` ASELS dahil) + `79A.4` kesirli lot (`floor`). | **`CONFLICT_USER_VS_A0_PORTFOLIO` / `BLOCKED_BY_RECONCILIATION`**; t├╝m a├ğ─▒k ABD pozisyonlar─▒ `HOLD` kilidinde tutulur. |
| `A1 vs A2` SEC Birincil D├╝zeltmeleri | `CRWV` borcu (`$17.31B` Q1 ÔåÆ `$46.87B` Q3 `htm`), `GOOGL` gelir (FY24 ÔåÆ FY25/TTM) & KV yat─▒r─▒mlar (`+$208.77B`), `META` (`+$71.23B`), `VRNS/SYNA/PAYO` gizli M&A s├Âzle┼şmeleri, `CRM` Finnhub tarih ├ğeli┼şkisi. | **Katman-1 (`SEC EDGAR`) & `A2` alan otoritesi ├╝st├╝nl├╝─ş├╝** gere─şi A2 birincil SEC de─şerleri esas al─▒nd─▒. |
| `A3 vs A4` (`ABCL stop_struct`) & `DXY z_20d` | `ABCL` yap─▒sal stopu `A3`'te **`$9.5259`** (`N=5` `2026-11-20` pivotu), `A4` tablosunda `$10.2233`; `DXY z_20d` A3'te `+2.36`, Python ├Ârneklem/pop├╝lasyon `+2.0242/+2.0768`. | **Alan otoritesi (`A3` teknik/stop)** gere─şi `ABCL` i├ğin `$9.5259` esas al─▒nd─▒; `DXY` her iki hesapta `>+2¤â` tetikleyicisini do─şrular. |

## 10. Aday Hisseler ve Evren De─şerlendirmesi (`B├Âl├╝m 77` 14 Ad─▒m ÔåÆ `AL / BEKLE / RED`)
### A. 22 Uygun ├çekirdek ─░zleme Aday─▒ (`WAIT` ÔÇö `BUY_CANDIDATE = 0`)

| Sembol | Evren (`76.7`) & `76.8` | PIT & `76.9` Kalite | `W-2026-11-B` (`G / H / Val`) & `s_tech` | `78.5` & EDGE (`P50_net`) | `A4` `Q_final` Kap─▒s─▒ (`Corr / Single7%`) | Nihai Karar & Dayana─ş─▒ |
|---|---|---|---|---|---|---|
| **MU** (`$739.65`) | `VALID_CORE` / `76.8` BLACKOUT (`17.12 AMC`, T-1G) | `PIT_OK` / `S_news=NOT_COMPUTED` | `G:+1.000 H:+1.000 V:-1.000` / `s_tech=0.2005` | `NOT_AVAILABLE` (`COLD_START`) | `Q_final=null` (¤ü=0.9115 (`0`), S7=0, stop_str=$650.18) | **`WAIT` (`COLD_START_LOCK, DATA_QUALITY, EVENT_OR_REGIME_LOCK`)** |
| **CRM** (`$164.50`) | `VALID_CORE` / `76.8` Temiz | `PIT_OK` / `S_news=NOT_COMPUTED` | `G:+0.026 H:0.000 V:+1.000` / `s_tech=-0.3717` | `NOT_AVAILABLE` (`COLD_START`) | `Q_final=null` (¤ü=0.2397 (`NO_CORR_CAP`), S7=0, stop_str=$154.33) | **`WAIT` (`COLD_START_LOCK, DATA_QUALITY, POSITION_NOT_FEASIBLE`)** |
| **COF** (`$168.14`) | `VALID_CORE` / `76.8` Temiz | `PIT_OK` / `S_news=NOT_COMPUTED` | `G:-0.265 H:+1.000 V:+0.981` / `s_tech=-0.9841` | `NOT_AVAILABLE` (`COLD_START`) | `Q_final=null` (¤ü=0.2646 (`NO_CORR_CAP`), S7=0, stop_str=K─▒r─▒k (`INVALID_STRUCTURAL_STOP`)) | **`WAIT` (`COLD_START_LOCK, DATA_QUALITY, INVALID_STRUCTURAL_STOP_ABOVE_ENTRY`)** |
| **ETR** (`$100.44`) | `VALID_CORE` / `76.8` Temiz | `PIT_OK` / `S_news=NOT_COMPUTED` | `G:N/A H:-1.000 V:NOT_COMPUTED` / `s_tech=-0.9284` | `NOT_AVAILABLE` (`COLD_START`) | `Q_final=null` (¤ü=0.2328 (`NO_CORR_CAP`), S7=1, stop_str=$96.42) | **`WAIT` (`COLD_START_LOCK, DATA_QUALITY, RECONCILIATION_REQUIRED`)** |
| **LNT** (`$69.82`) | `VALID_CORE` / `76.8` Temiz | `PIT_OK` / `S_news=NOT_COMPUTED` | `G:N/A H:-1.000 V:NOT_COMPUTED` / `s_tech=-0.5834` | `NOT_AVAILABLE` (`COLD_START`) | `Q_final=null` (¤ü=-0.0916 (`NO_CORR_CAP`), S7=1, stop_str=$62.19) | **`WAIT` (`COLD_START_LOCK, DATA_QUALITY, RECONCILIATION_REQUIRED`)** |
| **INTC** (`$51.86`) | `VALID_CORE` / `76.8` Temiz | `PIT_OK` / `S_news=NOT_COMPUTED` | `G:+0.494 H:-1.000 V:-1.000` / `s_tech=-0.5803` | `NOT_AVAILABLE` (`COLD_START`) | `Q_final=null` (¤ü=0.7504 (`50PCT_REDUCE_DIAG`), S7=2, stop_str=$48.90) | **`WAIT` (`COLD_START_LOCK, DATA_QUALITY, CORR_50PCT_REDUCE_0_7504`)** |
| **XEL** (`$76.98`) | `VALID_CORE` / `76.8` Temiz | `PIT_OK` / `S_news=NOT_COMPUTED` | `G:N/A H:-1.000 V:NOT_COMPUTED` / `s_tech=-0.5734` | `NOT_AVAILABLE` (`COLD_START`) | `Q_final=null` (¤ü=-0.0631 (`NO_CORR_CAP`), S7=1, stop_str=$68.34) | **`WAIT` (`COLD_START_LOCK, DATA_QUALITY, RECONCILIATION_REQUIRED`)** |
| **MCHP** (`$56.66`) | `VALID_CORE` / `76.8` Temiz | `PIT_OK` / `S_news=NOT_COMPUTED` | `G:+0.786 H:-1.000 V:-1.000` / `s_tech=-0.5549` | `NOT_AVAILABLE` (`COLD_START`) | `Q_final=null` (¤ü=0.7261 (`NO_CORR_CAP`), S7=2, stop_str=$53.14) | **`WAIT` (`COLD_START_LOCK, DATA_QUALITY, RECONCILIATION_REQUIRED`)** |
| **AEE** (`$105.78`) | `VALID_CORE` / `76.8` Temiz | `PIT_OK` / `S_news=NOT_COMPUTED` | `G:N/A H:-1.000 V:NOT_COMPUTED` / `s_tech=-0.3287` | `NOT_AVAILABLE` (`COLD_START`) | `Q_final=null` (¤ü=-0.0888 (`NO_CORR_CAP`), S7=1, stop_str=$97.65) | **`WAIT` (`COLD_START_LOCK, DATA_QUALITY, RECONCILIATION_REQUIRED`)** |
| **CG** (`$35.67`) | `VALID_CORE` / `76.8` Temiz | `PIT_OK` / `S_news=NOT_COMPUTED` | `G:-1.000 H:N/A V:NOT_APPL` / `s_tech=-0.9043` | `NOT_AVAILABLE` (`COLD_START`) | `Q_final=null` (¤ü=0.4352 (`NO_CORR_CAP`), S7=3, stop_str=$35.23) | **`WAIT` (`COLD_START_LOCK, DATA_QUALITY, RECONCILIATION_REQUIRED`)** |
| **TTMI** (`$59.95`) | `VALID_CORE` / `76.8` Temiz | `PIT_OK` / `S_news=NOT_COMPUTED` | `G:+1.000 H:0.000 V:-1.000` / `s_tech=-0.5591` | `NOT_AVAILABLE` (`COLD_START`) | `Q_final=null` (¤ü=0.8301 (`50PCT_REDUCE_DIAG`), S7=2, stop_str=$52.36) | **`WAIT` (`COLD_START_LOCK, DATA_QUALITY, CORR_50PCT_REDUCE_0_8301`)** |
| **BGC** (`$10.89`) | `VALID_CORE` / `76.8` Temiz | `PIT_OK` / `S_news=NOT_COMPUTED` | `G:+0.425 H:N/A V:NOT_APPL` / `s_tech=-0.2533` | `NOT_AVAILABLE` (`COLD_START`) | `Q_final=null` (¤ü=0.3725 (`NO_CORR_CAP`), S7=11, stop_str=$10.21) | **`WAIT` (`COLD_START_LOCK, DATA_QUALITY, RECONCILIATION_REQUIRED`)** |
| **CENX** (`$26.89`) | `VALID_CORE` / `76.8` Temiz | `PIT_OK` / `S_news=NOT_COMPUTED` | `G:N/A H:+1.000 V:-1.000` / `s_tech=-0.9062` | `NOT_AVAILABLE` (`COLD_START`) | `Q_final=null` (¤ü=0.6698 (`NO_CORR_CAP`), S7=4, stop_str=K─▒r─▒k (`INVALID_STRUCTURAL_STOP`)) | **`WAIT` (`COLD_START_LOCK, DATA_QUALITY, INVALID_STRUCTURAL_STOP_ABOVE_ENTRY`)** |
| **SONO** (`$18.37`) | `VALID_CORE` / `76.8` Temiz | `PIT_OK` / `S_news=NOT_COMPUTED` | `G:+0.171 H:+1.000 V:-0.915` / `s_tech=0.4136` | `NOT_AVAILABLE` (`COLD_START`) | `Q_final=null` (¤ü=0.3959 (`NO_CORR_CAP`), S7=7, stop_str=$13.93) | **`WAIT` (`COLD_START_LOCK, DATA_QUALITY, RECONCILIATION_REQUIRED`)** |
| **RUN** (`$7.09`) | `VALID_CORE` / `76.8` Temiz | `PIT_OK` / `S_news=NOT_COMPUTED` | `G:+1.000 H:-1.000 V:-1.000` / `s_tech=-0.4351` | `NOT_AVAILABLE` (`COLD_START`) | `Q_final=null` (¤ü=0.1513 (`NO_CORR_CAP`), S7=18, stop_str=$6.36) | **`WAIT` (`COLD_START_LOCK, DATA_QUALITY, RECONCILIATION_REQUIRED`)** |
| **VRNS** (`$49.70`) | `VALID_CORE` / `76.8` Temiz | `PIT_OK` / `S_news=NOT_COMPUTED` | `G:N/A H:-1.000 V:NOT_COMPUTED` / `s_tech=0.4382` | `NOT_AVAILABLE` (`COLD_START`) | `Q_final=null` (¤ü=0.0235 (`NO_CORR_CAP`), S7=2, stop_str=$48.45) | **`WAIT` (`COLD_START_LOCK, DATA_QUALITY, MERGER_PRICE_PIN_REDUCTION`)** |
| **SYNA** (`$116.00`) | `VALID_CORE` / `76.8` Temiz | `PIT_OK` / `S_news=NOT_COMPUTED` | `G:-1.000 H:-1.000 V:NOT_COMPUTED` / `s_tech=-0.1072` | `NOT_AVAILABLE` (`COLD_START`) | `Q_final=null` (¤ü=0.2386 (`NO_CORR_CAP`), S7=1, stop_str=$114.22) | **`WAIT` (`COLD_START_LOCK, DATA_QUALITY, MERGER_PRICE_PIN_REDUCTION`)** |
| **PAYO** (`$7.19`) | `VALID_CORE` / `76.8` Temiz | `PIT_OK` / `S_news=NOT_COMPUTED` | `G:-0.868 H:+1.000 V:+0.406` / `s_tech=0.1045` | `NOT_AVAILABLE` (`COLD_START`) | `Q_final=null` (¤ü=0.1311 (`NO_CORR_CAP`), S7=18, stop_str=$7.09) | **`WAIT` (`COLD_START_LOCK, DATA_QUALITY, MERGER_PRICE_PIN_REDUCTION`)** |
| **CRWV** (`$39.55`) | `VALID_CORE` / `76.8` Temiz | `PIT_OK` / `S_news=NOT_COMPUTED` | `G:+0.993 H:-1.000 V:NOT_COMPUTED` / `s_tech=-0.879` | `NOT_AVAILABLE` (`COLD_START`) | `Q_final=null` (¤ü=0.7909 (`50PCT_REDUCE_DIAG`), S7=3, stop_str=$37.20) | **`WAIT` (`COLD_START_LOCK, DATA_QUALITY, CORR_50PCT_REDUCE_0_7909`)** |
| **GLXY** (`$8.92`) | `VALID_CORE` / `76.8` Temiz | `PIT_OK` / `S_news=NOT_COMPUTED` | `G:-1.000 H:N/A V:NOT_APPL` / `s_tech=-0.916` | `NOT_AVAILABLE` (`COLD_START`) | `Q_final=null` (¤ü=0.7234 (`NO_CORR_CAP`), S7=14, stop_str=K─▒r─▒k (`INVALID_STRUCTURAL_STOP`)) | **`WAIT` (`COLD_START_LOCK, DATA_QUALITY, INVALID_STRUCTURAL_STOP_ABOVE_ENTRY`)** |
| **TPG** (`$43.16`) | `VALID_CORE` / `76.8` Temiz | `PIT_OK` / `S_news=NOT_COMPUTED` | `G:+0.506 H:N/A V:NOT_APPL` / `s_tech=-0.2849` | `NOT_AVAILABLE` (`COLD_START`) | `Q_final=null` (¤ü=0.3993 (`NO_CORR_CAP`), S7=2, stop_str=$41.02) | **`WAIT` (`COLD_START_LOCK, DATA_QUALITY, RECONCILIATION_REQUIRED`)** |
| **ABCL** (`$10.82`) | `VALID_CORE` / `76.8` Temiz | `PIT_OK` / `S_news=NOT_COMPUTED` | `G:N/A H:-1.000 V:NOT_COMPUTED` / `s_tech=-0.2332` | `NOT_AVAILABLE` (`COLD_START`) | `Q_final=null` (¤ü=0.52 (`NO_CORR_CAP`), S7=11, stop_str=$9.53) | **`WAIT` (`COLD_START_LOCK, DATA_QUALITY, RECONCILIATION_REQUIRED`)** |

### B. Evren D─▒┼ş─▒ / Reddedilen Semboller (`18 REJECT` + `1 ASELS Kapsam D─▒┼ş─▒`)

| Semboller | Kapsam / Kategori | ─░hlal Edilen Kriter (`┬ğ76.7` / `┬ğ74.2`) | Nihai Karar |
|---|---|---|---|
| **`ASELS`** (`39` lot, `Ôé║354.50` / `~$270.02`) | A├ğ─▒k BIST Pozisyonu | `B├Âl├╝m 74.2`, `76.7`, `76.10` (BIST/TRY Faz-2 pasif; otomatik sat─▒┼ş yok) | **`UNIVERSE_OUT_OF_SCOPE / FAZ_2_PASIF`** |
| **`ACHR` (`$2.97`), `TE` (`$1.02`)** | ─░zleme D─▒┼ş─▒ (`2`) | `Fiyat < $5.00` yap─▒sal alt s─▒n─▒r ihlali | **`REJECT` (`UNIVERSE_INELIGIBLE`)** |
| **`EMXC`** (`ETF`) | ─░zleme D─▒┼ş─▒ (`1`) | Yaln─▒zca uygun ┼şirket hisseleri; ETF kapsam d─▒┼ş─▒ | **`REJECT` (`UNIVERSE_INELIGIBLE`)** |
| **`ACCV` (`49G`), `SUNB` (`200G`), `DPC` (`120G`)** | ─░zleme D─▒┼ş─▒ (`3`) | `Tarih├ğe < 252 i┼ş g├╝n├╝` (`ACCV` ek `$14.10M ADV`, `SUNB/DPC` NYSE S&P 500 d─▒┼ş─▒) | **`REJECT` (`UNIVERSE_INELIGIBLE`)** |
| **`YARW` (`$3.88M`), `BCBP` (`$3.27M`)** | ─░zleme D─▒┼ş─▒ (`2`) | `20G ADV < $20M` likidite kap─▒s─▒ ihlali | **`REJECT` (`UNIVERSE_INELIGIBLE`)** |
| **`CCJ, ITT, BWA, ALH, NATL, CLS, CRBG, OGE, AA, BXMT`** | ─░zleme D─▒┼ş─▒ (`10`) | `NYSE` kotasyonlu olup `S&P 500` bile┼şeni d─▒┼ş─▒ (`BXMT` ayr─▒ca REIT/GYO) | **`REJECT` (`UNIVERSE_INELIGIBLE`)** |

## 11. Mevcut Portf├Ây Pozisyonlar─▒ De─şerlendirmesi (`B├Âl├╝m 77A` 10 Ad─▒m ÔåÆ `TUT / AZALT / ├çIK`)
- **ABD Portf├Ây ├ûzeti (`2026-12-14` EOD):** A├ğ─▒k Hisse `$672.84` (`%36.38`) + Nakit **`$1,176.75` (`%63.62`, `T-BILL_4W` [4W BD `%4.11` / CE `%4.18`] ÔÇö `cash_classification_only: true`, `actual_bond_purchase: false`)** = **`$1,849.59` Toplam ABD ├ûzsermayesi**. *(Kullan─▒c─▒ `16.12 10:44 TRT` canl─▒ g├Âr├╝nt├╝ fark─▒ `+$263.81` toplamda `ASELS` BIST kapsam ayr─▒m─▒ndan kaynaklan─▒r.)*

| Pozisyon | Adet & De─şer (`12-14`) | Maliyet / HWM / `R_gain` | `Data Sanity Guard` (`80A.4`) | `Stop_active` / `79A.3` / Gap | `Exit_Risk_Score` & ├çift Tetik | Cooldown & `79A.4` Lot | Nihai Karar & Dayana─ş─▒ |
|---|---|---|---|---|---|---|---|
| **GOOGL** | `1.00918` @ `$266.59` (`$269.04`, `%14.55` > `%7/%10`) | `CONFLICT` (`$297?`) / HWM `$301.68` (`25G`), `R_gain=null` | ─░naktif (ancak `CONFLICT` + `S_Regime=null` koruma aktif) | `Stop_ATR=null`, `Stop_str=$261.40`, `79A.3` TEM─░Z, `Gap99=%5.55` | **`null` (`NOT_COMPUTED`)** (`E.5` + `S_Regime=null`) | Cooldown `NOT_PROVIDED`, kesirli lot `floor=0` (`SAT_TRIM_INFEASIBLE`) | **`HOLD`** (`BLOCKED_BY_RECONCILIATION` + `PYRAMIDING_DISABLED_PHASE_1`) |
| **META** | `0.31115` @ `$659.14` (`$205.09`, `%11.09` > `%7/%10`) | `CONFLICT` (`$198?`) / HWM `$692.65`, `R_gain=null` | ─░naktif (`CONFLICT` + `S_Regime=null` koruma aktif) | `Stop_ATR=null`, `Stop_str=$552.80`, `79A.3` TEM─░Z, `Gap99=%3.10` | **`null` (`NOT_COMPUTED`)** | Cooldown `NOT_PROVIDED`, `floor(0.31*0.25)=0` | **`HOLD`** (`BLOCKED_BY_RECONCILIATION` + `PYRAMIDING_DISABLED_PHASE_1`) |
| **SKHY** | `1.60072` @ `$124.14` (`$198.71`, `%10.74` > `%7/%10`) | `CONFLICT` (`$198?`) / HWM `$142.18`, `R_gain=null` | **Zorunlu Uyar─▒** (`XBRL=MISSING`, `<252G`; zorla sat─▒┼ş yok) | `Stop_ATR=null`, `Stop_str=$101.29`, `79A.3` Temel `MISSING`, `Gap99=%7.97` | **`null` (`NOT_COMPUTED`)** | Cooldown `NOT_PROVIDED`, `floor=0` | **`HOLD`** (`DATA_QUALITY` + `BLOCKED_BY_RECONCILIATION`) |
| **ASELS** | `39` lot @ `Ôé║354.50` (`~$270.02`, `USDTRY 51.20`) | BIST/TRY | Faz-2 Pasif | Kapsam d─▒┼ş─▒ | `NOT_APPLICABLE` | Kapsam d─▒┼ş─▒ | **`UNIVERSE_OUT_OF_SCOPE / FAZ_2_PASIF`** |

## 12. Portf├Ây Risk, Tarihsel VaR/ES, Yo─şunla┼şma, Kill Switch ve `Q_final` Do─şrulamas─▒ (`A4 GOOGLE AI_5`)
- **252G Tarihsel VaR / ES:** **`null` (`NOT_COMPUTED`)**. Sebepleri (`6 reproducibility` kriteri): `1)` Portf├Ây getiri serisi y├Ântemi (`SPEC_GAP`), `2)` A─ş─▒rl─▒k taban─▒ (`SPEC_GAP`), `3)` Nakit getiri i┼şleme (`NOT_SPECIFIED`), `4)` Giri┼ş/├ğ─▒k─▒┼ş y├Ânetimi (`SPEC_GAP` ÔÇö `SKHY` 110G < 252G), `5)` `SPLIT_ADJUSTED_CLOSE` tan─▒ml─▒, `6)` Y├╝zdelik interpolasyon y├Ântemi (`NOT_SPECIFIED`). *Tan─▒sal 109G (`%36.4` hisse / `%63.6` nakit): g├╝nl├╝k ort `-%0.08%`, std `%1.22`, 1G `VaR95=-%1.98`, `ES95=-%3.30`, `VaR99=-%3.81`, `ES99=-%4.25` (resmi kap─▒ yerine ge├ğmez!).*
- **`60G` Tam Korelasyon Matrisi & Rejim Kaymas─▒:** A├ğ─▒k ├ğiftler: `GOOGL-META = 0.2713`, `GOOGL-SKHY = 0.4657`, `META-SKHY = 0.3812`. **VIX >= 20 (`n=22/58`) rejiminde korelasyon s─▒├ğramas─▒:** `GOOGL-META = 0.6067`, **`GOOGL-SKHY = 0.7158`** (normal `0.0404`), **`META-SKHY = 0.6978`** (normal `0.0133`). Aday yasak/k─▒s─▒tlar: **`MU-SKHY = 0.9115 > 0.90` (`CORR_MERGE` YASA─ŞI)**; **`TTMI (0.8301)`**, **`CRWV (0.7909)`**, **`INTC (0.7504)`** `> 0.75` (`%50` boyut k─▒sma band─▒).
- **Sekt├Âr & Tek-Hisse Yo─şunla┼şmas─▒:** `GOOGL %14.55`, `META %11.09`, `SKHY %10.74` tek-hisse `%7` (ve `%10` Core) s─▒n─▒r─▒n─▒; `Communication Services (GOOGL+META) = %25.63 > %25` sekt├Âr tavan─▒n─▒ a┼şmaktad─▒r.
- **Tarihsel Stres Testleri (`2008 / 2020 / 2022`):** Stat├╝ **`PARTIAL`**, `portfolio_stress_loss_pct = null` (`SKHY` 10.07.2026 IPO ve `META` 2012 IPO nedeniyle). Tekil ger├ğekle┼şmeler: `2008 GFC`: `GOOGL -%52.71` (`maxDD -%65.29`, `SPY -%56.78`); `2020 COVID`: `GOOGL -%30.87`, `META -%31.90` (`SPY -%33.92`); `2022 Faiz ┼Şoku`: `GOOGL -%33.40` (`maxDD -%35.37`), **`META -%62.56`** (`XLC -%38.66`, `SPY -%25.30`).
- **Portfolio State Store (`11` alan) & Kill Switch (`9` ge├ği┼ş alan─▒):** `db_persistence = NONE_STATELESS`, `reconciliation_status = RECONCILIATION_REQUIRED` (`avg_entry_price = CONFLICT`, `initial_stop = null`, `current_stop = null`, `cooldown/position_type = NOT_PROVIDED`). `kill_switch_state = NOT_PROVIDED`, `kill_switch_reliability = BLOCKED_BY_RECONCILIATION` (eksik `running_peak_equity` & `prev_day_equity`; kullan─▒c─▒ teyidi zorunlu).
- **`Q_final` Do─şrulamas─▒:** T├╝m `25` ├ğekirdek sembol i├ğin **`Q_final = null` (`NOT_COMPUTED`)** ÔÇö `COLD_START`, `Stop_ATR = null`, `commission_usd = MISSING`, `factor_classification = MISSING`, `252G VaR = NOT_COMPUTED` ve `RECONCILIATION_REQUIRED` nedenleriyle A4 vetosu a┼ş─▒lmaz (`MU/CRM/COF` ayr─▒ca tek-hisse `%7 = $129.47` alt─▒nda tam hisse `0` s─▒n─▒r─▒na tak─▒l─▒r).

## 13. Kanonik Tahmin Ufuklar─▒ (`1D / 5D / 20D` ÔÇö `B├Âl├╝m 78.5`)
> **B├Âl├╝m 78.5 & 74.4 Kural─▒:** `CALIBRATION_MODE = COLD_START` ve ├ğal─▒┼şan istatistiksel Forecast Engine olmamas─▒ (`0 .py` / `RUNTIME_UNVERIFIED`) sebebiyle t├╝m `25` ├ğekirdek hisse ve her `3` kanonik ufukta (`1D [d_h=0.5%]`, `5D [d_h=1.5%]`, `20D [d_h=3.0%]`) nicel ├ğ─▒kt─▒ **`null` / `NOT_AVAILABLE`** olarak sabitlenmi┼ştir; sahte `0` veya el yap─▒m─▒ tahmin ├╝retilmemi┼ştir.

| Sembol Grubu | Ufuklar (`d_h`) | `P10 / P50 / P90` | `direction_prob` | `return_event_prob` | `class_prob (BULL/BEAR/NEUT)` | Stat├╝ |
|---|---|---|---|---|---|---|
| **T├╝m `25` ├çekirdek Hisse** (`GOOGL..ABCL`) | `1D (0.5%)` / `5D (1.5%)` / `20D (3.0%)` | `null / null / null` | `null` | `null` | `null / null / null` | **`NOT_AVAILABLE`** (`RUNTIME_UNVERIFIED` & `COLD_START`) |

## 14. `3M` Kanonik-D─▒┼ş─▒ Senaryo Analizi (Varsay─▒m & Mant─▒k vs Motor Tabanl─▒ Say─▒sal Hedef Ayr─▒m─▒)
> **Zorunlu Kural (`PORMPT_GEMINI ┬ğ6`):** Katman A (`scenario_logic_status = PREPARED_ASSUMPTIONS_ONLY`) t├╝m `25` ├ğekirdek hisse i├ğin haz─▒rlanm─▒┼şt─▒r. Ancak do─şrulanm─▒┼ş hesaplama motoru ├ğal─▒┼şt─▒r─▒lamad─▒─ş─▒ndan (`RUNTIME_UNVERIFIED`), Katman B say─▒sal `Bear / Base / Bull` hedef fiyatlar─▒ t├╝m `25` sembolde zorunlu olarak **`null` / `NOT_AVAILABLE`** b─▒rak─▒lm─▒┼şt─▒r (`is_canonical_78_5: false`, `scenario_only: true`).

| Sembol | Mevcut Fiyat (`12-14` & Kaynak) | Senaryo Mant─▒─ş─▒ Stat├╝s├╝ | Say─▒sal Hedef Motor Stat├╝s├╝ | `3M` Y├Ân | `Bear / Base / Bull` | A├ğ─▒k Varsay─▒mlar (B├╝y├╝me / Marj / De─şerleme / Makro) | `3M` Ge├ğersizlik Ko┼şullar─▒ |
|---|---:|---|---|---|---|---|---|
| **GOOGL** | `$266.59` (`Yahoo v8`) | `PREPARED_ASSUMPTIONS_ONLY` | `NOT_AVAILABLE` (`NOT_EXECUTED`) | `NEUTRAL` | `null / null / null` | **B:** Bulut ve arama gelirleri %12+ art─▒┼ş─▒n─▒ korur ancak TTM $159.8B AI CapEx temposu 3M FCF d├Ân├╝┼ş├╝m├╝n├╝ (0.08x) bask─▒lar. **M:** Br├╝t marj %60.9'da g├╝├ğl├╝ kalsa da CapEx/amortisman art─▒┼ş─▒ i┼şletme marj─▒ geni┼şlemesini s─▒n─▒rlar. **D:** FY25 norm DCF adil de─şeri ($58.27) mevcut fiyat─▒n alt─▒nda; y├╝ksek CapEx d├Âneminde ├ğarpan geni┼şlemesi DXY > 105 ve VIX 24.61 alt─▒nda k─▒s─▒tl─▒. **Mk:** HIGH_VOLATILITY (VIX=24.61, DXY=105.92, US10Y=%4.86); XLC 60G=-1.77% vs SPY -8.44%. | AI CapEx rehberli─şinde belirgin yava┼şlama + TTM FCF/NI > 0.50x toparlanmas─▒ veya SPY SMA50 ├╝zeri kal─▒c─▒ d├Ân├╝┼ş. |
| **META** | `$659.14` (`Yahoo v8`) | `PREPARED_ASSUMPTIONS_ONLY` | `NOT_AVAILABLE` (`NOT_EXECUTED`) | `NEUTRAL` | `null / null / null` | **B:** Reklam geliri %15+ ivmesini korur, ancak Reality Labs/AI altyap─▒ ($104.4B TTM CapEx) serbest nakit ak─▒┼ş─▒ ├╝zerinde bask─▒ yarat─▒r. **M:** Br├╝t marj %81.0 sa─şlam; EBITDA marj─▒nda g├Âr├╝len hafif daralma (%46.0 ÔåÆ %43.2) devam ederse k├órl─▒l─▒k bask─▒lan─▒r. **D:** FY25 norm DCF ($151.77) fiyat─▒n olduk├ğa alt─▒nda; teknik momentum pozitif (+0.4298) olsa da y├╝ksek volatilite rejiminde primlenme s─▒n─▒rl─▒. **Mk:** HIGH_VOLATILITY (VIX=24.61, DXY=105.92, US10Y=%4.86); XLC 60G=-1.77% vs SPY -8.44%. | AI CapEx disiplini ile EBITDA marj─▒n─▒n %46 ├╝zerine d├Ânmesi veya META'n─▒n $552.80 yap─▒sal stop alt─▒na sarkmas─▒. |
| **SKHY** | `$124.14` (`Yahoo v8`) | `PREPARED_ASSUMPTIONS_ONLY` | `NOT_AVAILABLE` (`NOT_EXECUTED`) | `NEUTRAL` | `null / null / null` | **B:** HBM/DRAM AI bellek talebi g├╝├ğl├╝ seyretse de son 60G'de -%33.8 d├╝┼ş├╝┼ş ve 17.12 MU bilan├ğosu bellek grubunda oynakl─▒─ş─▒ y├╝ksek tutar. **M:** SEC XBRL mali tablosu eksik (`MISSING`); Kore K-IFRS marj verileri hen├╝z ARFEZ veri hatt─▒na entegre edilmedi. **D:** 1 ADS = 0.10 KRW adi hisse baz─▒nda de─şerleme ├ğarpan─▒ do─şrulanmam─▒┼ş (`MISSING`); MU ile ¤ü=0.9115 korelasyonu sekt├Âr hassasiyetini art─▒r─▒r. **Mk:** HIGH_VOLATILITY (VIX=24.61, DXY=105.92, US10Y=%4.86); XLK 60G=-19.20% vs SPY -8.44%. | SK hynix 20-F/F-1 XBRL finansallar─▒n─▒n sisteme girilmesi, 17.12 MU bilan├ğosu sonras─▒ bellek fiyatlamas─▒ ve $101.29 yap─▒sal destek testi. |
| **MU** | `$739.65` (`Yahoo v8`) | `PREPARED_ASSUMPTIONS_ONLY` | `NOT_AVAILABLE` (`NOT_EXECUTED`) | `NEUTRAL` | `null / null / null` | **B:** 17.12.2026 AMC Q1 FY27 bilan├ğosu (`EPS tah. $39.39`, `Gelir tah. $63.85B`) 3M y├Ân├╝n├╝ belirleyecek ana kataliz├Ârd├╝r. **M:** ROIC %82.4 ve net nakit ($35.6B) zirvede; ancak bellek d├Âng├╝s├╝nde DSO y├╝kselmesi (73.7 ÔåÆ 87.1) marj normalle┼şmesi riskini ta┼ş─▒r. **D:** DCF ($484.91) y├╝ksek beta (3.43) ve %21.86 WACC nedeniyle mevcut $739.65 fiyat─▒n %34.4 alt─▒nda iskonto veriyor. **Mk:** HIGH_VOLATILITY (VIX=24.61, DXY=105.92, US10Y=%4.86); XLK 60G=-19.20% vs SPY -8.44%. | 17.12 Q1 FY27 bilan├ğosunda >┬▒%5/%10 gap a├ğ─▒l─▒┼ş─▒ veya DSO/stok d├Âng├╝s├╝n├╝n belirgin bozulmas─▒. |
| **CRM** | `$164.50` (`Yahoo v8`) | `PREPARED_ASSUMPTIONS_ONLY` | `NOT_AVAILABLE` (`NOT_EXECUTED`) | `BULLISH` | `null / null / null` | **B:** Q3 FY27 sonras─▒ (+%19.2 EPS s├╝rprizi) Rule of 40 (%41.5) kurumsal yaz─▒l─▒m talebini koruyor; ancak 60G'de -%30.9 geri ├ğekildi. **M:** G├╝├ğl├╝ FCF/NI (1.50x); buna kar┼ş─▒n uzun vadeli borcun $39.3B'ye ├ğ─▒kmas─▒ (ND/EBITDA 3.36x) faiz gideri takibini gerektirir. **D:** DCF baz adil de─şer ($241.39, +%46.7 MoS) belirgin ucuzluk sunuyor; fakat RSI 24.24 a┼ş─▒r─▒ sat─▒mda ve fiyat SMA50 ($213.19) alt─▒nda. **Mk:** HIGH_VOLATILITY (VIX=24.61, DXY=105.92, US10Y=%4.86); XLK 60G=-19.20% vs SPY -8.44%. | Kurumsal AI yaz─▒l─▒m harcamalar─▒nda daralma veya bor├ğ y├╝k├╝n├╝n FCF d├Ân├╝┼ş├╝m├╝n├╝ 1.0x alt─▒na ├ğekmesi. |
| **COF** | `$168.14` (`Yahoo v8`) | `PREPARED_ASSUMPTIONS_ONLY` | `NOT_AVAILABLE` (`NOT_EXECUTED`) | `NEUTRAL` | `null / null / null` | **B:** Discover birle┼şmesi sonras─▒ kart portf├Ây├╝ ├Âl├ğe─şi b├╝y├╝m├╝┼ş durumda; 11-26 ayl─▒k NCO (%2.73) ve NPL (%0.88) verileri stabil. **M:** NIM %8.41 ve 9M26 ROTCE %17.04 g├╝├ğl├╝; LLR/Loans %4.92 kar┼ş─▒l─▒k oran─▒ makro yava┼şlamada tampon sa─şl─▒yor. **D:** Banka P/TBV modeli ($217.65, +%29.4 MoS) de─şer sunuyor; ancak teknik k─▒r─▒l─▒m (RSI 22.39, N=5 yap─▒sal pivot k─▒r─▒k) nedeniyle d├╝┼ş├╝┼ş trendi bask─▒n. **Mk:** HIGH_VOLATILITY (VIX=24.61, DXY=105.92, US10Y=%4.86); XLF 60G=-3.94% vs SPY -8.44%. | Kredi kart─▒ temerr├╝tlerinin (NCO > %3.5) s─▒├ğramas─▒ veya fiyat─▒n $180 ├╝zerinde yeni higher-low yap─▒s─▒ kuramamas─▒. |
| **ETR** | `$100.44` (`Yahoo v8`) | `PREPARED_ASSUMPTIONS_ONLY` | `NOT_AVAILABLE` (`NOT_EXECUTED`) | `NEUTRAL` | `null / null / null` | **B:** D├╝zenlenmi┼ş ┼şebeke yat─▒r─▒mlar─▒ ├Âng├Âr├╝lebilir gelir sa─şlar; ancak y├╝ksek bor├ğlanma maliyetleri b├╝y├╝meyi s─▒n─▒rlar. **M:** Faiz kar┼ş─▒lama (1.81x) ve ND/EBITDA (5.91x) k─▒r─▒lgan; CapEx yo─şunlu─şu FCF'yi negatif tutuyor. **D:** EV/RAB proxy (1.38x) makul banttad─▒r; 10Y ABD tahvilinin %4.86 seviyesinde seyri altyap─▒ ├ğarpanlar─▒n─▒ bask─▒lar. **Mk:** HIGH_VOLATILITY (VIX=24.61, DXY=105.92, US10Y=%4.86); XLU 60G=+2.55% vs SPY -8.44%. | ABD 10Y tahvil faizinin %5.25 ├╝zerine ├ğ─▒kmas─▒ veya d├╝zenleyici tarife onaylar─▒n─▒n gecikmesi. |
| **LNT** | `$69.82` (`Yahoo v8`) | `PREPARED_ASSUMPTIONS_ONLY` | `NOT_AVAILABLE` (`NOT_EXECUTED`) | `NEUTRAL` | `null / null / null` | **B:** Reg├╝le elektrik/gaz da─ş─▒t─▒m─▒nda istikrarl─▒ taban b├╝y├╝mesi, $2.28B ┼şebeke CapEx program─▒yla destekleniyor. **M:** Y├╝ksek CapEx nedeniyle FCF negatif (nakit pisti 0.12y); s├╝rekli sermaye piyasas─▒/bor├ğ eri┼şimi kritik. **D:** EV/RAB 1.49x akran grubuna g├Âre hafif primli; son 60G'de XLU ile paralel (+%6.42) defansif kald─▒. **Mk:** HIGH_VOLATILITY (VIX=24.61, DXY=105.92, US10Y=%4.86); XLU 60G=+2.55% vs SPY -8.44%. | Faiz kar┼ş─▒lama oran─▒n─▒n (1.76x) 1.5x alt─▒na d├╝┼şmesi veya $62.19 yap─▒sal deste─şin k─▒r─▒lmas─▒. |
| **INTC** | `$51.86` (`Yahoo v8`) | `PREPARED_ASSUMPTIONS_ONLY` | `NOT_AVAILABLE` (`NOT_EXECUTED`) | `BEARISH` | `null / null / null` | **B:** D├Âk├╝mhane (Foundry) d├Ân├╝┼ş├╝m├╝ y├╝ksek sermaye t├╝ketirken gelir/pazar pay─▒ bask─▒s─▒ devam ediyor. **M:** Br├╝t marj %56.0'dan %39.9'a darald─▒ (-16.1 puan); ROIC %1.3 < WACC %18.0 ve +%5.8 hisse seyrelmesi ciddi erozyon yarat─▒yor. **D:** Negatif FCFF/├Âzsermaye k├Âpr├╝s├╝ (-$2.11) mevcut; HIGH_VOLATILITY rejiminde y├╝ksek beta (3.18) k─▒r─▒lganl─▒─ş─▒ art─▒r─▒yor. **Mk:** HIGH_VOLATILITY (VIX=24.61, DXY=105.92, US10Y=%4.86); XLK 60G=-19.20% vs SPY -8.44%. | D├Âk├╝mhane segmentinde somut d─▒┼ş m├╝┼şteri hacim anla┼şmas─▒ ve br├╝t marj─▒n %45 ├╝zerine toparlanmas─▒. || **XEL** | `$76.98` (`Yahoo v8`) | `PREPARED_ASSUMPTIONS_ONLY` | `NOT_AVAILABLE` (`NOT_EXECUTED`) | `NEUTRAL` | `null / null / null` | **B:** ─░letim/da─ş─▒t─▒m altyap─▒s─▒ talep art─▒┼ş─▒yla dengeli; ancak %10Y %4.86 faiz ortam─▒nda finansman maliyeti y├╝ksek. **M:** Y├╝ksek kald─▒ra├ğ (ND/EBITDA 12.14x, $12.69B CapEx) FCF'yi negatifte tutuyor (Runway 0.33y). **D:** EV/RAB 1.22x ile grup i├ği g├Ârece ucuz; defansif rota ak─▒┼ş─▒nda XLU ├╝zerinde (+%6.47) tutunuyor. **Mk:** HIGH_VOLATILITY (VIX=24.61, DXY=105.92, US10Y=%4.86); XLU 60G=+2.55% vs SPY -8.44%. | Kredi notu bask─▒s─▒ veya d├╝zenleyici sermaye geri d├Ân├╝┼ş (ROE) tavanlar─▒n─▒n d├╝┼ş├╝r├╝lmesi. |
| **MCHP** | `$56.66` (`Yahoo v8`) | `PREPARED_ASSUMPTIONS_ONLY` | `NOT_AVAILABLE` (`NOT_EXECUTED`) | `NEUTRAL` | `null / null / null` | **B:** Analog/mikrodenetleyici envanter d├╝zeltmesi s├╝r├╝yor; y├╝ksek DIO (195.1 g├╝n) toparlanma h─▒z─▒n─▒ geciktiriyor. **M:** OCF/NI 1.82x ile nakit d├Ân├╝┼ş├╝m├╝ iyi olsa da ROIC %8.6 < WACC %14.1 ve ND/EBITDA 2.85x kald─▒ra├ğ bask─▒s─▒ mevcut. **D:** DCF ($24.14, -%57.4 MoS) y├╝ksek ger├ğekle┼şmi┼ş beta (2.22) ve iskontoyla mevcut fiyat─▒ pahal─▒ g├Âsteriyor. **Mk:** HIGH_VOLATILITY (VIX=24.61, DXY=105.92, US10Y=%4.86); XLK 60G=-19.20% vs SPY -8.44%. | DIO'nun 150 g├╝n alt─▒na inerek sipari┼ş backlogunun toparlanmas─▒ veya $53.14 deste─şinin k─▒r─▒lmas─▒. |
| **AEE** | `$105.78` (`Yahoo v8`) | `PREPARED_ASSUMPTIONS_ONLY` | `NOT_AVAILABLE` (`NOT_EXECUTED`) | `NEUTRAL` | `null / null / null` | **B:** ┼Şebeke modernizasyon yat─▒r─▒mlar─▒ devam ediyor; savunmac─▒ sekt├Âr konumlanmas─▒yla 60G'de +%3.47 pozitif kald─▒. **M:** Nakit rezervinin ($12M, Runway 0.01y) ├ğok d├╝┼ş├╝k olmas─▒ k─▒sa vadeli kredi/revolver ba─ş─▒ml─▒l─▒─ş─▒n─▒ art─▒r─▒yor. **D:** EV/RAB 1.24x iskontolu say─▒lsa da ND/EBITDA (9.49x) y├╝ksek faiz ortam─▒nda yukar─▒ potansiyeli k─▒s─▒tl─▒yor. **Mk:** HIGH_VOLATILITY (VIX=24.61, DXY=105.92, US10Y=%4.86); XLU 60G=+2.55% vs SPY -8.44%. | K─▒sa vadeli likidite/kredi tesisinde s─▒k─▒la┼şma veya ABD 10Y > %5.20 ┼şoku. |
| **CG** | `$35.67` (`Yahoo v8`) | `PREPARED_ASSUMPTIONS_ONLY` | `NOT_AVAILABLE` (`NOT_EXECUTED`) | `BEARISH` | `null / null / null` | **B:** Alternatif varl─▒k fon toplama h─▒z─▒ y├╝ksek DXY/faiz ortam─▒nda yava┼şl─▒yor (S_fund_growth -1.000). **M:** Negatif OCF (-$2.08B fon ak─▒┼ş─▒) ve %11.7 SBC/gelir y├╝k├╝ serbest nakit ├╝retimini bozuyor. **D:** EV/Sales 4.17x; teknik tarafta t├╝m ortalamalar─▒n alt─▒nda (`s_tech = -0.9043`) ve $35.23 deste─şine ├ğok yak─▒n. **Mk:** HIGH_VOLATILITY (VIX=24.61, DXY=105.92, US10Y=%4.86); XLF 60G=-3.94% vs SPY -8.44%. | ├ûzel sermaye ├ğ─▒k─▒┼şlar─▒n─▒n (realizations) h─▒zlanmas─▒ veya $35.23 yap─▒sal deste─şin k─▒r─▒lmas─▒. |
| **TTMI** | `$59.95` (`Yahoo v8`) | `PREPARED_ASSUMPTIONS_ONLY` | `NOT_AVAILABLE` (`NOT_EXECUTED`) | `NEUTRAL` | `null / null / null` | **B:** Savunma ve veri merkezi PCB talebi br├╝t marj─▒ (%22.2) desteklese de hisse 60G'de -%49.2 sert geri ├ğekildi. **M:** CapEx art─▒┼ş─▒ nedeniyle TTM FCF s─▒f─▒ra yak─▒n ($0.01B); ROIC %11.3 < WACC %18.7 de─şer yarat─▒m─▒n─▒ k─▒s─▒tl─▒yor. **D:** DCF ($7.47) a┼ş─▒r─▒ y├╝ksek beta (3.64, WACC %18.67) alt─▒nda derin iskonto g├Âsteriyor; SKHY ile ¤ü=0.8301. **Mk:** HIGH_VOLATILITY (VIX=24.61, DXY=105.92, US10Y=%4.86); XLK 60G=-19.20% vs SPY -8.44%. | CapEx tepe noktas─▒n─▒n ge├ğerek FCF marj─▒n─▒n >%8'e ├ğ─▒kmas─▒ veya $52.36 pivotunun k─▒r─▒lmas─▒. |
| **BGC** | `$10.89` (`Yahoo v8`) | `PREPARED_ASSUMPTIONS_ONLY` | `NOT_AVAILABLE` (`NOT_EXECUTED`) | `NEUTRAL` | `null / null / null` | **B:** Faiz ve kur oynakl─▒─ş─▒ elektronik i┼şlem masas─▒ (FMX) komisyon hacimlerini destekliyor. **M:** OCF/NI 2.48x ve FCF +$0.55B ile nakit d├Ân├╝┼ş├╝m├╝ olduk├ğa temiz. **D:** EV/Sales 2.22x; b├╝y├╝k finansallara k─▒yasla diren├ğli ancak S_tech (-0.2533) k─▒sa vadede ivme kayb─▒nda. **Mk:** HIGH_VOLATILITY (VIX=24.61, DXY=105.92, US10Y=%4.86); XLF 60G=-3.94% vs SPY -8.44%. | ─░┼şlem hacimlerinde keskin d├╝┼ş├╝┼ş veya $10.21 yap─▒sal deste─şin alt─▒na k─▒r─▒l─▒m. |
| **CENX** | `$26.89` (`Yahoo v8`) | `PREPARED_ASSUMPTIONS_ONLY` | `NOT_AVAILABLE` (`NOT_EXECUTED`) | `BEARISH` | `null / null / null` | **B:** Al├╝minyum fiyatlar─▒ndaki oynakl─▒k 60G'de hisseyi -%31.1 a┼şa─ş─▒ ├ğekti; zirve tek-y─▒l verisi s├╝rd├╝r├╝lebilir de─şil. **M:** Spot ROIC %44.2 ve net nakit iyi g├Âr├╝nse de Mid-Cycle FCFF ($0.02B) normalizasyonda sert daralmaya i┼şaret ediyor. **D:** Mid-Cycle DCF ($3.27, -%87.8 MoS) mevcut fiyatta emtia d├Âng├╝s├╝ zirve riskini fiyatl─▒yor; N=5 pivot k─▒r─▒lm─▒┼ş. **Mk:** HIGH_VOLATILITY (VIX=24.61, DXY=105.92, US10Y=%4.86); XLB 60G=-1.78% vs SPY -8.44%. | Al├╝minyum LME fiyatlar─▒n─▒n ralli yapmas─▒ ve fiyat─▒n k─▒r─▒lan N=5 pivotunu geri almas─▒. |
| **SONO** | `$18.37` (`Yahoo v8`) | `PREPARED_ASSUMPTIONS_ONLY` | `NOT_AVAILABLE` (`NOT_EXECUTED`) | `NEUTRAL` | `null / null / null` | **B:** T├╝ketici ses donan─▒m─▒ talebi ─▒l─▒ml─▒; XLY i├ğinde 60G'de +%18.29 pozitif ayr─▒┼şma g├Âsterdi. **M:** ROIC %30.2, bor├ğsuz net nakit ($0.18B) ve OCF/NI 1.61x bilan├ğo kalitesini y├╝ksek tutuyor. **D:** DCF ($13.33, -%27.4 MoS) mevcut fiyata k─▒yasla temkinli; teknik trend (+0.4136) pozitif olsa da VIX 24.61 risk olu┼şturur. **Mk:** HIGH_VOLATILITY (VIX=24.61, DXY=105.92, US10Y=%4.86); XLY 60G=+3.96% vs SPY -8.44%. | Tatil/yeni ├╝r├╝n sat─▒┼şlar─▒nda marj d├╝┼ş├╝┼ş├╝ veya $13.93 deste─şinin ihlali. |
| **RUN** | `$7.09` (`Yahoo v8`) | `PREPARED_ASSUMPTIONS_ONLY` | `NOT_AVAILABLE` (`NOT_EXECUTED`) | `BEARISH` | `null / null / null` | **B:** Y├╝ksek politika faizi (%4.00ÔÇô%4.25 Fed) ve 10Y %4.86 konut g├╝ne┼ş enerjisi finansman─▒n─▒ bask─▒lamaya devam ediyor. **M:** ROIC %1.1 < WACC %6.0, $15.39B proje/kurumsal bor├ğ (ND/EBITDA 50.9x) ve +%19.0 seyrelme bilan├ğo riskini b├╝y├╝t├╝yor. **D:** Negatif ├Âzsermaye k├Âpr├╝s├╝ (-$13.74); sermaye yo─şunlu─şu nedeniyle faiz duyarl─▒l─▒─ş─▒ a┼ş─▒r─▒ y├╝ksek. **Mk:** HIGH_VOLATILITY (VIX=24.61, DXY=105.92, US10Y=%4.86); XLI 60G=-4.48% vs SPY -8.44%. | Fed'den beklenmedik h─▒zl─▒ faiz indirim sinyali ve bor├ğ/seyrelme y├╝k├╝nde kal─▒c─▒ azalma. |
| **VRNS** | `$49.70` (`Yahoo v8`) | `PREPARED_ASSUMPTIONS_ONLY` | `NOT_AVAILABLE` (`NOT_EXECUTED`) | `NEUTRAL` | `null / null / null` | **B:** Proofpoint (Thoma Bravo) birle┼şme s├╝reci nedeniyle fiyat ($49.70) i┼şlem fiyat─▒na kilitlenmi┼ş (pinned) durumda. **M:** GAAP EBIT negatif ve SBC %19.8 seviyesinde; i┼şlem ba─ş─▒ms─▒z olarak de─şil M&A arbitraj dinami─şiyle ilerliyor. **D:** EV/Sales 7.35x M&A anla┼şmas─▒yla ├ğ─▒palanm─▒┼ş; standalone DCF uygulanamaz. **Mk:** HIGH_VOLATILITY (VIX=24.61, DXY=105.92, US10Y=%4.86); XLK 60G=-19.20% vs SPY -8.44%. | Proofpoint birle┼şme anla┼şmas─▒nda d├╝zenleyici ret, fesih veya dava gecikmesi (`15.12 8-K`). |
| **SYNA** | `$116.00` (`Yahoo v8`) | `PREPARED_ASSUMPTIONS_ONLY` | `NOT_AVAILABLE` (`NOT_EXECUTED`) | `NEUTRAL` | `null / null / null` | **B:** onsemi ile aktif birle┼şme anla┼şmas─▒ (`04.12 8-K`) k─▒sa vadeli fiyat hareketini ($116.00) belirliyor. **M:** Tekil olarak ROIC -%3.6 ve EBITDA marj─▒ -%3.0 bozulmu┼ş durumda; son ├ğeyrek OCF negatife d├Ând├╝. **D:** EV/Sales 4.27x M&A s├Âzle┼şme de─şerine ba─şl─▒; standalone de─şerleme anlam─▒n─▒ yitiriyor. **Mk:** HIGH_VOLATILITY (VIX=24.61, DXY=105.92, US10Y=%4.86); XLK 60G=-19.20% vs SPY -8.44%. | onsemi birle┼şmesinin iptali veya antitr├Âst engeli (bu halde temel zay─▒fl─▒k h─▒zla fiyatlan─▒r). |
| **PAYO** | `$7.19` (`Yahoo v8`) | `PREPARED_ASSUMPTIONS_ONLY` | `NOT_AVAILABLE` (`NOT_EXECUTED`) | `NEUTRAL` | `null / null / null` | **B:** Nuvei birle┼şme s├Âzle┼şmesi (`12.06 & 08.09 8-K`) hisseyi ($7.19) d├╝┼ş├╝k oynakl─▒kla sabitliyor. **M:** ROIC %21.4, OCF/NI 4.74x ve net nakit pozisyonu standalone temel sa─şl─▒─ş─▒ destekliyor. **D:** DCF ($8.07, +%12.2 MoS) Nuvei anla┼şmas─▒ tavan─▒yla s─▒n─▒rl─▒ yukar─▒ alan b─▒rak─▒yor. **Mk:** HIGH_VOLATILITY (VIX=24.61, DXY=105.92, US10Y=%4.86); XLF 60G=-3.94% vs SPY -8.44%. | Nuvei i┼şleminin finansman veya d├╝zenleyici onayla ilgili bozulmas─▒. |
| **CRWV** | `$39.55` (`Yahoo v8`) | `PREPARED_ASSUMPTIONS_ONLY` | `NOT_AVAILABLE` (`NOT_EXECUTED`) | `BEARISH` | `null / null / null` | **B:** Gelir b├╝y├╝mesi (+%168 YoY) g├╝├ğl├╝ olsa da son 60G'de -%51.4 ├ğ├Âk├╝┼ş ve 14.12 yeni DDTL bor├ğlanmas─▒ bask─▒ kurdu. **M:** 9M26 -$2.08B zarar, $46.87B bor├ğ ($10.57B <12 ay vade duvar─▒), $19.35B lease ve 0.20y nakit pisti a─ş─▒r refinansman riski ta┼ş─▒r. **D:** EV/Sales 8.55x ($84.6B market EV) negatif EBIT/FCF ortam─▒nda y├╝ksek bor├ğ riskine a├ğ─▒k; SKHY ¤ü=0.7909. **Mk:** HIGH_VOLATILITY (VIX=24.61, DXY=105.92, US10Y=%4.86); XLK 60G=-19.20% vs SPY -8.44%. | B├╝y├╝k ├Âl├ğekli ├Âzsermaye art─▒r─▒m─▒ olmaks─▒z─▒n k─▒sa vadeli bor├ğ vade duvar─▒n─▒n g├╝venli refinansman─▒. |
| **GLXY** | `$8.92` (`Yahoo v8`) | `PREPARED_ASSUMPTIONS_ONLY` | `NOT_AVAILABLE` (`NOT_EXECUTED`) | `BEARISH` | `null / null / null` | **B:** 15.12'de $445M tahvilin nakden ├Âdenmesi olumlu olsa da kripto/dijital varl─▒k volatilitesi 60G'de -%63.9 kay─▒p getirdi. **M:** FCF -$2.14B ve broker-dealer br├╝t gelir yap─▒s─▒ nedeniyle geleneksel marj/ROIC g├Âstergeleri uygulanamaz. **D:** K─▒r─▒k yap─▒sal pivot (`stop_struct = INVALID`) ve SKHY ile y├╝ksek korelasyon (¤ü=0.7234) teknik riski b├╝y├╝t├╝yor. **Mk:** HIGH_VOLATILITY (VIX=24.61, DXY=105.92, US10Y=%4.86); XLF 60G=-3.94% vs SPY -8.44%. | Dijital varl─▒k piyasalar─▒nda kal─▒c─▒ toparlanma ve k─▒r─▒lan N=5 teknik yap─▒n─▒n yeniden in┼şas─▒. |
| **TPG** | `$43.16` (`Yahoo v8`) | `PREPARED_ASSUMPTIONS_ONLY` | `NOT_AVAILABLE` (`NOT_EXECUTED`) | `NEUTRAL` | `null / null / null` | **B:** ├ûzel sermaye ├╝cret gelirleri dengeli; ancak y├╝ksek DXY/VIX ortam─▒nda ├ğ─▒k─▒┼ş (exit) ├ğarpanlar─▒ yava┼şl─▒yor. **M:** OCF/NI 2.71x g├╝├ğl├╝ olsa da %34.2 SBC/gelir y├╝k├╝ ve $2.28B bor├ğ / $2.62B NCI k├ór payla┼ş─▒m─▒n─▒ inceliyor. **D:** EV/Sales 7.55x; fiyat EMA20 ($46.68) ve SMA50 ($46.27) alt─▒nda zay─▒flama b├Âlgesinde. **Mk:** HIGH_VOLATILITY (VIX=24.61, DXY=105.92, US10Y=%4.86); XLF 60G=-3.94% vs SPY -8.44%. | ├£cret ba─şlant─▒l─▒ k├ór b├╝y├╝mesinin h─▒zlanmas─▒ veya $41.02 yap─▒sal deste─şin k─▒r─▒lmas─▒. |
| **ABCL** | `$10.82` (`Yahoo v8`) | `PREPARED_ASSUMPTIONS_ONLY` | `NOT_AVAILABLE` (`NOT_EXECUTED`) | `BEARISH` | `null / null / null` | **B:** Biyoteknoloji i┼ş ortakl─▒klar─▒ndan gelen erken gelir ($0.07B) ticari ├Âl├ğe─şe hen├╝z ula┼şmad─▒. **M:** Nakit pisti 4.99 y─▒l ($164M nakit) sa─şlam tampon sunsa da ROIC -%15.5, EBITDA marj─▒ -%258.6 ve SBC %72.0. **D:** EV/Sales 48.88x ├ğok y├╝ksek beklenti i├ğeriyor; fiyat SMA50 ($11.82) alt─▒nda (`s_tech = -0.2332`). **Mk:** HIGH_VOLATILITY (VIX=24.61, DXY=105.92, US10Y=%4.86); XLV 60G=+5.94% vs SPY -8.44%. | Faz-3 / ortak program klinik kilometre ta┼şlar─▒ veya $9.53 A3 yap─▒sal deste─şinin k─▒r─▒lmas─▒. |

## 15. Karar Gerek├ğeleri ve Kataliz├Âr / Tetikleyici Haritas─▒ (`B├Âl├╝m 87.3` `reasons_top3`)
1. **Sistem ve ├çal─▒┼şma Zaman─▒ Kilidi (`COLD_START` + `0 .py`):** `ARFEZ_AI_v7.0` ┼şartnamesinde ├╝retim kodu ve `OOS >= 200` kalibrasyon havuzu mevcut de─şildir; `S_news = NOT_COMPUTED_BY_AGENT`, `Forecast 1D/5D/20D = NOT_AVAILABLE`, `S_macro_regime = null`, `S_cross_asset = null`, `S_sector = null` ve `S_Regime = null` nedeniyle `BUY_CANDIDATE` ├╝retimi imk├óns─▒zd─▒r.
2. **Portf├Ây Mutabakat ve A4 Veto Kilidi (`BLOCKED_BY_RECONCILIATION`):** A├ğ─▒k 3 ABD pozisyonunun `16.11` maliyet birimi (`$297/$198/$198`), `Stop_init / HWM / running_peak_equity` ve `comm = MISSING` bo┼şluklar─▒ ├ğ├Âz├╝lmeden hem Kill Switch g├╝venilirli─şi hem `Q_final` s─▒f─▒r (`null`) kilidindedir; a├ğ─▒k pozisyonlar `HOLD` kal─▒r.
3. **Sembol ve Rejim Kataliz├Ârleri:** `HIGH_VOLATILITY` (`VIX=24.61`, `DXY=105.92`, `US10Y=%4.86`) ortam─▒nda `MU` `17.12 AMC` Q1 FY27 bilan├ğosu (`76.8` T-1G blackout + `SKHY` `0.9115` korelasyon), `VRNS/SYNA/PAYO` aktif M&A anla┼şmalar─▒, `CRWV` `$10.57B` k─▒sa vadeli bor├ğ vade duvar─▒ ve `CRM/COF` DCF ucuzlu─şu vs k─▒r─▒k teknik momentum izlenecek ana kataliz├Ârlerdir (*t├╝m `25+19` sembol `reasons_top3` dizileri ┬ğ22 JSON zarf─▒ndad─▒r*).

## 16. Kar┼ş─▒ Tez (`bear_case`) ve ├çeli┼şen Fakt├Ârlerin ├ç├Âz├╝m├╝ (`conflicting_factors`)
- **Portf├Ây Kar┼ş─▒ Tezi (`bear_case`):** `%63.62` `T-BILL_4W` nakit kalkan─▒na ra─şmen a├ğ─▒k `%36.38` ABD sepeti yaln─▒z 2 teknoloji/ileti┼şim devine (`GOOGL %14.55`, `META %11.09`) ve 1 FPI bellek ADR'─▒na (`SKHY %10.74`) yo─şunla┼şm─▒┼şt─▒r. `VIX >= 20` d├Âneminde ikili korelasyonlar `0.01ÔÇô0.04`'ten `0.70ÔÇô0.72`'ye s─▒├ğramakta, `SKHY` 110G tarih├ğesi y├╝z├╝nden `2008/2020/2022` stres ve 252G VaR ├Âl├ğ├╝mleri `PARTIAL / null` kalmaktad─▒r. `17.12` `MU` bilan├ğosu `SKHY` ├╝zerinden ani gap ┼şoku yaratabilir.
- **Adaylar Kar┼ş─▒ Tezi & ├ç├Âz├╝len ├çeli┼şkiler (`conflicting_factors`):** `CRM (+%46.7 MoS)` ve `COF (+%29.4 MoS)` temel ucuzlu─şa ra─şmen derin teknik d├╝┼ş├╝┼ştedir (`RSI 24.2 / 22.4`); `COF/CENX/GLXY` yap─▒sal pivotlar─▒ k─▒r─▒lm─▒┼şt─▒r (`INVALID_STRUCTURAL_STOP_ABOVE_ENTRY`). Muhafazak├ór ├ğ├Âz├╝m gere─şi t├╝m `10` aktif `SPEC_CONFLICT` ve `5` `SPEC_GAP` korunarak s─▒f─▒r yeni pozisyon (`WAIT`) tercih edilmi┼ştir (*sembol bazl─▒ tam `bear_case` ve `conflicting_factors` ┬ğ22 JSON'dad─▒r*).

## 17. Ge├ğersizle┼şme ┼Şartlar─▒ (`invalidation_conditions`), `next_evaluation_trigger` ve `user_override`
- **Portf├Ây & Sistem Ge├ğersizle┼şme ┼Şartlar─▒:** (1) Kullan─▒c─▒n─▒n `16.11.2026` birim/toplam maliyetini, `initial_stop / current_stop`, `HWM`, `running_peak_equity` ve `ASELS` ayr─▒m─▒n─▒ yaz─▒l─▒ onaylamas─▒; (2) `ARFEZ_AI_v7.0` ├╝retim Python/SQL motorunun ├ğal─▒┼şt─▒r─▒larak `S_news`, `S_macro`, `S_cross_asset`, `S_sector`, `S_Regime` ve `Stop_ATR` ├╝retmesi; (3) `OOS >= 200` ile `COLD_START`'tan ├ğ─▒k─▒lmas─▒; (4) `SKHY` i├ğin 252G VaR/XBRL kural─▒n─▒n Sahip taraf─▒ndan netle┼ştirilmesi.
- **`next_evaluation_trigger`:** Kullan─▒c─▒ mutabakat onay─▒ + `17.12.2026 AMC` `MU` bilan├ğosu sonras─▒ (`18.12` a├ğ─▒l─▒┼ş+30dk) ve sonraki tamamlanm─▒┼ş EOD kesiti.
- **`user_override`:** `null` *(manuel portf├Âyde zorlay─▒c─▒ kullan─▒c─▒ ge├ğersiz k─▒lmas─▒ yoktur)*.

## 18. Risk Uyar─▒lar─▒, G├╝venlik Kontrolleri ve Veri Kalitesi ├ûzeti (`76.9`, `76.12` & `80A.4`)
- **G├╝venlik Taramas─▒ (`76.12`):** Harici SEC metinleri ve `deanfi-data` JSON kay─▒tlar─▒ `UNTRUSTED_DATA` olarak ayr─▒┼şt─▒r─▒lm─▒┼ş; **`SECURITY_PROMPT_INJECTION_ATTEMPT = 0`** bulgu saptanm─▒┼şt─▒r.
- **Data Sanity Guard (`80A.4`):** `SKHY` XBRL eksikli─şi, `S_Regime = null` ve portf├Ây maliyet ├ğeli┼şkisinde a├ğ─▒k pozisyonlarda asla zorla sat─▒┼ş tetiklenmez; yaln─▒zca `HOLD` ve uyar─▒ etiketi verilir.
- **Veri Kalitesi & Eksikler (`76.9`):** `US EOD 2026-12-14`, `CBOE VIX`, `US Treasury` = `VALID`; `macro_quality_status` (`NH-NL`, `%>50/200SMA`), `SKHY XBRL`, `comm`, `FRED 252G HY OAS CSV` = `MISSING`; `S_analyst`, `S_options`, `1D/5D/20D Forecast`, `3M Say─▒sal Hedef` = `NOT_AVAILABLE`; `avg_entry_price` = `CONFLICT`; `L1 NBBO` = `INFERRED`; `S_news`, `Q_final`, `VaR_252D`, `Exit_Risk_Score` = `NOT_COMPUTED`.

## 19. Epistemolojik ve Altyap─▒ D├╝r├╝stl├╝k Beyan─▒
- **Depo Ger├ğekli─şi:** `ARFEZ_AI_v6.2.1_FINAL` deposunda ├ğal─▒┼şan `.py` / `SQLite` ├╝retim motoru yoktur (`0 .py`, `RUNTIME_UNVERIFIED`, `NONE_STATELESS`). Bu rapordaki t├╝m makro/sekt├Âr ba─şlam hesaplamalar─▒ do─şrulanm─▒┼ş ham verilere dayal─▒ tan─▒ kontrolleridir; **motor ├ğ─▒kt─▒s─▒ym─▒┼ş gibi sahte `ARFEZ_Score`, `Exit_Risk_Score`, `P10/P50/P90`, `3M` hedef fiyat veya `Q_final` ├╝retilmemi┼ştir (`┬ğ74 ─░lke 4`)**.
- **Sahte S─▒f─▒r / `false` Yasa─ş─▒ & `AK-10`:** Hesaplanamayan hi├ğbir metrikte `0` veya sahte `false` kullan─▒lmam─▒┼ş (`null` + `NOT_COMPUTED` / `NOT_AVAILABLE`), de─şi┼şiklik yaln─▒zca `AK-10` operasyonel senkronizasyonu s─▒n─▒r─▒nda tutulmu┼ştur. ├ç─▒kt─▒ `LOCAL_WORKSPACE_ONLY` olup GitHub'a push edilmemi┼ştir.

## 20. `OWNER_DECISION_REQUIRED` / `AK-01..AK-10` A├ğ─▒k Konu Etkisi
- **Mevcut Karara Do─şrudan Etki Eden A├ğ─▒k Sahip Kararlar─▒:** `AK-03` (`Crowding_Score` katsay─▒ kilidi), `AK-10` (├ğoklu ajan prompt senkronizasyonunun kod yerine ge├ğmemesi), `E.5` (`14` adet `SAT` alt-motor ├ğeli┼şkisi), `79.1` `Stop_ATR` rejim e┼şikleri, `VAR_252D` 6 yeniden ├╝retilebilirlik kriteri ve `79A.4` kesirli lot (`MANUAL_PORTFOLIO`) kural─▒ ├ğ├Âz├╝lmeden Faz-1 otomatik skorlama ve ger├ğek boyutland─▒rma `BLOCKED` kalmaya devam edecektir.

## 21. Kapan─▒┼ş ├ûzeti, Tamamlanamayan / Bloklu Kalemler (`A0 [GOOGLE AI_3]` A┼şama-8 Devri)
- **Tekrars─▒zl─▒k ve Karar ├ûzeti:** Portf├Âydeki **3 a├ğ─▒k ABD pozisyonu ÔåÆ `HOLD`**, **`ASELS` ÔåÆ `UNIVERSE_OUT_OF_SCOPE / FAZ_2_PASIF`**, **22 uygun aday ÔåÆ `WAIT`** (`BUY_CANDIDATE = 0`), **18 evren d─▒┼ş─▒ aday ÔåÆ `REJECT`** (`UNIVERSE_INELIGIBLE`).
- **Bloklu Kalem ├çapraz Referanslar─▒:** Portf├Ây maliyet/stop mutabakat─▒ (`Bkz. B├Âl├╝m 9, 11, 12`), `0 .py` / `COLD_START` / `S_news` / `1D-5D-20D` eksikli─şi (`Bkz. B├Âl├╝m 4, 13, 19`), `macro_quality_status = MISSING` / `FRED` (`Bkz. B├Âl├╝m 5, 6`), `S_sector` medyan eksikli─şi (`Bkz. B├Âl├╝m 7`), `10 SPEC_CONFLICT` + `AK/ODR` a├ğ─▒klar─▒ (`Bkz. B├Âl├╝m 9, 20`). `A0 (Google AI_3)` A┼şama-8 son denetimine devredilmi┼ştir.

## 22. Makine-Okur ─░zlenebilir Kan─▒t JSON Zarf─▒
```json
{
  "analysis_id": "ARFEZ-20261216-0755Z-01",
  "session_id": "SES-20261216-16122026-V70",
  "agent_id": "A5_GEMINI",
  "workflow_mode": "OPERATIONAL_MULTI_AGENT",
  "workflow_sequence": [
    "A0_GOOGLE_AI_3",
    "A1_GOOGLE",
    "A2_GOOGLE_AI_2",
    "A3_GOOGLE_AI_4",
    "A4_GOOGLE_AI_5",
    "A0_GOOGLE_AI_3_STAGE6_CROSS_AUDIT",
    "A5_GEMINI_STAGE7_SYNTHESIS",
    "A0_GOOGLE_AI_3_STAGE8_FINAL_AUDIT"
  ],
  "binding_spec": {
    "verified_file": "ARFEZ_AI_v7.0.md",
    "canonical_url": "https://github.com/ArfezAI/ARFEZ_AI_v6.2.1_FINAL/blob/main/ARFEZ_AI_v7.0.md",
    "internal_revision_ref": "DOCUMENT_VERSION=7.0 / 2026-12-11 (Blob SHA c35f106f2deb05b1498ce7d619b1e1e5d04ad4de)"
  },
  "target_file": "16122026_GEMINI.md",
  "decision_time_utc": "2026-12-16T07:55:19Z",
  "asof_date": "2026-12-14",
  "data_timestamp": "2026-12-14T21:00:00Z",
  "a0_stage6_status": "READY_WITH_LIMITATIONS",
  "agent_files_audit": {
    "A0_GOOGLE_AI_3": "16122026_GOOGLE_AI_3_KOORDINATOR.md + 16122026_GOOGLE_AI_3_CAPRAZDENETCI.md",
    "A1_GOOGLE": "16122026_GOOGLE_AI_1.md",
    "A2_GOOGLE_AI_2": "16122026_GOOGLE_AI_2.md",
    "A3_GOOGLE_AI_4": "16122026_GOOGLE_AI_4.md",
    "A4_GOOGLE_AI_5": "16122026_GOOGLE_AI_5.md",
    "naming_status": "NAMING_STANDARD_DEVIATION"
  },
  "a4_risk_audit": {
    "a4_agent_id": "A4_GOOGLE_AI_5",
    "a4_source_file": "16122026_GOOGLE_AI_5.md",
    "audit_mode": "BLIND_AUDIT_EXECUTED",
    "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
    "provider_family_review_mode": "SOURCE_CONSISTENCY_REVIEW + SPEC_COMPLIANCE_REVIEW",
    "a4_veto_active": true,
    "reconciliation_status": "BLOCKED_BY_RECONCILIATION"
  },
  "runtime_status": "RUNTIME_UNVERIFIED",
  "write_capability": "LOCAL_WORKSPACE_ONLY",
  "market_regime": "HIGH_VOLATILITY",
  "macro_quality_status": "MISSING",
  "macro_context_status": "WARNING",
  "macro_context_warning": [
    "FRED_CSV_DIRECT_FETCH_TIMEOUT (BAMLH0A0HYM2, INDPRO, PAYEMS, CPIAUCSL)",
    "FED_G17_NOV2026_POST_DECISION_TIME (14:15Z > 07:55:19Z; Oct 2026 -0.4% PIT-valid)",
    "BREADTH_METRICS_MISSING (NH-NL, %>50SMA, %>200SMA) -> S_Regime_78A_6 BLOCKED"
  ],
  "phase_1_locks": {
    "LIVE_EXECUTION_ALLOWED": false,
    "AUTO_EXECUTE_DEFAULT": false,
    "PHASE_1_CORE_ONLY": true,
    "ENABLE_PYRAMIDING": false,
    "ENABLE_ASYMMETRIC_TPSL": false,
    "ENABLE_CAPITAL_ROTATION": false,
    "ENABLE_S_VOLUME_INST": false,
    "ENABLE_S_VALUATION": false
  },
  "system_parameters": {
    "CALIBRATION_MODE": "COLD_START",
    "calibration_evidence_status": "UNVERIFIED_DEFAULT_COLD_START",
    "L2_L3_DATA_AVAILABLE": false,
    "KELLY_ENABLED": false,
    "CASH_DEFAULT": "T-BILL_4W"
  },
  "macro_cross_sector_scores": {
    "calculation_method": "NOT_EXECUTED",
    "calculation_status": "NOT_COMPUTED",
    "S_macro_regime_78_6": null,
    "S_cross_asset_78_6": null,
    "S_sector_78_7_by_symbol": {
      "GOOGL": null,
      "META": null,
      "SKHY": null,
      "MU": null,
      "CRM": null,
      "COF": null,
      "ETR": null,
      "LNT": null,
      "INTC": null,
      "XEL": null,
      "MCHP": null,
      "AEE": null,
      "CG": null,
      "TTMI": null,
      "BGC": null,
      "CENX": null,
      "SONO": null,
      "RUN": null,
      "VRNS": null,
      "SYNA": null,
      "PAYO": null,
      "CRWV": null,
      "GLXY": null,
      "TPG": null,
      "ABCL": null
    },
    "S_Regime_78A_6": null,
    "S_Regime_coverage": "BLOCKED"
  },
  "horizons_summary": {
    "canonical_78_5": [
      "1D",
      "5D",
      "20D"
    ],
    "canonical_forecast_status": "NOT_AVAILABLE",
    "operational_non_canonical": [
      "3M"
    ]
  },
  "three_month_scenarios": [
    {
      "symbol": "GOOGL",
      "is_canonical_78_5": false,
      "scenario_only": true,
      "scenario_logic_status": "PREPARED_ASSUMPTIONS_ONLY",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_AVAILABLE",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "current_price": 266.59,
      "source_url": "https://query1.finance.yahoo.com/v8/finance/chart/GOOGL",
      "source_type": "TERTIARY_FALLBACK",
      "published_at": "2026-12-14T21:00:00Z",
      "available_at": "2026-12-14T21:00:00Z",
      "asof_date": "2026-12-14",
      "retrieved_at": "2026-12-16T07:55:19Z",
      "revision_no": 1,
      "quality_status": "VALID",
      "direction": "NEUTRAL",
      "bear_target_price": null,
      "base_target_price": null,
      "bull_target_price": null,
      "assumptions": {
        "growth": "Bulut ve arama gelirleri %12+ art─▒┼ş─▒n─▒ korur ancak TTM $159.8B AI CapEx temposu 3M FCF d├Ân├╝┼ş├╝m├╝n├╝ (0.08x) bask─▒lar.",
        "margin": "Br├╝t marj %60.9'da g├╝├ğl├╝ kalsa da CapEx/amortisman art─▒┼ş─▒ i┼şletme marj─▒ geni┼şlemesini s─▒n─▒rlar.",
        "valuation": "FY25 norm DCF adil de─şeri ($58.27) mevcut fiyat─▒n alt─▒nda; y├╝ksek CapEx d├Âneminde ├ğarpan geni┼şlemesi DXY > 105 ve VIX 24.61 alt─▒nda k─▒s─▒tl─▒.",
        "macro": "HIGH_VOLATILITY (VIX=24.61, DXY=105.92, US10Y=%4.86); XLC 60G=-1.77% vs SPY -8.44%."
      },
      "invalidation_conditions": "AI CapEx rehberli─şinde belirgin yava┼şlama + TTM FCF/NI > 0.50x toparlanmas─▒ veya SPY SMA50 ├╝zeri kal─▒c─▒ d├Ân├╝┼ş."
    },
    {
      "symbol": "META",
      "is_canonical_78_5": false,
      "scenario_only": true,
      "scenario_logic_status": "PREPARED_ASSUMPTIONS_ONLY",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_AVAILABLE",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "current_price": 659.14,
      "source_url": "https://query1.finance.yahoo.com/v8/finance/chart/META",
      "source_type": "TERTIARY_FALLBACK",
      "published_at": "2026-12-14T21:00:00Z",
      "available_at": "2026-12-14T21:00:00Z",
      "asof_date": "2026-12-14",
      "retrieved_at": "2026-12-16T07:55:19Z",
      "revision_no": 1,
      "quality_status": "VALID",
      "direction": "NEUTRAL",
      "bear_target_price": null,
      "base_target_price": null,
      "bull_target_price": null,
      "assumptions": {
        "growth": "Reklam geliri %15+ ivmesini korur, ancak Reality Labs/AI altyap─▒ ($104.4B TTM CapEx) serbest nakit ak─▒┼ş─▒ ├╝zerinde bask─▒ yarat─▒r.",
        "margin": "Br├╝t marj %81.0 sa─şlam; EBITDA marj─▒nda g├Âr├╝len hafif daralma (%46.0 ÔåÆ %43.2) devam ederse k├órl─▒l─▒k bask─▒lan─▒r.",
        "valuation": "FY25 norm DCF ($151.77) fiyat─▒n olduk├ğa alt─▒nda; teknik momentum pozitif (+0.4298) olsa da y├╝ksek volatilite rejiminde primlenme s─▒n─▒rl─▒.",
        "macro": "HIGH_VOLATILITY (VIX=24.61, DXY=105.92, US10Y=%4.86); XLC 60G=-1.77% vs SPY -8.44%."
      },
      "invalidation_conditions": "AI CapEx disiplini ile EBITDA marj─▒n─▒n %46 ├╝zerine d├Ânmesi veya META'n─▒n $552.80 yap─▒sal stop alt─▒na sarkmas─▒."
    },
    {
      "symbol": "SKHY",
      "is_canonical_78_5": false,
      "scenario_only": true,
      "scenario_logic_status": "PREPARED_ASSUMPTIONS_ONLY",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_AVAILABLE",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "current_price": 124.14,
      "source_url": "https://query1.finance.yahoo.com/v8/finance/chart/SKHY",
      "source_type": "TERTIARY_FALLBACK",
      "published_at": "2026-12-14T21:00:00Z",
      "available_at": "2026-12-14T21:00:00Z",
      "asof_date": "2026-12-14",
      "retrieved_at": "2026-12-16T07:55:19Z",
      "revision_no": 1,
      "quality_status": "VALID",
      "direction": "NEUTRAL",
      "bear_target_price": null,
      "base_target_price": null,
      "bull_target_price": null,
      "assumptions": {
        "growth": "HBM/DRAM AI bellek talebi g├╝├ğl├╝ seyretse de son 60G'de -%33.8 d├╝┼ş├╝┼ş ve 17.12 MU bilan├ğosu bellek grubunda oynakl─▒─ş─▒ y├╝ksek tutar.",
        "margin": "SEC XBRL mali tablosu eksik (`MISSING`); Kore K-IFRS marj verileri hen├╝z ARFEZ veri hatt─▒na entegre edilmedi.",
        "valuation": "1 ADS = 0.10 KRW adi hisse baz─▒nda de─şerleme ├ğarpan─▒ do─şrulanmam─▒┼ş (`MISSING`); MU ile ¤ü=0.9115 korelasyonu sekt├Âr hassasiyetini art─▒r─▒r.",
        "macro": "HIGH_VOLATILITY (VIX=24.61, DXY=105.92, US10Y=%4.86); XLK 60G=-19.20% vs SPY -8.44%."
      },
      "invalidation_conditions": "SK hynix 20-F/F-1 XBRL finansallar─▒n─▒n sisteme girilmesi, 17.12 MU bilan├ğosu sonras─▒ bellek fiyatlamas─▒ ve $101.29 yap─▒sal destek testi."
    },
    {
      "symbol": "MU",
      "is_canonical_78_5": false,
      "scenario_only": true,
      "scenario_logic_status": "PREPARED_ASSUMPTIONS_ONLY",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_AVAILABLE",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "current_price": 739.65,
      "source_url": "https://query1.finance.yahoo.com/v8/finance/chart/MU",
      "source_type": "TERTIARY_FALLBACK",
      "published_at": "2026-12-14T21:00:00Z",
      "available_at": "2026-12-14T21:00:00Z",
      "asof_date": "2026-12-14",
      "retrieved_at": "2026-12-16T07:55:19Z",
      "revision_no": 1,
      "quality_status": "VALID",
      "direction": "NEUTRAL",
      "bear_target_price": null,
      "base_target_price": null,
      "bull_target_price": null,
      "assumptions": {
        "growth": "17.12.2026 AMC Q1 FY27 bilan├ğosu (`EPS tah. $39.39`, `Gelir tah. $63.85B`) 3M y├Ân├╝n├╝ belirleyecek ana kataliz├Ârd├╝r.",
        "margin": "ROIC %82.4 ve net nakit ($35.6B) zirvede; ancak bellek d├Âng├╝s├╝nde DSO y├╝kselmesi (73.7 ÔåÆ 87.1) marj normalle┼şmesi riskini ta┼ş─▒r.",
        "valuation": "DCF ($484.91) y├╝ksek beta (3.43) ve %21.86 WACC nedeniyle mevcut $739.65 fiyat─▒n %34.4 alt─▒nda iskonto veriyor.",
        "macro": "HIGH_VOLATILITY (VIX=24.61, DXY=105.92, US10Y=%4.86); XLK 60G=-19.20% vs SPY -8.44%."
      },
      "invalidation_conditions": "17.12 Q1 FY27 bilan├ğosunda >┬▒%5/%10 gap a├ğ─▒l─▒┼ş─▒ veya DSO/stok d├Âng├╝s├╝n├╝n belirgin bozulmas─▒."
    },
    {
      "symbol": "CRM",
      "is_canonical_78_5": false,
      "scenario_only": true,
      "scenario_logic_status": "PREPARED_ASSUMPTIONS_ONLY",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_AVAILABLE",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "current_price": 164.5,
      "source_url": "https://query1.finance.yahoo.com/v8/finance/chart/CRM",
      "source_type": "TERTIARY_FALLBACK",
      "published_at": "2026-12-14T21:00:00Z",
      "available_at": "2026-12-14T21:00:00Z",
      "asof_date": "2026-12-14",
      "retrieved_at": "2026-12-16T07:55:19Z",
      "revision_no": 1,
      "quality_status": "VALID",
      "direction": "BULLISH",
      "bear_target_price": null,
      "base_target_price": null,
      "bull_target_price": null,
      "assumptions": {
        "growth": "Q3 FY27 sonras─▒ (+%19.2 EPS s├╝rprizi) Rule of 40 (%41.5) kurumsal yaz─▒l─▒m talebini koruyor; ancak 60G'de -%30.9 geri ├ğekildi.",
        "margin": "G├╝├ğl├╝ FCF/NI (1.50x); buna kar┼ş─▒n uzun vadeli borcun $39.3B'ye ├ğ─▒kmas─▒ (ND/EBITDA 3.36x) faiz gideri takibini gerektirir.",
        "valuation": "DCF baz adil de─şer ($241.39, +%46.7 MoS) belirgin ucuzluk sunuyor; fakat RSI 24.24 a┼ş─▒r─▒ sat─▒mda ve fiyat SMA50 ($213.19) alt─▒nda.",
        "macro": "HIGH_VOLATILITY (VIX=24.61, DXY=105.92, US10Y=%4.86); XLK 60G=-19.20% vs SPY -8.44%."
      },
      "invalidation_conditions": "Kurumsal AI yaz─▒l─▒m harcamalar─▒nda daralma veya bor├ğ y├╝k├╝n├╝n FCF d├Ân├╝┼ş├╝m├╝n├╝ 1.0x alt─▒na ├ğekmesi."
    },
    {
      "symbol": "COF",
      "is_canonical_78_5": false,
      "scenario_only": true,
      "scenario_logic_status": "PREPARED_ASSUMPTIONS_ONLY",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_AVAILABLE",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "current_price": 168.14,
      "source_url": "https://query1.finance.yahoo.com/v8/finance/chart/COF",
      "source_type": "TERTIARY_FALLBACK",
      "published_at": "2026-12-14T21:00:00Z",
      "available_at": "2026-12-14T21:00:00Z",
      "asof_date": "2026-12-14",
      "retrieved_at": "2026-12-16T07:55:19Z",
      "revision_no": 1,
      "quality_status": "VALID",
      "direction": "NEUTRAL",
      "bear_target_price": null,
      "base_target_price": null,
      "bull_target_price": null,
      "assumptions": {
        "growth": "Discover birle┼şmesi sonras─▒ kart portf├Ây├╝ ├Âl├ğe─şi b├╝y├╝m├╝┼ş durumda; 11-26 ayl─▒k NCO (%2.73) ve NPL (%0.88) verileri stabil.",
        "margin": "NIM %8.41 ve 9M26 ROTCE %17.04 g├╝├ğl├╝; LLR/Loans %4.92 kar┼ş─▒l─▒k oran─▒ makro yava┼şlamada tampon sa─şl─▒yor.",
        "valuation": "Banka P/TBV modeli ($217.65, +%29.4 MoS) de─şer sunuyor; ancak teknik k─▒r─▒l─▒m (RSI 22.39, N=5 yap─▒sal pivot k─▒r─▒k) nedeniyle d├╝┼ş├╝┼ş trendi bask─▒n.",
        "macro": "HIGH_VOLATILITY (VIX=24.61, DXY=105.92, US10Y=%4.86); XLF 60G=-3.94% vs SPY -8.44%."
      },
      "invalidation_conditions": "Kredi kart─▒ temerr├╝tlerinin (NCO > %3.5) s─▒├ğramas─▒ veya fiyat─▒n $180 ├╝zerinde yeni higher-low yap─▒s─▒ kuramamas─▒."
    },
    {
      "symbol": "ETR",
      "is_canonical_78_5": false,
      "scenario_only": true,
      "scenario_logic_status": "PREPARED_ASSUMPTIONS_ONLY",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_AVAILABLE",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "current_price": 100.44,
      "source_url": "https://query1.finance.yahoo.com/v8/finance/chart/ETR",
      "source_type": "TERTIARY_FALLBACK",
      "published_at": "2026-12-14T21:00:00Z",
      "available_at": "2026-12-14T21:00:00Z",
      "asof_date": "2026-12-14",
      "retrieved_at": "2026-12-16T07:55:19Z",
      "revision_no": 1,
      "quality_status": "VALID",
      "direction": "NEUTRAL",
      "bear_target_price": null,
      "base_target_price": null,
      "bull_target_price": null,
      "assumptions": {
        "growth": "D├╝zenlenmi┼ş ┼şebeke yat─▒r─▒mlar─▒ ├Âng├Âr├╝lebilir gelir sa─şlar; ancak y├╝ksek bor├ğlanma maliyetleri b├╝y├╝meyi s─▒n─▒rlar.",
        "margin": "Faiz kar┼ş─▒lama (1.81x) ve ND/EBITDA (5.91x) k─▒r─▒lgan; CapEx yo─şunlu─şu FCF'yi negatif tutuyor.",
        "valuation": "EV/RAB proxy (1.38x) makul banttad─▒r; 10Y ABD tahvilinin %4.86 seviyesinde seyri altyap─▒ ├ğarpanlar─▒n─▒ bask─▒lar.",
        "macro": "HIGH_VOLATILITY (VIX=24.61, DXY=105.92, US10Y=%4.86); XLU 60G=+2.55% vs SPY -8.44%."
      },
      "invalidation_conditions": "ABD 10Y tahvil faizinin %5.25 ├╝zerine ├ğ─▒kmas─▒ veya d├╝zenleyici tarife onaylar─▒n─▒n gecikmesi."
    },
    {
      "symbol": "LNT",
      "is_canonical_78_5": false,
      "scenario_only": true,
      "scenario_logic_status": "PREPARED_ASSUMPTIONS_ONLY",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_AVAILABLE",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "current_price": 69.82,
      "source_url": "https://query1.finance.yahoo.com/v8/finance/chart/LNT",
      "source_type": "TERTIARY_FALLBACK",
      "published_at": "2026-12-14T21:00:00Z",
      "available_at": "2026-12-14T21:00:00Z",
      "asof_date": "2026-12-14",
      "retrieved_at": "2026-12-16T07:55:19Z",
      "revision_no": 1,
      "quality_status": "VALID",
      "direction": "NEUTRAL",
      "bear_target_price": null,
      "base_target_price": null,
      "bull_target_price": null,
      "assumptions": {
        "growth": "Reg├╝le elektrik/gaz da─ş─▒t─▒m─▒nda istikrarl─▒ taban b├╝y├╝mesi, $2.28B ┼şebeke CapEx program─▒yla destekleniyor.",
        "margin": "Y├╝ksek CapEx nedeniyle FCF negatif (nakit pisti 0.12y); s├╝rekli sermaye piyasas─▒/bor├ğ eri┼şimi kritik.",
        "valuation": "EV/RAB 1.49x akran grubuna g├Âre hafif primli; son 60G'de XLU ile paralel (+%6.42) defansif kald─▒.",
        "macro": "HIGH_VOLATILITY (VIX=24.61, DXY=105.92, US10Y=%4.86); XLU 60G=+2.55% vs SPY -8.44%."
      },
      "invalidation_conditions": "Faiz kar┼ş─▒lama oran─▒n─▒n (1.76x) 1.5x alt─▒na d├╝┼şmesi veya $62.19 yap─▒sal deste─şin k─▒r─▒lmas─▒."
    },
    {
      "symbol": "INTC",
      "is_canonical_78_5": false,
      "scenario_only": true,
      "scenario_logic_status": "PREPARED_ASSUMPTIONS_ONLY",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_AVAILABLE",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "current_price": 51.86,
      "source_url": "https://query1.finance.yahoo.com/v8/finance/chart/INTC",
      "source_type": "TERTIARY_FALLBACK",
      "published_at": "2026-12-14T21:00:00Z",
      "available_at": "2026-12-14T21:00:00Z",
      "asof_date": "2026-12-14",
      "retrieved_at": "2026-12-16T07:55:19Z",
      "revision_no": 1,
      "quality_status": "VALID",
      "direction": "BEARISH",
      "bear_target_price": null,
      "base_target_price": null,
      "bull_target_price": null,
      "assumptions": {
        "growth": "D├Âk├╝mhane (Foundry) d├Ân├╝┼ş├╝m├╝ y├╝ksek sermaye t├╝ketirken gelir/pazar pay─▒ bask─▒s─▒ devam ediyor.",
        "margin": "Br├╝t marj %56.0'dan %39.9'a darald─▒ (-16.1 puan); ROIC %1.3 < WACC %18.0 ve +%5.8 hisse seyrelmesi ciddi erozyon yarat─▒yor.",
        "valuation": "Negatif FCFF/├Âzsermaye k├Âpr├╝s├╝ (-$2.11) mevcut; HIGH_VOLATILITY rejiminde y├╝ksek beta (3.18) k─▒r─▒lganl─▒─ş─▒ art─▒r─▒yor.",
        "macro": "HIGH_VOLATILITY (VIX=24.61, DXY=105.92, US10Y=%4.86); XLK 60G=-19.20% vs SPY -8.44%."
      },
      "invalidation_conditions": "D├Âk├╝mhane segmentinde somut d─▒┼ş m├╝┼şteri hacim anla┼şmas─▒ ve br├╝t marj─▒n %45 ├╝zerine toparlanmas─▒."
    },
    {
      "symbol": "XEL",
      "is_canonical_78_5": false,
      "scenario_only": true,
      "scenario_logic_status": "PREPARED_ASSUMPTIONS_ONLY",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_AVAILABLE",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "current_price": 76.98,
      "source_url": "https://query1.finance.yahoo.com/v8/finance/chart/XEL",
      "source_type": "TERTIARY_FALLBACK",
      "published_at": "2026-12-14T21:00:00Z",
      "available_at": "2026-12-14T21:00:00Z",
      "asof_date": "2026-12-14",
      "retrieved_at": "2026-12-16T07:55:19Z",
      "revision_no": 1,
      "quality_status": "VALID",
      "direction": "NEUTRAL",
      "bear_target_price": null,
      "base_target_price": null,
      "bull_target_price": null,
      "assumptions": {
        "growth": "─░letim/da─ş─▒t─▒m altyap─▒s─▒ talep art─▒┼ş─▒yla dengeli; ancak %10Y %4.86 faiz ortam─▒nda finansman maliyeti y├╝ksek.",
        "margin": "Y├╝ksek kald─▒ra├ğ (ND/EBITDA 12.14x, $12.69B CapEx) FCF'yi negatifte tutuyor (Runway 0.33y).",
        "valuation": "EV/RAB 1.22x ile grup i├ği g├Ârece ucuz; defansif rota ak─▒┼ş─▒nda XLU ├╝zerinde (+%6.47) tutunuyor.",
        "macro": "HIGH_VOLATILITY (VIX=24.61, DXY=105.92, US10Y=%4.86); XLU 60G=+2.55% vs SPY -8.44%."
      },
      "invalidation_conditions": "Kredi notu bask─▒s─▒ veya d├╝zenleyici sermaye geri d├Ân├╝┼ş (ROE) tavanlar─▒n─▒n d├╝┼ş├╝r├╝lmesi."
    },
    {
      "symbol": "MCHP",
      "is_canonical_78_5": false,
      "scenario_only": true,
      "scenario_logic_status": "PREPARED_ASSUMPTIONS_ONLY",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_AVAILABLE",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "current_price": 56.66,
      "source_url": "https://query1.finance.yahoo.com/v8/finance/chart/MCHP",
      "source_type": "TERTIARY_FALLBACK",
      "published_at": "2026-12-14T21:00:00Z",
      "available_at": "2026-12-14T21:00:00Z",
      "asof_date": "2026-12-14",
      "retrieved_at": "2026-12-16T07:55:19Z",
      "revision_no": 1,
      "quality_status": "VALID",
      "direction": "NEUTRAL",
      "bear_target_price": null,
      "base_target_price": null,
      "bull_target_price": null,
      "assumptions": {
        "growth": "Analog/mikrodenetleyici envanter d├╝zeltmesi s├╝r├╝yor; y├╝ksek DIO (195.1 g├╝n) toparlanma h─▒z─▒n─▒ geciktiriyor.",
        "margin": "OCF/NI 1.82x ile nakit d├Ân├╝┼ş├╝m├╝ iyi olsa da ROIC %8.6 < WACC %14.1 ve ND/EBITDA 2.85x kald─▒ra├ğ bask─▒s─▒ mevcut.",
        "valuation": "DCF ($24.14, -%57.4 MoS) y├╝ksek ger├ğekle┼şmi┼ş beta (2.22) ve iskontoyla mevcut fiyat─▒ pahal─▒ g├Âsteriyor.",
        "macro": "HIGH_VOLATILITY (VIX=24.61, DXY=105.92, US10Y=%4.86); XLK 60G=-19.20% vs SPY -8.44%."
      },
      "invalidation_conditions": "DIO'nun 150 g├╝n alt─▒na inerek sipari┼ş backlogunun toparlanmas─▒ veya $53.14 deste─şinin k─▒r─▒lmas─▒."
    },
    {
      "symbol": "AEE",
      "is_canonical_78_5": false,
      "scenario_only": true,
      "scenario_logic_status": "PREPARED_ASSUMPTIONS_ONLY",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_AVAILABLE",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "current_price": 105.78,
      "source_url": "https://query1.finance.yahoo.com/v8/finance/chart/AEE",
      "source_type": "TERTIARY_FALLBACK",
      "published_at": "2026-12-14T21:00:00Z",
      "available_at": "2026-12-14T21:00:00Z",
      "asof_date": "2026-12-14",
      "retrieved_at": "2026-12-16T07:55:19Z",
      "revision_no": 1,
      "quality_status": "VALID",
      "direction": "NEUTRAL",
      "bear_target_price": null,
      "base_target_price": null,
      "bull_target_price": null,
      "assumptions": {
        "growth": "┼Şebeke modernizasyon yat─▒r─▒mlar─▒ devam ediyor; savunmac─▒ sekt├Âr konumlanmas─▒yla 60G'de +%3.47 pozitif kald─▒.",
        "margin": "Nakit rezervinin ($12M, Runway 0.01y) ├ğok d├╝┼ş├╝k olmas─▒ k─▒sa vadeli kredi/revolver ba─ş─▒ml─▒l─▒─ş─▒n─▒ art─▒r─▒yor.",
        "valuation": "EV/RAB 1.24x iskontolu say─▒lsa da ND/EBITDA (9.49x) y├╝ksek faiz ortam─▒nda yukar─▒ potansiyeli k─▒s─▒tl─▒yor.",
        "macro": "HIGH_VOLATILITY (VIX=24.61, DXY=105.92, US10Y=%4.86); XLU 60G=+2.55% vs SPY -8.44%."
      },
      "invalidation_conditions": "K─▒sa vadeli likidite/kredi tesisinde s─▒k─▒la┼şma veya ABD 10Y > %5.20 ┼şoku."
    },
    {
      "symbol": "CG",
      "is_canonical_78_5": false,
      "scenario_only": true,
      "scenario_logic_status": "PREPARED_ASSUMPTIONS_ONLY",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_AVAILABLE",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "current_price": 35.67,
      "source_url": "https://query1.finance.yahoo.com/v8/finance/chart/CG",
      "source_type": "TERTIARY_FALLBACK",
      "published_at": "2026-12-14T21:00:00Z",
      "available_at": "2026-12-14T21:00:00Z",
      "asof_date": "2026-12-14",
      "retrieved_at": "2026-12-16T07:55:19Z",
      "revision_no": 1,
      "quality_status": "VALID",
      "direction": "BEARISH",
      "bear_target_price": null,
      "base_target_price": null,
      "bull_target_price": null,
      "assumptions": {
        "growth": "Alternatif varl─▒k fon toplama h─▒z─▒ y├╝ksek DXY/faiz ortam─▒nda yava┼şl─▒yor (S_fund_growth -1.000).",
        "margin": "Negatif OCF (-$2.08B fon ak─▒┼ş─▒) ve %11.7 SBC/gelir y├╝k├╝ serbest nakit ├╝retimini bozuyor.",
        "valuation": "EV/Sales 4.17x; teknik tarafta t├╝m ortalamalar─▒n alt─▒nda (`s_tech = -0.9043`) ve $35.23 deste─şine ├ğok yak─▒n.",
        "macro": "HIGH_VOLATILITY (VIX=24.61, DXY=105.92, US10Y=%4.86); XLF 60G=-3.94% vs SPY -8.44%."
      },
      "invalidation_conditions": "├ûzel sermaye ├ğ─▒k─▒┼şlar─▒n─▒n (realizations) h─▒zlanmas─▒ veya $35.23 yap─▒sal deste─şin k─▒r─▒lmas─▒."
    },
    {
      "symbol": "TTMI",
      "is_canonical_78_5": false,
      "scenario_only": true,
      "scenario_logic_status": "PREPARED_ASSUMPTIONS_ONLY",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_AVAILABLE",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "current_price": 59.95,
      "source_url": "https://query1.finance.yahoo.com/v8/finance/chart/TTMI",
      "source_type": "TERTIARY_FALLBACK",
      "published_at": "2026-12-14T21:00:00Z",
      "available_at": "2026-12-14T21:00:00Z",
      "asof_date": "2026-12-14",
      "retrieved_at": "2026-12-16T07:55:19Z",
      "revision_no": 1,
      "quality_status": "VALID",
      "direction": "NEUTRAL",
      "bear_target_price": null,
      "base_target_price": null,
      "bull_target_price": null,
      "assumptions": {
        "growth": "Savunma ve veri merkezi PCB talebi br├╝t marj─▒ (%22.2) desteklese de hisse 60G'de -%49.2 sert geri ├ğekildi.",
        "margin": "CapEx art─▒┼ş─▒ nedeniyle TTM FCF s─▒f─▒ra yak─▒n ($0.01B); ROIC %11.3 < WACC %18.7 de─şer yarat─▒m─▒n─▒ k─▒s─▒tl─▒yor.",
        "valuation": "DCF ($7.47) a┼ş─▒r─▒ y├╝ksek beta (3.64, WACC %18.67) alt─▒nda derin iskonto g├Âsteriyor; SKHY ile ¤ü=0.8301.",
        "macro": "HIGH_VOLATILITY (VIX=24.61, DXY=105.92, US10Y=%4.86); XLK 60G=-19.20% vs SPY -8.44%."
      },
      "invalidation_conditions": "CapEx tepe noktas─▒n─▒n ge├ğerek FCF marj─▒n─▒n >%8'e ├ğ─▒kmas─▒ veya $52.36 pivotunun k─▒r─▒lmas─▒."
    },
    {
      "symbol": "BGC",
      "is_canonical_78_5": false,
      "scenario_only": true,
      "scenario_logic_status": "PREPARED_ASSUMPTIONS_ONLY",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_AVAILABLE",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "current_price": 10.89,
      "source_url": "https://query1.finance.yahoo.com/v8/finance/chart/BGC",
      "source_type": "TERTIARY_FALLBACK",
      "published_at": "2026-12-14T21:00:00Z",
      "available_at": "2026-12-14T21:00:00Z",
      "asof_date": "2026-12-14",
      "retrieved_at": "2026-12-16T07:55:19Z",
      "revision_no": 1,
      "quality_status": "VALID",
      "direction": "NEUTRAL",
      "bear_target_price": null,
      "base_target_price": null,
      "bull_target_price": null,
      "assumptions": {
        "growth": "Faiz ve kur oynakl─▒─ş─▒ elektronik i┼şlem masas─▒ (FMX) komisyon hacimlerini destekliyor.",
        "margin": "OCF/NI 2.48x ve FCF +$0.55B ile nakit d├Ân├╝┼ş├╝m├╝ olduk├ğa temiz.",
        "valuation": "EV/Sales 2.22x; b├╝y├╝k finansallara k─▒yasla diren├ğli ancak S_tech (-0.2533) k─▒sa vadede ivme kayb─▒nda.",
        "macro": "HIGH_VOLATILITY (VIX=24.61, DXY=105.92, US10Y=%4.86); XLF 60G=-3.94% vs SPY -8.44%."
      },
      "invalidation_conditions": "─░┼şlem hacimlerinde keskin d├╝┼ş├╝┼ş veya $10.21 yap─▒sal deste─şin alt─▒na k─▒r─▒l─▒m."
    },
    {
      "symbol": "CENX",
      "is_canonical_78_5": false,
      "scenario_only": true,
      "scenario_logic_status": "PREPARED_ASSUMPTIONS_ONLY",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_AVAILABLE",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "current_price": 26.89,
      "source_url": "https://query1.finance.yahoo.com/v8/finance/chart/CENX",
      "source_type": "TERTIARY_FALLBACK",
      "published_at": "2026-12-14T21:00:00Z",
      "available_at": "2026-12-14T21:00:00Z",
      "asof_date": "2026-12-14",
      "retrieved_at": "2026-12-16T07:55:19Z",
      "revision_no": 1,
      "quality_status": "VALID",
      "direction": "BEARISH",
      "bear_target_price": null,
      "base_target_price": null,
      "bull_target_price": null,
      "assumptions": {
        "growth": "Al├╝minyum fiyatlar─▒ndaki oynakl─▒k 60G'de hisseyi -%31.1 a┼şa─ş─▒ ├ğekti; zirve tek-y─▒l verisi s├╝rd├╝r├╝lebilir de─şil.",
        "margin": "Spot ROIC %44.2 ve net nakit iyi g├Âr├╝nse de Mid-Cycle FCFF ($0.02B) normalizasyonda sert daralmaya i┼şaret ediyor.",
        "valuation": "Mid-Cycle DCF ($3.27, -%87.8 MoS) mevcut fiyatta emtia d├Âng├╝s├╝ zirve riskini fiyatl─▒yor; N=5 pivot k─▒r─▒lm─▒┼ş.",
        "macro": "HIGH_VOLATILITY (VIX=24.61, DXY=105.92, US10Y=%4.86); XLB 60G=-1.78% vs SPY -8.44%."
      },
      "invalidation_conditions": "Al├╝minyum LME fiyatlar─▒n─▒n ralli yapmas─▒ ve fiyat─▒n k─▒r─▒lan N=5 pivotunu geri almas─▒."
    },
    {
      "symbol": "SONO",
      "is_canonical_78_5": false,
      "scenario_only": true,
      "scenario_logic_status": "PREPARED_ASSUMPTIONS_ONLY",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_AVAILABLE",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "current_price": 18.37,
      "source_url": "https://query1.finance.yahoo.com/v8/finance/chart/SONO",
      "source_type": "TERTIARY_FALLBACK",
      "published_at": "2026-12-14T21:00:00Z",
      "available_at": "2026-12-14T21:00:00Z",
      "asof_date": "2026-12-14",
      "retrieved_at": "2026-12-16T07:55:19Z",
      "revision_no": 1,
      "quality_status": "VALID",
      "direction": "NEUTRAL",
      "bear_target_price": null,
      "base_target_price": null,
      "bull_target_price": null,
      "assumptions": {
        "growth": "T├╝ketici ses donan─▒m─▒ talebi ─▒l─▒ml─▒; XLY i├ğinde 60G'de +%18.29 pozitif ayr─▒┼şma g├Âsterdi.",
        "margin": "ROIC %30.2, bor├ğsuz net nakit ($0.18B) ve OCF/NI 1.61x bilan├ğo kalitesini y├╝ksek tutuyor.",
        "valuation": "DCF ($13.33, -%27.4 MoS) mevcut fiyata k─▒yasla temkinli; teknik trend (+0.4136) pozitif olsa da VIX 24.61 risk olu┼şturur.",
        "macro": "HIGH_VOLATILITY (VIX=24.61, DXY=105.92, US10Y=%4.86); XLY 60G=+3.96% vs SPY -8.44%."
      },
      "invalidation_conditions": "Tatil/yeni ├╝r├╝n sat─▒┼şlar─▒nda marj d├╝┼ş├╝┼ş├╝ veya $13.93 deste─şinin ihlali."
    },
    {
      "symbol": "RUN",
      "is_canonical_78_5": false,
      "scenario_only": true,
      "scenario_logic_status": "PREPARED_ASSUMPTIONS_ONLY",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_AVAILABLE",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "current_price": 7.09,
      "source_url": "https://query1.finance.yahoo.com/v8/finance/chart/RUN",
      "source_type": "TERTIARY_FALLBACK",
      "published_at": "2026-12-14T21:00:00Z",
      "available_at": "2026-12-14T21:00:00Z",
      "asof_date": "2026-12-14",
      "retrieved_at": "2026-12-16T07:55:19Z",
      "revision_no": 1,
      "quality_status": "VALID",
      "direction": "BEARISH",
      "bear_target_price": null,
      "base_target_price": null,
      "bull_target_price": null,
      "assumptions": {
        "growth": "Y├╝ksek politika faizi (%4.00ÔÇô%4.25 Fed) ve 10Y %4.86 konut g├╝ne┼ş enerjisi finansman─▒n─▒ bask─▒lamaya devam ediyor.",
        "margin": "ROIC %1.1 < WACC %6.0, $15.39B proje/kurumsal bor├ğ (ND/EBITDA 50.9x) ve +%19.0 seyrelme bilan├ğo riskini b├╝y├╝t├╝yor.",
        "valuation": "Negatif ├Âzsermaye k├Âpr├╝s├╝ (-$13.74); sermaye yo─şunlu─şu nedeniyle faiz duyarl─▒l─▒─ş─▒ a┼ş─▒r─▒ y├╝ksek.",
        "macro": "HIGH_VOLATILITY (VIX=24.61, DXY=105.92, US10Y=%4.86); XLI 60G=-4.48% vs SPY -8.44%."
      },
      "invalidation_conditions": "Fed'den beklenmedik h─▒zl─▒ faiz indirim sinyali ve bor├ğ/seyrelme y├╝k├╝nde kal─▒c─▒ azalma."
    },
    {
      "symbol": "VRNS",
      "is_canonical_78_5": false,
      "scenario_only": true,
      "scenario_logic_status": "PREPARED_ASSUMPTIONS_ONLY",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_AVAILABLE",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "current_price": 49.7,
      "source_url": "https://query1.finance.yahoo.com/v8/finance/chart/VRNS",
      "source_type": "TERTIARY_FALLBACK",
      "published_at": "2026-12-14T21:00:00Z",
      "available_at": "2026-12-14T21:00:00Z",
      "asof_date": "2026-12-14",
      "retrieved_at": "2026-12-16T07:55:19Z",
      "revision_no": 1,
      "quality_status": "VALID",
      "direction": "NEUTRAL",
      "bear_target_price": null,
      "base_target_price": null,
      "bull_target_price": null,
      "assumptions": {
        "growth": "Proofpoint (Thoma Bravo) birle┼şme s├╝reci nedeniyle fiyat ($49.70) i┼şlem fiyat─▒na kilitlenmi┼ş (pinned) durumda.",
        "margin": "GAAP EBIT negatif ve SBC %19.8 seviyesinde; i┼şlem ba─ş─▒ms─▒z olarak de─şil M&A arbitraj dinami─şiyle ilerliyor.",
        "valuation": "EV/Sales 7.35x M&A anla┼şmas─▒yla ├ğ─▒palanm─▒┼ş; standalone DCF uygulanamaz.",
        "macro": "HIGH_VOLATILITY (VIX=24.61, DXY=105.92, US10Y=%4.86); XLK 60G=-19.20% vs SPY -8.44%."
      },
      "invalidation_conditions": "Proofpoint birle┼şme anla┼şmas─▒nda d├╝zenleyici ret, fesih veya dava gecikmesi (`15.12 8-K`)."
    },
    {
      "symbol": "SYNA",
      "is_canonical_78_5": false,
      "scenario_only": true,
      "scenario_logic_status": "PREPARED_ASSUMPTIONS_ONLY",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_AVAILABLE",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "current_price": 116.0,
      "source_url": "https://query1.finance.yahoo.com/v8/finance/chart/SYNA",
      "source_type": "TERTIARY_FALLBACK",
      "published_at": "2026-12-14T21:00:00Z",
      "available_at": "2026-12-14T21:00:00Z",
      "asof_date": "2026-12-14",
      "retrieved_at": "2026-12-16T07:55:19Z",
      "revision_no": 1,
      "quality_status": "VALID",
      "direction": "NEUTRAL",
      "bear_target_price": null,
      "base_target_price": null,
      "bull_target_price": null,
      "assumptions": {
        "growth": "onsemi ile aktif birle┼şme anla┼şmas─▒ (`04.12 8-K`) k─▒sa vadeli fiyat hareketini ($116.00) belirliyor.",
        "margin": "Tekil olarak ROIC -%3.6 ve EBITDA marj─▒ -%3.0 bozulmu┼ş durumda; son ├ğeyrek OCF negatife d├Ând├╝.",
        "valuation": "EV/Sales 4.27x M&A s├Âzle┼şme de─şerine ba─şl─▒; standalone de─şerleme anlam─▒n─▒ yitiriyor.",
        "macro": "HIGH_VOLATILITY (VIX=24.61, DXY=105.92, US10Y=%4.86); XLK 60G=-19.20% vs SPY -8.44%."
      },
      "invalidation_conditions": "onsemi birle┼şmesinin iptali veya antitr├Âst engeli (bu halde temel zay─▒fl─▒k h─▒zla fiyatlan─▒r)."
    },
    {
      "symbol": "PAYO",
      "is_canonical_78_5": false,
      "scenario_only": true,
      "scenario_logic_status": "PREPARED_ASSUMPTIONS_ONLY",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_AVAILABLE",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "current_price": 7.19,
      "source_url": "https://query1.finance.yahoo.com/v8/finance/chart/PAYO",
      "source_type": "TERTIARY_FALLBACK",
      "published_at": "2026-12-14T21:00:00Z",
      "available_at": "2026-12-14T21:00:00Z",
      "asof_date": "2026-12-14",
      "retrieved_at": "2026-12-16T07:55:19Z",
      "revision_no": 1,
      "quality_status": "VALID",
      "direction": "NEUTRAL",
      "bear_target_price": null,
      "base_target_price": null,
      "bull_target_price": null,
      "assumptions": {
        "growth": "Nuvei birle┼şme s├Âzle┼şmesi (`12.06 & 08.09 8-K`) hisseyi ($7.19) d├╝┼ş├╝k oynakl─▒kla sabitliyor.",
        "margin": "ROIC %21.4, OCF/NI 4.74x ve net nakit pozisyonu standalone temel sa─şl─▒─ş─▒ destekliyor.",
        "valuation": "DCF ($8.07, +%12.2 MoS) Nuvei anla┼şmas─▒ tavan─▒yla s─▒n─▒rl─▒ yukar─▒ alan b─▒rak─▒yor.",
        "macro": "HIGH_VOLATILITY (VIX=24.61, DXY=105.92, US10Y=%4.86); XLF 60G=-3.94% vs SPY -8.44%."
      },
      "invalidation_conditions": "Nuvei i┼şleminin finansman veya d├╝zenleyici onayla ilgili bozulmas─▒."
    },
    {
      "symbol": "CRWV",
      "is_canonical_78_5": false,
      "scenario_only": true,
      "scenario_logic_status": "PREPARED_ASSUMPTIONS_ONLY",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_AVAILABLE",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "current_price": 39.55,
      "source_url": "https://query1.finance.yahoo.com/v8/finance/chart/CRWV",
      "source_type": "TERTIARY_FALLBACK",
      "published_at": "2026-12-14T21:00:00Z",
      "available_at": "2026-12-14T21:00:00Z",
      "asof_date": "2026-12-14",
      "retrieved_at": "2026-12-16T07:55:19Z",
      "revision_no": 1,
      "quality_status": "VALID",
      "direction": "BEARISH",
      "bear_target_price": null,
      "base_target_price": null,
      "bull_target_price": null,
      "assumptions": {
        "growth": "Gelir b├╝y├╝mesi (+%168 YoY) g├╝├ğl├╝ olsa da son 60G'de -%51.4 ├ğ├Âk├╝┼ş ve 14.12 yeni DDTL bor├ğlanmas─▒ bask─▒ kurdu.",
        "margin": "9M26 -$2.08B zarar, $46.87B bor├ğ ($10.57B <12 ay vade duvar─▒), $19.35B lease ve 0.20y nakit pisti a─ş─▒r refinansman riski ta┼ş─▒r.",
        "valuation": "EV/Sales 8.55x ($84.6B market EV) negatif EBIT/FCF ortam─▒nda y├╝ksek bor├ğ riskine a├ğ─▒k; SKHY ¤ü=0.7909.",
        "macro": "HIGH_VOLATILITY (VIX=24.61, DXY=105.92, US10Y=%4.86); XLK 60G=-19.20% vs SPY -8.44%."
      },
      "invalidation_conditions": "B├╝y├╝k ├Âl├ğekli ├Âzsermaye art─▒r─▒m─▒ olmaks─▒z─▒n k─▒sa vadeli bor├ğ vade duvar─▒n─▒n g├╝venli refinansman─▒."
    },
    {
      "symbol": "GLXY",
      "is_canonical_78_5": false,
      "scenario_only": true,
      "scenario_logic_status": "PREPARED_ASSUMPTIONS_ONLY",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_AVAILABLE",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "current_price": 8.92,
      "source_url": "https://query1.finance.yahoo.com/v8/finance/chart/GLXY",
      "source_type": "TERTIARY_FALLBACK",
      "published_at": "2026-12-14T21:00:00Z",
      "available_at": "2026-12-14T21:00:00Z",
      "asof_date": "2026-12-14",
      "retrieved_at": "2026-12-16T07:55:19Z",
      "revision_no": 1,
      "quality_status": "VALID",
      "direction": "BEARISH",
      "bear_target_price": null,
      "base_target_price": null,
      "bull_target_price": null,
      "assumptions": {
        "growth": "15.12'de $445M tahvilin nakden ├Âdenmesi olumlu olsa da kripto/dijital varl─▒k volatilitesi 60G'de -%63.9 kay─▒p getirdi.",
        "margin": "FCF -$2.14B ve broker-dealer br├╝t gelir yap─▒s─▒ nedeniyle geleneksel marj/ROIC g├Âstergeleri uygulanamaz.",
        "valuation": "K─▒r─▒k yap─▒sal pivot (`stop_struct = INVALID`) ve SKHY ile y├╝ksek korelasyon (¤ü=0.7234) teknik riski b├╝y├╝t├╝yor.",
        "macro": "HIGH_VOLATILITY (VIX=24.61, DXY=105.92, US10Y=%4.86); XLF 60G=-3.94% vs SPY -8.44%."
      },
      "invalidation_conditions": "Dijital varl─▒k piyasalar─▒nda kal─▒c─▒ toparlanma ve k─▒r─▒lan N=5 teknik yap─▒n─▒n yeniden in┼şas─▒."
    },
    {
      "symbol": "TPG",
      "is_canonical_78_5": false,
      "scenario_only": true,
      "scenario_logic_status": "PREPARED_ASSUMPTIONS_ONLY",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_AVAILABLE",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "current_price": 43.16,
      "source_url": "https://query1.finance.yahoo.com/v8/finance/chart/TPG",
      "source_type": "TERTIARY_FALLBACK",
      "published_at": "2026-12-14T21:00:00Z",
      "available_at": "2026-12-14T21:00:00Z",
      "asof_date": "2026-12-14",
      "retrieved_at": "2026-12-16T07:55:19Z",
      "revision_no": 1,
      "quality_status": "VALID",
      "direction": "NEUTRAL",
      "bear_target_price": null,
      "base_target_price": null,
      "bull_target_price": null,
      "assumptions": {
        "growth": "├ûzel sermaye ├╝cret gelirleri dengeli; ancak y├╝ksek DXY/VIX ortam─▒nda ├ğ─▒k─▒┼ş (exit) ├ğarpanlar─▒ yava┼şl─▒yor.",
        "margin": "OCF/NI 2.71x g├╝├ğl├╝ olsa da %34.2 SBC/gelir y├╝k├╝ ve $2.28B bor├ğ / $2.62B NCI k├ór payla┼ş─▒m─▒n─▒ inceliyor.",
        "valuation": "EV/Sales 7.55x; fiyat EMA20 ($46.68) ve SMA50 ($46.27) alt─▒nda zay─▒flama b├Âlgesinde.",
        "macro": "HIGH_VOLATILITY (VIX=24.61, DXY=105.92, US10Y=%4.86); XLF 60G=-3.94% vs SPY -8.44%."
      },
      "invalidation_conditions": "├£cret ba─şlant─▒l─▒ k├ór b├╝y├╝mesinin h─▒zlanmas─▒ veya $41.02 yap─▒sal deste─şin k─▒r─▒lmas─▒."
    },
    {
      "symbol": "ABCL",
      "is_canonical_78_5": false,
      "scenario_only": true,
      "scenario_logic_status": "PREPARED_ASSUMPTIONS_ONLY",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_AVAILABLE",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "current_price": 10.82,
      "source_url": "https://query1.finance.yahoo.com/v8/finance/chart/ABCL",
      "source_type": "TERTIARY_FALLBACK",
      "published_at": "2026-12-14T21:00:00Z",
      "available_at": "2026-12-14T21:00:00Z",
      "asof_date": "2026-12-14",
      "retrieved_at": "2026-12-16T07:55:19Z",
      "revision_no": 1,
      "quality_status": "VALID",
      "direction": "BEARISH",
      "bear_target_price": null,
      "base_target_price": null,
      "bull_target_price": null,
      "assumptions": {
        "growth": "Biyoteknoloji i┼ş ortakl─▒klar─▒ndan gelen erken gelir ($0.07B) ticari ├Âl├ğe─şe hen├╝z ula┼şmad─▒.",
        "margin": "Nakit pisti 4.99 y─▒l ($164M nakit) sa─şlam tampon sunsa da ROIC -%15.5, EBITDA marj─▒ -%258.6 ve SBC %72.0.",
        "valuation": "EV/Sales 48.88x ├ğok y├╝ksek beklenti i├ğeriyor; fiyat SMA50 ($11.82) alt─▒nda (`s_tech = -0.2332`).",
        "macro": "HIGH_VOLATILITY (VIX=24.61, DXY=105.92, US10Y=%4.86); XLV 60G=+5.94% vs SPY -8.44%."
      },
      "invalidation_conditions": "Faz-3 / ortak program klinik kilometre ta┼şlar─▒ veya $9.53 A3 yap─▒sal deste─şinin k─▒r─▒lmas─▒."
    }
  ],
  "decisions": [
    {
      "symbol": "GOOGL",
      "scope": "POSITION_SAT",
      "action": "HOLD",
      "operational_label": "POSITION_OPEN_HOLD",
      "decision_basis": "POSITION_OPEN_HOLD",
      "reason_codes": [
        "RECONCILIATION_REQUIRED",
        "PYRAMIDING_DISABLED_PHASE_1",
        "DATA_QUALITY",
        "SAT_TRIM_INFEASIBLE"
      ],
      "arfez_score": null,
      "exit_risk_score": null,
      "q_final": null,
      "q_final_status": "NOT_COMPUTED",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_COMPUTED",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "reasons_top3": [
        "A├ğ─▒k ABD pozisyonu (GOOGL, A4 `RECONCILIATION_REQUIRED`): `16.11` maliyet birimi (`$297/$198/$198`) ve `Stop_init / HWM / Cooldown` eksikli─şi nedeniyle `BLOCKED_BY_RECONCILIATION` kilidi aktiftir.",
        "A3 teknik & 79A.3 kontrol├╝: `C_t=$266.59`, `s_tech_raw=-0.8935`, `Stop_ATR=null`, `Exit_Risk_Score=null`; `ENABLE_PYRAMIDING=false` + `79A.4` kesirli lot (`SAT_TRIM_INFEASIBLE`) ek al─▒m veya otomatik trimi engeller.",
        "B├Âl├╝m `80A.4` Data Sanity Guard: Eksik temel/rejim (`SKHY` XBRL `MISSING`, `S_Regime=null`) sebebiyle zorla sat─▒┼ş ├╝retilmez ÔåÆ muhafazak├ór `HOLD`."
      ],
      "bear_case": "GOOGL VIX=24.61 y├╝ksek volatilite rejiminde ikili korelasyon s─▒├ğramas─▒na (0.61ÔÇô0.72) ve Gap_99 (5.55%) ┼şokuna a├ğ─▒kt─▒r; Std FCFF (FY25 norm $35.43B, TTM CapEx $159.8B bask─▒s─▒; Net Nakit $265.1B, C$6B tahvil).",
      "conflicting_factors": [
        "STOP_MULTIPLIER_REGIME_UNDEFINED",
        "SPREAD_AVG_0.10_VS_1.0",
        "EDGE_0.002_CONFLICT",
        "PIT_MEMBERSHIP_UNVERIFIED",
        "PORTFOLIO_COST_UNIT_AMBIGUITY",
        "FRACTIONAL_QTY_VS_79A4_FLOOR"
      ],
      "user_override": null,
      "invalidation_conditions": "Kullan─▒c─▒n─▒n 16.11 maliyet/HWM/stop mutabakat─▒n─▒ yaz─▒l─▒ teyit etmesi, `macro_quality_status=VALID` ile `S_Regime` a├ğ─▒lmas─▒ veya fiyat─▒n A3 yap─▒sal referans─▒ ($261.3971) alt─▒na sarkmas─▒yla manuel inceleme.",
      "next_evaluation_trigger": "Kullan─▒c─▒ portf├Ây mutabakat onay─▒ + sonraki EOD (`2026-12-16` kapan─▒┼ş─▒) de─şerlendirmesi"
    },
    {
      "symbol": "META",
      "scope": "POSITION_SAT",
      "action": "HOLD",
      "operational_label": "POSITION_OPEN_HOLD",
      "decision_basis": "POSITION_OPEN_HOLD",
      "reason_codes": [
        "RECONCILIATION_REQUIRED",
        "PYRAMIDING_DISABLED_PHASE_1",
        "DATA_QUALITY",
        "SAT_TRIM_INFEASIBLE"
      ],
      "arfez_score": null,
      "exit_risk_score": null,
      "q_final": null,
      "q_final_status": "NOT_COMPUTED",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_COMPUTED",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "reasons_top3": [
        "A├ğ─▒k ABD pozisyonu (META, A4 `RECONCILIATION_REQUIRED`): `16.11` maliyet birimi (`$297/$198/$198`) ve `Stop_init / HWM / Cooldown` eksikli─şi nedeniyle `BLOCKED_BY_RECONCILIATION` kilidi aktiftir.",
        "A3 teknik & 79A.3 kontrol├╝: `C_t=$659.14`, `s_tech_raw=0.4298`, `Stop_ATR=null`, `Exit_Risk_Score=null`; `ENABLE_PYRAMIDING=false` + `79A.4` kesirli lot (`SAT_TRIM_INFEASIBLE`) ek al─▒m veya otomatik trimi engeller.",
        "B├Âl├╝m `80A.4` Data Sanity Guard: Eksik temel/rejim (`SKHY` XBRL `MISSING`, `S_Regime=null`) sebebiyle zorla sat─▒┼ş ├╝retilmez ÔåÆ muhafazak├ór `HOLD`."
      ],
      "bear_case": "META VIX=24.61 y├╝ksek volatilite rejiminde ikili korelasyon s─▒├ğramas─▒na (0.61ÔÇô0.72) ve Gap_99 (3.10%) ┼şokuna a├ğ─▒kt─▒r; Std FCFF (FY25 norm $23.87B, TTM CapEx $104.4B; OCF/NI 1.77x, GM %81.0).",
      "conflicting_factors": [
        "STOP_MULTIPLIER_REGIME_UNDEFINED",
        "SPREAD_AVG_0.10_VS_1.0",
        "EDGE_0.002_CONFLICT",
        "PIT_MEMBERSHIP_UNVERIFIED",
        "PORTFOLIO_COST_UNIT_AMBIGUITY",
        "FRACTIONAL_QTY_VS_79A4_FLOOR"
      ],
      "user_override": null,
      "invalidation_conditions": "Kullan─▒c─▒n─▒n 16.11 maliyet/HWM/stop mutabakat─▒n─▒ yaz─▒l─▒ teyit etmesi, `macro_quality_status=VALID` ile `S_Regime` a├ğ─▒lmas─▒ veya fiyat─▒n A3 yap─▒sal referans─▒ ($552.8043) alt─▒na sarkmas─▒yla manuel inceleme.",
      "next_evaluation_trigger": "Kullan─▒c─▒ portf├Ây mutabakat onay─▒ + sonraki EOD (`2026-12-16` kapan─▒┼ş─▒) de─şerlendirmesi"
    },
    {
      "symbol": "SKHY",
      "scope": "POSITION_SAT",
      "action": "HOLD",
      "operational_label": "POSITION_OPEN_HOLD",
      "decision_basis": "POSITION_OPEN_HOLD",
      "reason_codes": [
        "RECONCILIATION_REQUIRED",
        "PYRAMIDING_DISABLED_PHASE_1",
        "DATA_QUALITY",
        "SHORT_HISTORY_LT_252D",
        "SAT_TRIM_INFEASIBLE"
      ],
      "arfez_score": null,
      "exit_risk_score": null,
      "q_final": null,
      "q_final_status": "NOT_COMPUTED",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_COMPUTED",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "reasons_top3": [
        "A├ğ─▒k ABD pozisyonu (SKHY, A4 `RECONCILIATION_REQUIRED`): `16.11` maliyet birimi (`$297/$198/$198`) ve `Stop_init / HWM / Cooldown` eksikli─şi nedeniyle `BLOCKED_BY_RECONCILIATION` kilidi aktiftir.",
        "A3 teknik & 79A.3 kontrol├╝: `C_t=$124.14`, `s_tech_raw=None`, `Stop_ATR=null`, `Exit_Risk_Score=null`; `ENABLE_PYRAMIDING=false` + `79A.4` kesirli lot (`SAT_TRIM_INFEASIBLE`) ek al─▒m veya otomatik trimi engeller.",
        "B├Âl├╝m `80A.4` Data Sanity Guard: Eksik temel/rejim (`SKHY` XBRL `MISSING`, `S_Regime=null`) sebebiyle zorla sat─▒┼ş ├╝retilmez ÔåÆ muhafazak├ór `HOLD`."
      ],
      "bear_case": "SKHY VIX=24.61 y├╝ksek volatilite rejiminde ikili korelasyon s─▒├ğramas─▒na (0.61ÔÇô0.72) ve Gap_99 (7.97%) ┼şokuna a├ğ─▒kt─▒r; FPI 6-K (1 ADS = 0.10 KRW hisse); SEC companyfacts XBRL YOK ÔåÆ DATA_QUALITY.",
      "conflicting_factors": [
        "STOP_MULTIPLIER_REGIME_UNDEFINED",
        "SPREAD_AVG_0.10_VS_1.0",
        "EDGE_0.002_CONFLICT",
        "PIT_MEMBERSHIP_UNVERIFIED",
        "PORTFOLIO_COST_UNIT_AMBIGUITY",
        "FRACTIONAL_QTY_VS_79A4_FLOOR"
      ],
      "user_override": null,
      "invalidation_conditions": "Kullan─▒c─▒n─▒n 16.11 maliyet/HWM/stop mutabakat─▒n─▒ yaz─▒l─▒ teyit etmesi, `macro_quality_status=VALID` ile `S_Regime` a├ğ─▒lmas─▒ veya fiyat─▒n A3 yap─▒sal referans─▒ ($101.2893) alt─▒na sarkmas─▒yla manuel inceleme.",
      "next_evaluation_trigger": "Kullan─▒c─▒ portf├Ây mutabakat onay─▒ + sonraki EOD (`2026-12-16` kapan─▒┼ş─▒) de─şerlendirmesi"
    },
    {
      "symbol": "MU",
      "scope": "CANDIDATE_AL",
      "action": "WAIT",
      "operational_label": "BEKLE",
      "decision_basis": "TEMPORARY_GATE_OR_DATA_LOCK",
      "reason_codes": [
        "COLD_START_LOCK",
        "DATA_QUALITY",
        "EVENT_OR_REGIME_LOCK",
        "CORR_MERGE_0_9115_GT_0_90",
        "POSITION_NOT_FEASIBLE",
        "RECONCILIATION_REQUIRED"
      ],
      "arfez_score": null,
      "exit_risk_score": null,
      "q_final": null,
      "q_final_status": "NOT_COMPUTED",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_COMPUTED",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "reasons_top3": [
        "Sistem kilidi (`┬ğ75` & `┬ğ77` Ad─▒m 5/13): `CALIBRATION_MODE=COLD_START` (`WAIT('COLD_START_LOCK')`), `S_news=NOT_COMPUTED_BY_AGENT`, `Forecast P10/P50/P90=NOT_AVAILABLE` (`RUNTIME_UNVERIFIED`) ve `A0` A┼şama-6 `hard_blocks_for_a5` AL kap─▒s─▒n─▒ bloke eder.",
        "A4 risk & boyutland─▒rma (`Q_final=null`): `Stop_ATR=null` (`STOP_MULTIPLIER_REGIME_UNDEFINED`), `comm=MISSING` ve `RECONCILIATION_REQUIRED` y├╝z├╝nden `Q_planned`/`Q_final` hesaplanamaz; tan─▒sal 60G korelasyon band─▒=`0`, `max_corr_60d=0.9115`.",
        "A2/A3 sembol profili (`C_t=$739.65`): `s_tech_raw=0.2005`, `W-2026-11-B` (`S_growth=+1.000`, `S_health=+1.000`, `S_val=-1.000`) ÔÇö ROIC %82.4, Net Nakit $35.6B; 2026-12-17 AMC bilanco blackout + MU-SKHY ¤ü=0.9115."
      ],
      "bear_case": "MU (Information Technology) y├╝ksek volatilite (`VIX=24.61`, `SPY < SMA50/200`) ortam─▒nda `Gap_99=7.58%` kuyruk riski ta┼ş─▒r; ROIC %82.4, Net Nakit $35.6B; 2026-12-17 AMC bilanco blackout + MU-SKHY ¤ü=0.9115.",
      "conflicting_factors": [
        "STOP_MULTIPLIER_REGIME_UNDEFINED",
        "SPREAD_AVG_0.10_VS_1.0",
        "EDGE_0.002_CONFLICT",
        "PIT_MEMBERSHIP_UNVERIFIED"
      ],
      "user_override": null,
      "invalidation_conditions": "COLD_START'─▒n OOS>=200 ile `CALIBRATED` olmas─▒, python/SQL motorunun ├ğal─▒┼şt─▒r─▒l─▒p `S_news`/`S_macro`/`S_cross_asset`/`S_sector`/`Stop_ATR`/`Q_final` ├╝retmesi ve portf├Ây mutabakat─▒n─▒n tamamlanmas─▒.",
      "next_evaluation_trigger": "17.12.2026 MU bilan├ğosu sonras─▒ (`MU` ├Âzelinde `2026-12-18` a├ğ─▒l─▒┼ş+30dk) / Faz-1 runtime do─şrulamas─▒ ve kullan─▒c─▒ mutabakat─▒"
    },
    {
      "symbol": "CRM",
      "scope": "CANDIDATE_AL",
      "action": "WAIT",
      "operational_label": "BEKLE",
      "decision_basis": "TEMPORARY_GATE_OR_DATA_LOCK",
      "reason_codes": [
        "COLD_START_LOCK",
        "DATA_QUALITY",
        "POSITION_NOT_FEASIBLE",
        "RECONCILIATION_REQUIRED"
      ],
      "arfez_score": null,
      "exit_risk_score": null,
      "q_final": null,
      "q_final_status": "NOT_COMPUTED",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_COMPUTED",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "reasons_top3": [
        "Sistem kilidi (`┬ğ75` & `┬ğ77` Ad─▒m 5/13): `CALIBRATION_MODE=COLD_START` (`WAIT('COLD_START_LOCK')`), `S_news=NOT_COMPUTED_BY_AGENT`, `Forecast P10/P50/P90=NOT_AVAILABLE` (`RUNTIME_UNVERIFIED`) ve `A0` A┼şama-6 `hard_blocks_for_a5` AL kap─▒s─▒n─▒ bloke eder.",
        "A4 risk & boyutland─▒rma (`Q_final=null`): `Stop_ATR=null` (`STOP_MULTIPLIER_REGIME_UNDEFINED`), `comm=MISSING` ve `RECONCILIATION_REQUIRED` y├╝z├╝nden `Q_planned`/`Q_final` hesaplanamaz; tan─▒sal 60G korelasyon band─▒=`NO_CORR_CAP`, `max_corr_60d=0.2397`.",
        "A2/A3 sembol profili (`C_t=$164.50`): `s_tech_raw=-0.3717`, `W-2026-11-B` (`S_growth=+0.026`, `S_health=0.000`, `S_val=+1.000`) ÔÇö Rule of 40 %41.5, Q3 EPS +%19.2 s├╝rprizi; bor├ğ $39.3B (ND/EBITDA 3.36x)."
      ],
      "bear_case": "CRM (Information Technology) y├╝ksek volatilite (`VIX=24.61`, `SPY < SMA50/200`) ortam─▒nda `Gap_99=5.02%` kuyruk riski ta┼ş─▒r; Rule of 40 %41.5, Q3 EPS +%19.2 s├╝rprizi; bor├ğ $39.3B (ND/EBITDA 3.36x).",
      "conflicting_factors": [
        "STOP_MULTIPLIER_REGIME_UNDEFINED",
        "SPREAD_AVG_0.10_VS_1.0",
        "EDGE_0.002_CONFLICT",
        "PIT_MEMBERSHIP_UNVERIFIED"
      ],
      "user_override": null,
      "invalidation_conditions": "COLD_START'─▒n OOS>=200 ile `CALIBRATED` olmas─▒, python/SQL motorunun ├ğal─▒┼şt─▒r─▒l─▒p `S_news`/`S_macro`/`S_cross_asset`/`S_sector`/`Stop_ATR`/`Q_final` ├╝retmesi ve portf├Ây mutabakat─▒n─▒n tamamlanmas─▒.",
      "next_evaluation_trigger": "Portf├Ây mutabakat onay─▒ + ├ğal─▒┼şma zaman─▒ motor do─şrulamas─▒ + sonraki EOD kesiti"
    },
    {
      "symbol": "COF",
      "scope": "CANDIDATE_AL",
      "action": "WAIT",
      "operational_label": "BEKLE",
      "decision_basis": "TEMPORARY_GATE_OR_DATA_LOCK",
      "reason_codes": [
        "COLD_START_LOCK",
        "DATA_QUALITY",
        "INVALID_STRUCTURAL_STOP_ABOVE_ENTRY",
        "POSITION_NOT_FEASIBLE",
        "RECONCILIATION_REQUIRED"
      ],
      "arfez_score": null,
      "exit_risk_score": null,
      "q_final": null,
      "q_final_status": "NOT_COMPUTED",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_COMPUTED",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "reasons_top3": [
        "Sistem kilidi (`┬ğ75` & `┬ğ77` Ad─▒m 5/13): `CALIBRATION_MODE=COLD_START` (`WAIT('COLD_START_LOCK')`), `S_news=NOT_COMPUTED_BY_AGENT`, `Forecast P10/P50/P90=NOT_AVAILABLE` (`RUNTIME_UNVERIFIED`) ve `A0` A┼şama-6 `hard_blocks_for_a5` AL kap─▒s─▒n─▒ bloke eder.",
        "A4 risk & boyutland─▒rma (`Q_final=null`): `Stop_ATR=null` (`STOP_MULTIPLIER_REGIME_UNDEFINED`), `comm=MISSING` ve `RECONCILIATION_REQUIRED` y├╝z├╝nden `Q_planned`/`Q_final` hesaplanamaz; tan─▒sal 60G korelasyon band─▒=`NO_CORR_CAP`, `max_corr_60d=0.2646`.",
        "A2/A3 sembol profili (`C_t=$168.14`): `s_tech_raw=-0.9841`, `W-2026-11-B` (`S_growth=-0.265`, `S_health=+1.000`, `S_val=+0.981`) ÔÇö Banka (TBVPS $102.72, ROTCE %17.04, CET1 %13.8, NIM %8.41); pivot k─▒r─▒k + tek-hisse 7%=0."
      ],
      "bear_case": "COF (Financials) y├╝ksek volatilite (`VIX=24.61`, `SPY < SMA50/200`) ortam─▒nda `Gap_99=3.55%` kuyruk riski ta┼ş─▒r; Banka (TBVPS $102.72, ROTCE %17.04, CET1 %13.8, NIM %8.41); pivot k─▒r─▒k + tek-hisse 7%=0.",
      "conflicting_factors": [
        "STOP_MULTIPLIER_REGIME_UNDEFINED",
        "SPREAD_AVG_0.10_VS_1.0",
        "EDGE_0.002_CONFLICT",
        "PIT_MEMBERSHIP_UNVERIFIED",
        "INVALID_STRUCTURAL_STOP_ABOVE_ENTRY"
      ],
      "user_override": null,
      "invalidation_conditions": "COLD_START'─▒n OOS>=200 ile `CALIBRATED` olmas─▒, python/SQL motorunun ├ğal─▒┼şt─▒r─▒l─▒p `S_news`/`S_macro`/`S_cross_asset`/`S_sector`/`Stop_ATR`/`Q_final` ├╝retmesi ve portf├Ây mutabakat─▒n─▒n tamamlanmas─▒.",
      "next_evaluation_trigger": "Portf├Ây mutabakat onay─▒ + ├ğal─▒┼şma zaman─▒ motor do─şrulamas─▒ + sonraki EOD kesiti"
    },
    {
      "symbol": "ETR",
      "scope": "CANDIDATE_AL",
      "action": "WAIT",
      "operational_label": "BEKLE",
      "decision_basis": "TEMPORARY_GATE_OR_DATA_LOCK",
      "reason_codes": [
        "COLD_START_LOCK",
        "DATA_QUALITY",
        "RECONCILIATION_REQUIRED"
      ],
      "arfez_score": null,
      "exit_risk_score": null,
      "q_final": null,
      "q_final_status": "NOT_COMPUTED",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_COMPUTED",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "reasons_top3": [
        "Sistem kilidi (`┬ğ75` & `┬ğ77` Ad─▒m 5/13): `CALIBRATION_MODE=COLD_START` (`WAIT('COLD_START_LOCK')`), `S_news=NOT_COMPUTED_BY_AGENT`, `Forecast P10/P50/P90=NOT_AVAILABLE` (`RUNTIME_UNVERIFIED`) ve `A0` A┼şama-6 `hard_blocks_for_a5` AL kap─▒s─▒n─▒ bloke eder.",
        "A4 risk & boyutland─▒rma (`Q_final=null`): `Stop_ATR=null` (`STOP_MULTIPLIER_REGIME_UNDEFINED`), `comm=MISSING` ve `RECONCILIATION_REQUIRED` y├╝z├╝nden `Q_planned`/`Q_final` hesaplanamaz; tan─▒sal 60G korelasyon band─▒=`NO_CORR_CAP`, `max_corr_60d=0.2328`.",
        "A2/A3 sembol profili (`C_t=$100.44`): `s_tech_raw=-0.9284`, `W-2026-11-B` (`S_growth=N/A`, `S_health=-1.000`, `S_val=NOT_COMPUTED`) ÔÇö Altyap─▒; FCF negatif (CapEx), ND/EBITDA 5.91x, Faiz kar┼ş─▒lama 1.81x."
      ],
      "bear_case": "ETR (Utilities) y├╝ksek volatilite (`VIX=24.61`, `SPY < SMA50/200`) ortam─▒nda `Gap_99=1.55%` kuyruk riski ta┼ş─▒r; Altyap─▒; FCF negatif (CapEx), ND/EBITDA 5.91x, Faiz kar┼ş─▒lama 1.81x.",
      "conflicting_factors": [
        "STOP_MULTIPLIER_REGIME_UNDEFINED",
        "SPREAD_AVG_0.10_VS_1.0",
        "EDGE_0.002_CONFLICT",
        "PIT_MEMBERSHIP_UNVERIFIED"
      ],
      "user_override": null,
      "invalidation_conditions": "COLD_START'─▒n OOS>=200 ile `CALIBRATED` olmas─▒, python/SQL motorunun ├ğal─▒┼şt─▒r─▒l─▒p `S_news`/`S_macro`/`S_cross_asset`/`S_sector`/`Stop_ATR`/`Q_final` ├╝retmesi ve portf├Ây mutabakat─▒n─▒n tamamlanmas─▒.",
      "next_evaluation_trigger": "Portf├Ây mutabakat onay─▒ + ├ğal─▒┼şma zaman─▒ motor do─şrulamas─▒ + sonraki EOD kesiti"
    },
    {
      "symbol": "LNT",
      "scope": "CANDIDATE_AL",
      "action": "WAIT",
      "operational_label": "BEKLE",
      "decision_basis": "TEMPORARY_GATE_OR_DATA_LOCK",
      "reason_codes": [
        "COLD_START_LOCK",
        "DATA_QUALITY",
        "RECONCILIATION_REQUIRED"
      ],
      "arfez_score": null,
      "exit_risk_score": null,
      "q_final": null,
      "q_final_status": "NOT_COMPUTED",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_COMPUTED",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "reasons_top3": [
        "Sistem kilidi (`┬ğ75` & `┬ğ77` Ad─▒m 5/13): `CALIBRATION_MODE=COLD_START` (`WAIT('COLD_START_LOCK')`), `S_news=NOT_COMPUTED_BY_AGENT`, `Forecast P10/P50/P90=NOT_AVAILABLE` (`RUNTIME_UNVERIFIED`) ve `A0` A┼şama-6 `hard_blocks_for_a5` AL kap─▒s─▒n─▒ bloke eder.",
        "A4 risk & boyutland─▒rma (`Q_final=null`): `Stop_ATR=null` (`STOP_MULTIPLIER_REGIME_UNDEFINED`), `comm=MISSING` ve `RECONCILIATION_REQUIRED` y├╝z├╝nden `Q_planned`/`Q_final` hesaplanamaz; tan─▒sal 60G korelasyon band─▒=`NO_CORR_CAP`, `max_corr_60d=-0.0916`.",
        "A2/A3 sembol profili (`C_t=$69.82`): `s_tech_raw=-0.5834`, `W-2026-11-B` (`S_growth=N/A`, `S_health=-1.000`, `S_val=NOT_COMPUTED`) ÔÇö Altyap─▒; FCF negatif ($2.28B ┼şebeke CapEx), Runway 0.12y, ND/EBITDA 6.23x."
      ],
      "bear_case": "LNT (Utilities) y├╝ksek volatilite (`VIX=24.61`, `SPY < SMA50/200`) ortam─▒nda `Gap_99=0.99%` kuyruk riski ta┼ş─▒r; Altyap─▒; FCF negatif ($2.28B ┼şebeke CapEx), Runway 0.12y, ND/EBITDA 6.23x.",
      "conflicting_factors": [
        "STOP_MULTIPLIER_REGIME_UNDEFINED",
        "SPREAD_AVG_0.10_VS_1.0",
        "EDGE_0.002_CONFLICT",
        "PIT_MEMBERSHIP_UNVERIFIED"
      ],
      "user_override": null,
      "invalidation_conditions": "COLD_START'─▒n OOS>=200 ile `CALIBRATED` olmas─▒, python/SQL motorunun ├ğal─▒┼şt─▒r─▒l─▒p `S_news`/`S_macro`/`S_cross_asset`/`S_sector`/`Stop_ATR`/`Q_final` ├╝retmesi ve portf├Ây mutabakat─▒n─▒n tamamlanmas─▒.",
      "next_evaluation_trigger": "Portf├Ây mutabakat onay─▒ + ├ğal─▒┼şma zaman─▒ motor do─şrulamas─▒ + sonraki EOD kesiti"
    },
    {
      "symbol": "INTC",
      "scope": "CANDIDATE_AL",
      "action": "WAIT",
      "operational_label": "BEKLE",
      "decision_basis": "TEMPORARY_GATE_OR_DATA_LOCK",
      "reason_codes": [
        "COLD_START_LOCK",
        "DATA_QUALITY",
        "CORR_50PCT_REDUCE_0_7504",
        "RECONCILIATION_REQUIRED"
      ],
      "arfez_score": null,
      "exit_risk_score": null,
      "q_final": null,
      "q_final_status": "NOT_COMPUTED",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_COMPUTED",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "reasons_top3": [
        "Sistem kilidi (`┬ğ75` & `┬ğ77` Ad─▒m 5/13): `CALIBRATION_MODE=COLD_START` (`WAIT('COLD_START_LOCK')`), `S_news=NOT_COMPUTED_BY_AGENT`, `Forecast P10/P50/P90=NOT_AVAILABLE` (`RUNTIME_UNVERIFIED`) ve `A0` A┼şama-6 `hard_blocks_for_a5` AL kap─▒s─▒n─▒ bloke eder.",
        "A4 risk & boyutland─▒rma (`Q_final=null`): `Stop_ATR=null` (`STOP_MULTIPLIER_REGIME_UNDEFINED`), `comm=MISSING` ve `RECONCILIATION_REQUIRED` y├╝z├╝nden `Q_planned`/`Q_final` hesaplanamaz; tan─▒sal 60G korelasyon band─▒=`50PCT_REDUCE_DIAG`, `max_corr_60d=0.7504`.",
        "A2/A3 sembol profili (`C_t=$51.86`): `s_tech_raw=-0.5803`, `W-2026-11-B` (`S_growth=+0.494`, `S_health=-1.000`, `S_val=-1.000`) ÔÇö ROIC %1.3 < WACC %18.0, +%5.8 seyrelme, GM %39.9 (-16.1 puan); SKHY ¤ü=0.7504."
      ],
      "bear_case": "INTC (Information Technology) y├╝ksek volatilite (`VIX=24.61`, `SPY < SMA50/200`) ortam─▒nda `Gap_99=7.42%` kuyruk riski ta┼ş─▒r; ROIC %1.3 < WACC %18.0, +%5.8 seyrelme, GM %39.9 (-16.1 puan); SKHY ¤ü=0.7504.",
      "conflicting_factors": [
        "STOP_MULTIPLIER_REGIME_UNDEFINED",
        "SPREAD_AVG_0.10_VS_1.0",
        "EDGE_0.002_CONFLICT",
        "PIT_MEMBERSHIP_UNVERIFIED"
      ],
      "user_override": null,
      "invalidation_conditions": "COLD_START'─▒n OOS>=200 ile `CALIBRATED` olmas─▒, python/SQL motorunun ├ğal─▒┼şt─▒r─▒l─▒p `S_news`/`S_macro`/`S_cross_asset`/`S_sector`/`Stop_ATR`/`Q_final` ├╝retmesi ve portf├Ây mutabakat─▒n─▒n tamamlanmas─▒.",
      "next_evaluation_trigger": "Portf├Ây mutabakat onay─▒ + ├ğal─▒┼şma zaman─▒ motor do─şrulamas─▒ + sonraki EOD kesiti"
    },
    {
      "symbol": "XEL",
      "scope": "CANDIDATE_AL",
      "action": "WAIT",
      "operational_label": "BEKLE",
      "decision_basis": "TEMPORARY_GATE_OR_DATA_LOCK",
      "reason_codes": [
        "COLD_START_LOCK",
        "DATA_QUALITY",
        "RECONCILIATION_REQUIRED"
      ],
      "arfez_score": null,
      "exit_risk_score": null,
      "q_final": null,
      "q_final_status": "NOT_COMPUTED",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_COMPUTED",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "reasons_top3": [
        "Sistem kilidi (`┬ğ75` & `┬ğ77` Ad─▒m 5/13): `CALIBRATION_MODE=COLD_START` (`WAIT('COLD_START_LOCK')`), `S_news=NOT_COMPUTED_BY_AGENT`, `Forecast P10/P50/P90=NOT_AVAILABLE` (`RUNTIME_UNVERIFIED`) ve `A0` A┼şama-6 `hard_blocks_for_a5` AL kap─▒s─▒n─▒ bloke eder.",
        "A4 risk & boyutland─▒rma (`Q_final=null`): `Stop_ATR=null` (`STOP_MULTIPLIER_REGIME_UNDEFINED`), `comm=MISSING` ve `RECONCILIATION_REQUIRED` y├╝z├╝nden `Q_planned`/`Q_final` hesaplanamaz; tan─▒sal 60G korelasyon band─▒=`NO_CORR_CAP`, `max_corr_60d=-0.0631`.",
        "A2/A3 sembol profili (`C_t=$76.98`): `s_tech_raw=-0.5734`, `W-2026-11-B` (`S_growth=N/A`, `S_health=-1.000`, `S_val=NOT_COMPUTED`) ÔÇö Altyap─▒; $12.69B CapEx, ND/EBITDA 12.14x, Runway 0.33y."
      ],
      "bear_case": "XEL (Utilities) y├╝ksek volatilite (`VIX=24.61`, `SPY < SMA50/200`) ortam─▒nda `Gap_99=1.39%` kuyruk riski ta┼ş─▒r; Altyap─▒; $12.69B CapEx, ND/EBITDA 12.14x, Runway 0.33y.",
      "conflicting_factors": [
        "STOP_MULTIPLIER_REGIME_UNDEFINED",
        "SPREAD_AVG_0.10_VS_1.0",
        "EDGE_0.002_CONFLICT",
        "PIT_MEMBERSHIP_UNVERIFIED"
      ],
      "user_override": null,
      "invalidation_conditions": "COLD_START'─▒n OOS>=200 ile `CALIBRATED` olmas─▒, python/SQL motorunun ├ğal─▒┼şt─▒r─▒l─▒p `S_news`/`S_macro`/`S_cross_asset`/`S_sector`/`Stop_ATR`/`Q_final` ├╝retmesi ve portf├Ây mutabakat─▒n─▒n tamamlanmas─▒.",
      "next_evaluation_trigger": "Portf├Ây mutabakat onay─▒ + ├ğal─▒┼şma zaman─▒ motor do─şrulamas─▒ + sonraki EOD kesiti"
    },
    {
      "symbol": "MCHP",
      "scope": "CANDIDATE_AL",
      "action": "WAIT",
      "operational_label": "BEKLE",
      "decision_basis": "TEMPORARY_GATE_OR_DATA_LOCK",
      "reason_codes": [
        "COLD_START_LOCK",
        "DATA_QUALITY",
        "RECONCILIATION_REQUIRED"
      ],
      "arfez_score": null,
      "exit_risk_score": null,
      "q_final": null,
      "q_final_status": "NOT_COMPUTED",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_COMPUTED",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "reasons_top3": [
        "Sistem kilidi (`┬ğ75` & `┬ğ77` Ad─▒m 5/13): `CALIBRATION_MODE=COLD_START` (`WAIT('COLD_START_LOCK')`), `S_news=NOT_COMPUTED_BY_AGENT`, `Forecast P10/P50/P90=NOT_AVAILABLE` (`RUNTIME_UNVERIFIED`) ve `A0` A┼şama-6 `hard_blocks_for_a5` AL kap─▒s─▒n─▒ bloke eder.",
        "A4 risk & boyutland─▒rma (`Q_final=null`): `Stop_ATR=null` (`STOP_MULTIPLIER_REGIME_UNDEFINED`), `comm=MISSING` ve `RECONCILIATION_REQUIRED` y├╝z├╝nden `Q_planned`/`Q_final` hesaplanamaz; tan─▒sal 60G korelasyon band─▒=`NO_CORR_CAP`, `max_corr_60d=0.7261`.",
        "A2/A3 sembol profili (`C_t=$56.66`): `s_tech_raw=-0.5549`, `W-2026-11-B` (`S_growth=+0.786`, `S_health=-1.000`, `S_val=-1.000`) ÔÇö ROIC %8.6 < WACC %14.1, DIO 195.1 g├╝n, ND/EBITDA 2.85x, SKHY ¤ü=0.7261."
      ],
      "bear_case": "MCHP (Information Technology) y├╝ksek volatilite (`VIX=24.61`, `SPY < SMA50/200`) ortam─▒nda `Gap_99=4.56%` kuyruk riski ta┼ş─▒r; ROIC %8.6 < WACC %14.1, DIO 195.1 g├╝n, ND/EBITDA 2.85x, SKHY ¤ü=0.7261.",
      "conflicting_factors": [
        "STOP_MULTIPLIER_REGIME_UNDEFINED",
        "SPREAD_AVG_0.10_VS_1.0",
        "EDGE_0.002_CONFLICT",
        "PIT_MEMBERSHIP_UNVERIFIED"
      ],
      "user_override": null,
      "invalidation_conditions": "COLD_START'─▒n OOS>=200 ile `CALIBRATED` olmas─▒, python/SQL motorunun ├ğal─▒┼şt─▒r─▒l─▒p `S_news`/`S_macro`/`S_cross_asset`/`S_sector`/`Stop_ATR`/`Q_final` ├╝retmesi ve portf├Ây mutabakat─▒n─▒n tamamlanmas─▒.",
      "next_evaluation_trigger": "Portf├Ây mutabakat onay─▒ + ├ğal─▒┼şma zaman─▒ motor do─şrulamas─▒ + sonraki EOD kesiti"
    },
    {
      "symbol": "AEE",
      "scope": "CANDIDATE_AL",
      "action": "WAIT",
      "operational_label": "BEKLE",
      "decision_basis": "TEMPORARY_GATE_OR_DATA_LOCK",
      "reason_codes": [
        "COLD_START_LOCK",
        "DATA_QUALITY",
        "RECONCILIATION_REQUIRED"
      ],
      "arfez_score": null,
      "exit_risk_score": null,
      "q_final": null,
      "q_final_status": "NOT_COMPUTED",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_COMPUTED",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "reasons_top3": [
        "Sistem kilidi (`┬ğ75` & `┬ğ77` Ad─▒m 5/13): `CALIBRATION_MODE=COLD_START` (`WAIT('COLD_START_LOCK')`), `S_news=NOT_COMPUTED_BY_AGENT`, `Forecast P10/P50/P90=NOT_AVAILABLE` (`RUNTIME_UNVERIFIED`) ve `A0` A┼şama-6 `hard_blocks_for_a5` AL kap─▒s─▒n─▒ bloke eder.",
        "A4 risk & boyutland─▒rma (`Q_final=null`): `Stop_ATR=null` (`STOP_MULTIPLIER_REGIME_UNDEFINED`), `comm=MISSING` ve `RECONCILIATION_REQUIRED` y├╝z├╝nden `Q_planned`/`Q_final` hesaplanamaz; tan─▒sal 60G korelasyon band─▒=`NO_CORR_CAP`, `max_corr_60d=-0.0888`.",
        "A2/A3 sembol profili (`C_t=$105.78`): `s_tech_raw=-0.3287`, `W-2026-11-B` (`S_growth=N/A`, `S_health=-1.000`, `S_val=NOT_COMPUTED`) ÔÇö Altyap─▒; nakit $12M (Runway 0.01y), ND/EBITDA 9.49x, Faiz kar┼ş─▒lama 2.63x."
      ],
      "bear_case": "AEE (Utilities) y├╝ksek volatilite (`VIX=24.61`, `SPY < SMA50/200`) ortam─▒nda `Gap_99=1.34%` kuyruk riski ta┼ş─▒r; Altyap─▒; nakit $12M (Runway 0.01y), ND/EBITDA 9.49x, Faiz kar┼ş─▒lama 2.63x.",
      "conflicting_factors": [
        "STOP_MULTIPLIER_REGIME_UNDEFINED",
        "SPREAD_AVG_0.10_VS_1.0",
        "EDGE_0.002_CONFLICT",
        "PIT_MEMBERSHIP_UNVERIFIED"
      ],
      "user_override": null,
      "invalidation_conditions": "COLD_START'─▒n OOS>=200 ile `CALIBRATED` olmas─▒, python/SQL motorunun ├ğal─▒┼şt─▒r─▒l─▒p `S_news`/`S_macro`/`S_cross_asset`/`S_sector`/`Stop_ATR`/`Q_final` ├╝retmesi ve portf├Ây mutabakat─▒n─▒n tamamlanmas─▒.",
      "next_evaluation_trigger": "Portf├Ây mutabakat onay─▒ + ├ğal─▒┼şma zaman─▒ motor do─şrulamas─▒ + sonraki EOD kesiti"
    },
    {
      "symbol": "CG",
      "scope": "CANDIDATE_AL",
      "action": "WAIT",
      "operational_label": "BEKLE",
      "decision_basis": "TEMPORARY_GATE_OR_DATA_LOCK",
      "reason_codes": [
        "COLD_START_LOCK",
        "DATA_QUALITY",
        "RECONCILIATION_REQUIRED"
      ],
      "arfez_score": null,
      "exit_risk_score": null,
      "q_final": null,
      "q_final_status": "NOT_COMPUTED",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_COMPUTED",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "reasons_top3": [
        "Sistem kilidi (`┬ğ75` & `┬ğ77` Ad─▒m 5/13): `CALIBRATION_MODE=COLD_START` (`WAIT('COLD_START_LOCK')`), `S_news=NOT_COMPUTED_BY_AGENT`, `Forecast P10/P50/P90=NOT_AVAILABLE` (`RUNTIME_UNVERIFIED`) ve `A0` A┼şama-6 `hard_blocks_for_a5` AL kap─▒s─▒n─▒ bloke eder.",
        "A4 risk & boyutland─▒rma (`Q_final=null`): `Stop_ATR=null` (`STOP_MULTIPLIER_REGIME_UNDEFINED`), `comm=MISSING` ve `RECONCILIATION_REQUIRED` y├╝z├╝nden `Q_planned`/`Q_final` hesaplanamaz; tan─▒sal 60G korelasyon band─▒=`NO_CORR_CAP`, `max_corr_60d=0.4352`.",
        "A2/A3 sembol profili (`C_t=$35.67`): `s_tech_raw=-0.9043`, `W-2026-11-B` (`S_growth=-1.000`, `S_health=N/A`, `S_val=NOT_APPL`) ÔÇö CapMkts; negatif OCF (-$2.08B fon ak─▒┼ş─▒), SBC/Gelir %11.7."
      ],
      "bear_case": "CG (Financials) y├╝ksek volatilite (`VIX=24.61`, `SPY < SMA50/200`) ortam─▒nda `Gap_99=3.29%` kuyruk riski ta┼ş─▒r; CapMkts; negatif OCF (-$2.08B fon ak─▒┼ş─▒), SBC/Gelir %11.7.",
      "conflicting_factors": [
        "STOP_MULTIPLIER_REGIME_UNDEFINED",
        "SPREAD_AVG_0.10_VS_1.0",
        "EDGE_0.002_CONFLICT",
        "PIT_MEMBERSHIP_UNVERIFIED"
      ],
      "user_override": null,
      "invalidation_conditions": "COLD_START'─▒n OOS>=200 ile `CALIBRATED` olmas─▒, python/SQL motorunun ├ğal─▒┼şt─▒r─▒l─▒p `S_news`/`S_macro`/`S_cross_asset`/`S_sector`/`Stop_ATR`/`Q_final` ├╝retmesi ve portf├Ây mutabakat─▒n─▒n tamamlanmas─▒.",
      "next_evaluation_trigger": "Portf├Ây mutabakat onay─▒ + ├ğal─▒┼şma zaman─▒ motor do─şrulamas─▒ + sonraki EOD kesiti"
    },
    {
      "symbol": "TTMI",
      "scope": "CANDIDATE_AL",
      "action": "WAIT",
      "operational_label": "BEKLE",
      "decision_basis": "TEMPORARY_GATE_OR_DATA_LOCK",
      "reason_codes": [
        "COLD_START_LOCK",
        "DATA_QUALITY",
        "CORR_50PCT_REDUCE_0_8301",
        "RECONCILIATION_REQUIRED"
      ],
      "arfez_score": null,
      "exit_risk_score": null,
      "q_final": null,
      "q_final_status": "NOT_COMPUTED",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_COMPUTED",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "reasons_top3": [
        "Sistem kilidi (`┬ğ75` & `┬ğ77` Ad─▒m 5/13): `CALIBRATION_MODE=COLD_START` (`WAIT('COLD_START_LOCK')`), `S_news=NOT_COMPUTED_BY_AGENT`, `Forecast P10/P50/P90=NOT_AVAILABLE` (`RUNTIME_UNVERIFIED`) ve `A0` A┼şama-6 `hard_blocks_for_a5` AL kap─▒s─▒n─▒ bloke eder.",
        "A4 risk & boyutland─▒rma (`Q_final=null`): `Stop_ATR=null` (`STOP_MULTIPLIER_REGIME_UNDEFINED`), `comm=MISSING` ve `RECONCILIATION_REQUIRED` y├╝z├╝nden `Q_planned`/`Q_final` hesaplanamaz; tan─▒sal 60G korelasyon band─▒=`50PCT_REDUCE_DIAG`, `max_corr_60d=0.8301`.",
        "A2/A3 sembol profili (`C_t=$59.95`): `s_tech_raw=-0.5591`, `W-2026-11-B` (`S_growth=+1.000`, `S_health=0.000`, `S_val=-1.000`) ÔÇö ROIC %11.3 < WACC %18.7, CapEx nedeniyle FCF ~$0.01B; SKHY ¤ü=0.8301."
      ],
      "bear_case": "TTMI (Information Technology) y├╝ksek volatilite (`VIX=24.61`, `SPY < SMA50/200`) ortam─▒nda `Gap_99=7.78%` kuyruk riski ta┼ş─▒r; ROIC %11.3 < WACC %18.7, CapEx nedeniyle FCF ~$0.01B; SKHY ¤ü=0.8301.",
      "conflicting_factors": [
        "STOP_MULTIPLIER_REGIME_UNDEFINED",
        "SPREAD_AVG_0.10_VS_1.0",
        "EDGE_0.002_CONFLICT",
        "PIT_MEMBERSHIP_UNVERIFIED"
      ],
      "user_override": null,
      "invalidation_conditions": "COLD_START'─▒n OOS>=200 ile `CALIBRATED` olmas─▒, python/SQL motorunun ├ğal─▒┼şt─▒r─▒l─▒p `S_news`/`S_macro`/`S_cross_asset`/`S_sector`/`Stop_ATR`/`Q_final` ├╝retmesi ve portf├Ây mutabakat─▒n─▒n tamamlanmas─▒.",
      "next_evaluation_trigger": "Portf├Ây mutabakat onay─▒ + ├ğal─▒┼şma zaman─▒ motor do─şrulamas─▒ + sonraki EOD kesiti"
    },
    {
      "symbol": "BGC",
      "scope": "CANDIDATE_AL",
      "action": "WAIT",
      "operational_label": "BEKLE",
      "decision_basis": "TEMPORARY_GATE_OR_DATA_LOCK",
      "reason_codes": [
        "COLD_START_LOCK",
        "DATA_QUALITY",
        "RECONCILIATION_REQUIRED"
      ],
      "arfez_score": null,
      "exit_risk_score": null,
      "q_final": null,
      "q_final_status": "NOT_COMPUTED",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_COMPUTED",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "reasons_top3": [
        "Sistem kilidi (`┬ğ75` & `┬ğ77` Ad─▒m 5/13): `CALIBRATION_MODE=COLD_START` (`WAIT('COLD_START_LOCK')`), `S_news=NOT_COMPUTED_BY_AGENT`, `Forecast P10/P50/P90=NOT_AVAILABLE` (`RUNTIME_UNVERIFIED`) ve `A0` A┼şama-6 `hard_blocks_for_a5` AL kap─▒s─▒n─▒ bloke eder.",
        "A4 risk & boyutland─▒rma (`Q_final=null`): `Stop_ATR=null` (`STOP_MULTIPLIER_REGIME_UNDEFINED`), `comm=MISSING` ve `RECONCILIATION_REQUIRED` y├╝z├╝nden `Q_planned`/`Q_final` hesaplanamaz; tan─▒sal 60G korelasyon band─▒=`NO_CORR_CAP`, `max_corr_60d=0.3725`.",
        "A2/A3 sembol profili (`C_t=$10.89`): `s_tech_raw=-0.2533`, `W-2026-11-B` (`S_growth=+0.425`, `S_health=N/A`, `S_val=NOT_APPL`) ÔÇö Broker-dealer; g├╝├ğl├╝ OCF/NI 2.48x ve FCF +$0.55B."
      ],
      "bear_case": "BGC (Financials) y├╝ksek volatilite (`VIX=24.61`, `SPY < SMA50/200`) ortam─▒nda `Gap_99=1.83%` kuyruk riski ta┼ş─▒r; Broker-dealer; g├╝├ğl├╝ OCF/NI 2.48x ve FCF +$0.55B.",
      "conflicting_factors": [
        "STOP_MULTIPLIER_REGIME_UNDEFINED",
        "SPREAD_AVG_0.10_VS_1.0",
        "EDGE_0.002_CONFLICT",
        "PIT_MEMBERSHIP_UNVERIFIED"
      ],
      "user_override": null,
      "invalidation_conditions": "COLD_START'─▒n OOS>=200 ile `CALIBRATED` olmas─▒, python/SQL motorunun ├ğal─▒┼şt─▒r─▒l─▒p `S_news`/`S_macro`/`S_cross_asset`/`S_sector`/`Stop_ATR`/`Q_final` ├╝retmesi ve portf├Ây mutabakat─▒n─▒n tamamlanmas─▒.",
      "next_evaluation_trigger": "Portf├Ây mutabakat onay─▒ + ├ğal─▒┼şma zaman─▒ motor do─şrulamas─▒ + sonraki EOD kesiti"
    },
    {
      "symbol": "CENX",
      "scope": "CANDIDATE_AL",
      "action": "WAIT",
      "operational_label": "BEKLE",
      "decision_basis": "TEMPORARY_GATE_OR_DATA_LOCK",
      "reason_codes": [
        "COLD_START_LOCK",
        "DATA_QUALITY",
        "INVALID_STRUCTURAL_STOP_ABOVE_ENTRY",
        "RECONCILIATION_REQUIRED"
      ],
      "arfez_score": null,
      "exit_risk_score": null,
      "q_final": null,
      "q_final_status": "NOT_COMPUTED",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_COMPUTED",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "reasons_top3": [
        "Sistem kilidi (`┬ğ75` & `┬ğ77` Ad─▒m 5/13): `CALIBRATION_MODE=COLD_START` (`WAIT('COLD_START_LOCK')`), `S_news=NOT_COMPUTED_BY_AGENT`, `Forecast P10/P50/P90=NOT_AVAILABLE` (`RUNTIME_UNVERIFIED`) ve `A0` A┼şama-6 `hard_blocks_for_a5` AL kap─▒s─▒n─▒ bloke eder.",
        "A4 risk & boyutland─▒rma (`Q_final=null`): `Stop_ATR=null` (`STOP_MULTIPLIER_REGIME_UNDEFINED`), `comm=MISSING` ve `RECONCILIATION_REQUIRED` y├╝z├╝nden `Q_planned`/`Q_final` hesaplanamaz; tan─▒sal 60G korelasyon band─▒=`NO_CORR_CAP`, `max_corr_60d=0.6698`.",
        "A2/A3 sembol profili (`C_t=$26.89`): `s_tech_raw=-0.9062`, `W-2026-11-B` (`S_growth=N/A`, `S_health=+1.000`, `S_val=-1.000`) ÔÇö Zirve ROIC %44.2 vs Mid-Cycle FCFF $0.02B; pivot k─▒r─▒k (stop_struct INVALID)."
      ],
      "bear_case": "CENX (Materials) y├╝ksek volatilite (`VIX=24.61`, `SPY < SMA50/200`) ortam─▒nda `Gap_99=7.54%` kuyruk riski ta┼ş─▒r; Zirve ROIC %44.2 vs Mid-Cycle FCFF $0.02B; pivot k─▒r─▒k (stop_struct INVALID).",
      "conflicting_factors": [
        "STOP_MULTIPLIER_REGIME_UNDEFINED",
        "SPREAD_AVG_0.10_VS_1.0",
        "EDGE_0.002_CONFLICT",
        "PIT_MEMBERSHIP_UNVERIFIED",
        "INVALID_STRUCTURAL_STOP_ABOVE_ENTRY"
      ],
      "user_override": null,
      "invalidation_conditions": "COLD_START'─▒n OOS>=200 ile `CALIBRATED` olmas─▒, python/SQL motorunun ├ğal─▒┼şt─▒r─▒l─▒p `S_news`/`S_macro`/`S_cross_asset`/`S_sector`/`Stop_ATR`/`Q_final` ├╝retmesi ve portf├Ây mutabakat─▒n─▒n tamamlanmas─▒.",
      "next_evaluation_trigger": "Portf├Ây mutabakat onay─▒ + ├ğal─▒┼şma zaman─▒ motor do─şrulamas─▒ + sonraki EOD kesiti"
    },
    {
      "symbol": "SONO",
      "scope": "CANDIDATE_AL",
      "action": "WAIT",
      "operational_label": "BEKLE",
      "decision_basis": "TEMPORARY_GATE_OR_DATA_LOCK",
      "reason_codes": [
        "COLD_START_LOCK",
        "DATA_QUALITY",
        "RECONCILIATION_REQUIRED"
      ],
      "arfez_score": null,
      "exit_risk_score": null,
      "q_final": null,
      "q_final_status": "NOT_COMPUTED",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_COMPUTED",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "reasons_top3": [
        "Sistem kilidi (`┬ğ75` & `┬ğ77` Ad─▒m 5/13): `CALIBRATION_MODE=COLD_START` (`WAIT('COLD_START_LOCK')`), `S_news=NOT_COMPUTED_BY_AGENT`, `Forecast P10/P50/P90=NOT_AVAILABLE` (`RUNTIME_UNVERIFIED`) ve `A0` A┼şama-6 `hard_blocks_for_a5` AL kap─▒s─▒n─▒ bloke eder.",
        "A4 risk & boyutland─▒rma (`Q_final=null`): `Stop_ATR=null` (`STOP_MULTIPLIER_REGIME_UNDEFINED`), `comm=MISSING` ve `RECONCILIATION_REQUIRED` y├╝z├╝nden `Q_planned`/`Q_final` hesaplanamaz; tan─▒sal 60G korelasyon band─▒=`NO_CORR_CAP`, `max_corr_60d=0.3959`.",
        "A2/A3 sembol profili (`C_t=$18.37`): `s_tech_raw=0.4136`, `W-2026-11-B` (`S_growth=+0.171`, `S_health=+1.000`, `S_val=-0.915`) ÔÇö ROIC %30.2, bor├ğsuz net nakit $0.18B, teknik pozitif (+0.4136) ama Cold Start."
      ],
      "bear_case": "SONO (Consumer Discretionary) y├╝ksek volatilite (`VIX=24.61`, `SPY < SMA50/200`) ortam─▒nda `Gap_99=2.93%` kuyruk riski ta┼ş─▒r; ROIC %30.2, bor├ğsuz net nakit $0.18B, teknik pozitif (+0.4136) ama Cold Start.",
      "conflicting_factors": [
        "STOP_MULTIPLIER_REGIME_UNDEFINED",
        "SPREAD_AVG_0.10_VS_1.0",
        "EDGE_0.002_CONFLICT",
        "PIT_MEMBERSHIP_UNVERIFIED"
      ],
      "user_override": null,
      "invalidation_conditions": "COLD_START'─▒n OOS>=200 ile `CALIBRATED` olmas─▒, python/SQL motorunun ├ğal─▒┼şt─▒r─▒l─▒p `S_news`/`S_macro`/`S_cross_asset`/`S_sector`/`Stop_ATR`/`Q_final` ├╝retmesi ve portf├Ây mutabakat─▒n─▒n tamamlanmas─▒.",
      "next_evaluation_trigger": "Portf├Ây mutabakat onay─▒ + ├ğal─▒┼şma zaman─▒ motor do─şrulamas─▒ + sonraki EOD kesiti"
    },
    {
      "symbol": "RUN",
      "scope": "CANDIDATE_AL",
      "action": "WAIT",
      "operational_label": "BEKLE",
      "decision_basis": "TEMPORARY_GATE_OR_DATA_LOCK",
      "reason_codes": [
        "COLD_START_LOCK",
        "DATA_QUALITY",
        "RECONCILIATION_REQUIRED"
      ],
      "arfez_score": null,
      "exit_risk_score": null,
      "q_final": null,
      "q_final_status": "NOT_COMPUTED",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_COMPUTED",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "reasons_top3": [
        "Sistem kilidi (`┬ğ75` & `┬ğ77` Ad─▒m 5/13): `CALIBRATION_MODE=COLD_START` (`WAIT('COLD_START_LOCK')`), `S_news=NOT_COMPUTED_BY_AGENT`, `Forecast P10/P50/P90=NOT_AVAILABLE` (`RUNTIME_UNVERIFIED`) ve `A0` A┼şama-6 `hard_blocks_for_a5` AL kap─▒s─▒n─▒ bloke eder.",
        "A4 risk & boyutland─▒rma (`Q_final=null`): `Stop_ATR=null` (`STOP_MULTIPLIER_REGIME_UNDEFINED`), `comm=MISSING` ve `RECONCILIATION_REQUIRED` y├╝z├╝nden `Q_planned`/`Q_final` hesaplanamaz; tan─▒sal 60G korelasyon band─▒=`NO_CORR_CAP`, `max_corr_60d=0.1513`.",
        "A2/A3 sembol profili (`C_t=$7.09`): `s_tech_raw=-0.4351`, `W-2026-11-B` (`S_growth=+1.000`, `S_health=-1.000`, `S_val=-1.000`) ÔÇö $15.39B bor├ğ, ND/EBITDA 50.9x, +%19.0 seyrelme, ROIC %1.1 < WACC %6.0."
      ],
      "bear_case": "RUN (Industrials) y├╝ksek volatilite (`VIX=24.61`, `SPY < SMA50/200`) ortam─▒nda `Gap_99=4.78%` kuyruk riski ta┼ş─▒r; $15.39B bor├ğ, ND/EBITDA 50.9x, +%19.0 seyrelme, ROIC %1.1 < WACC %6.0.",
      "conflicting_factors": [
        "STOP_MULTIPLIER_REGIME_UNDEFINED",
        "SPREAD_AVG_0.10_VS_1.0",
        "EDGE_0.002_CONFLICT",
        "PIT_MEMBERSHIP_UNVERIFIED"
      ],
      "user_override": null,
      "invalidation_conditions": "COLD_START'─▒n OOS>=200 ile `CALIBRATED` olmas─▒, python/SQL motorunun ├ğal─▒┼şt─▒r─▒l─▒p `S_news`/`S_macro`/`S_cross_asset`/`S_sector`/`Stop_ATR`/`Q_final` ├╝retmesi ve portf├Ây mutabakat─▒n─▒n tamamlanmas─▒.",
      "next_evaluation_trigger": "Portf├Ây mutabakat onay─▒ + ├ğal─▒┼şma zaman─▒ motor do─şrulamas─▒ + sonraki EOD kesiti"
    },
    {
      "symbol": "VRNS",
      "scope": "CANDIDATE_AL",
      "action": "WAIT",
      "operational_label": "BEKLE",
      "decision_basis": "TEMPORARY_GATE_OR_DATA_LOCK",
      "reason_codes": [
        "COLD_START_LOCK",
        "DATA_QUALITY",
        "MERGER_PRICE_PIN_REDUCTION",
        "RECONCILIATION_REQUIRED"
      ],
      "arfez_score": null,
      "exit_risk_score": null,
      "q_final": null,
      "q_final_status": "NOT_COMPUTED",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_COMPUTED",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "reasons_top3": [
        "Sistem kilidi (`┬ğ75` & `┬ğ77` Ad─▒m 5/13): `CALIBRATION_MODE=COLD_START` (`WAIT('COLD_START_LOCK')`), `S_news=NOT_COMPUTED_BY_AGENT`, `Forecast P10/P50/P90=NOT_AVAILABLE` (`RUNTIME_UNVERIFIED`) ve `A0` A┼şama-6 `hard_blocks_for_a5` AL kap─▒s─▒n─▒ bloke eder.",
        "A4 risk & boyutland─▒rma (`Q_final=null`): `Stop_ATR=null` (`STOP_MULTIPLIER_REGIME_UNDEFINED`), `comm=MISSING` ve `RECONCILIATION_REQUIRED` y├╝z├╝nden `Q_planned`/`Q_final` hesaplanamaz; tan─▒sal 60G korelasyon band─▒=`NO_CORR_CAP`, `max_corr_60d=0.0235`.",
        "A2/A3 sembol profili (`C_t=$49.70`): `s_tech_raw=0.4382`, `W-2026-11-B` (`S_growth=N/A`, `S_health=-1.000`, `S_val=NOT_COMPUTED`) ÔÇö Proofpoint (Thoma Bravo) aktif M&A s├Âzle┼şmesi; GAAP EBIT negatif, SBC %19.8."
      ],
      "bear_case": "VRNS (Information Technology) y├╝ksek volatilite (`VIX=24.61`, `SPY < SMA50/200`) ortam─▒nda `Gap_99=4.14%` kuyruk riski ta┼ş─▒r; Proofpoint (Thoma Bravo) aktif M&A s├Âzle┼şmesi; GAAP EBIT negatif, SBC %19.8.",
      "conflicting_factors": [
        "STOP_MULTIPLIER_REGIME_UNDEFINED",
        "SPREAD_AVG_0.10_VS_1.0",
        "EDGE_0.002_CONFLICT",
        "PIT_MEMBERSHIP_UNVERIFIED"
      ],
      "user_override": null,
      "invalidation_conditions": "COLD_START'─▒n OOS>=200 ile `CALIBRATED` olmas─▒, python/SQL motorunun ├ğal─▒┼şt─▒r─▒l─▒p `S_news`/`S_macro`/`S_cross_asset`/`S_sector`/`Stop_ATR`/`Q_final` ├╝retmesi ve portf├Ây mutabakat─▒n─▒n tamamlanmas─▒.",
      "next_evaluation_trigger": "Portf├Ây mutabakat onay─▒ + ├ğal─▒┼şma zaman─▒ motor do─şrulamas─▒ + sonraki EOD kesiti"
    },
    {
      "symbol": "SYNA",
      "scope": "CANDIDATE_AL",
      "action": "WAIT",
      "operational_label": "BEKLE",
      "decision_basis": "TEMPORARY_GATE_OR_DATA_LOCK",
      "reason_codes": [
        "COLD_START_LOCK",
        "DATA_QUALITY",
        "MERGER_PRICE_PIN_REDUCTION",
        "RECONCILIATION_REQUIRED"
      ],
      "arfez_score": null,
      "exit_risk_score": null,
      "q_final": null,
      "q_final_status": "NOT_COMPUTED",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_COMPUTED",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "reasons_top3": [
        "Sistem kilidi (`┬ğ75` & `┬ğ77` Ad─▒m 5/13): `CALIBRATION_MODE=COLD_START` (`WAIT('COLD_START_LOCK')`), `S_news=NOT_COMPUTED_BY_AGENT`, `Forecast P10/P50/P90=NOT_AVAILABLE` (`RUNTIME_UNVERIFIED`) ve `A0` A┼şama-6 `hard_blocks_for_a5` AL kap─▒s─▒n─▒ bloke eder.",
        "A4 risk & boyutland─▒rma (`Q_final=null`): `Stop_ATR=null` (`STOP_MULTIPLIER_REGIME_UNDEFINED`), `comm=MISSING` ve `RECONCILIATION_REQUIRED` y├╝z├╝nden `Q_planned`/`Q_final` hesaplanamaz; tan─▒sal 60G korelasyon band─▒=`NO_CORR_CAP`, `max_corr_60d=0.2386`.",
        "A2/A3 sembol profili (`C_t=$116.00`): `s_tech_raw=-0.1072`, `W-2026-11-B` (`S_growth=-1.000`, `S_health=-1.000`, `S_val=NOT_COMPUTED`) ÔÇö onsemi aktif M&A s├Âzle┼şmesi; ROIC -%3.6, EBITDA marj -%3.0."
      ],
      "bear_case": "SYNA (Information Technology) y├╝ksek volatilite (`VIX=24.61`, `SPY < SMA50/200`) ortam─▒nda `Gap_99=4.63%` kuyruk riski ta┼ş─▒r; onsemi aktif M&A s├Âzle┼şmesi; ROIC -%3.6, EBITDA marj -%3.0.",
      "conflicting_factors": [
        "STOP_MULTIPLIER_REGIME_UNDEFINED",
        "SPREAD_AVG_0.10_VS_1.0",
        "EDGE_0.002_CONFLICT",
        "PIT_MEMBERSHIP_UNVERIFIED"
      ],
      "user_override": null,
      "invalidation_conditions": "COLD_START'─▒n OOS>=200 ile `CALIBRATED` olmas─▒, python/SQL motorunun ├ğal─▒┼şt─▒r─▒l─▒p `S_news`/`S_macro`/`S_cross_asset`/`S_sector`/`Stop_ATR`/`Q_final` ├╝retmesi ve portf├Ây mutabakat─▒n─▒n tamamlanmas─▒.",
      "next_evaluation_trigger": "Portf├Ây mutabakat onay─▒ + ├ğal─▒┼şma zaman─▒ motor do─şrulamas─▒ + sonraki EOD kesiti"
    },
    {
      "symbol": "PAYO",
      "scope": "CANDIDATE_AL",
      "action": "WAIT",
      "operational_label": "BEKLE",
      "decision_basis": "TEMPORARY_GATE_OR_DATA_LOCK",
      "reason_codes": [
        "COLD_START_LOCK",
        "DATA_QUALITY",
        "MERGER_PRICE_PIN_REDUCTION",
        "RECONCILIATION_REQUIRED"
      ],
      "arfez_score": null,
      "exit_risk_score": null,
      "q_final": null,
      "q_final_status": "NOT_COMPUTED",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_COMPUTED",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "reasons_top3": [
        "Sistem kilidi (`┬ğ75` & `┬ğ77` Ad─▒m 5/13): `CALIBRATION_MODE=COLD_START` (`WAIT('COLD_START_LOCK')`), `S_news=NOT_COMPUTED_BY_AGENT`, `Forecast P10/P50/P90=NOT_AVAILABLE` (`RUNTIME_UNVERIFIED`) ve `A0` A┼şama-6 `hard_blocks_for_a5` AL kap─▒s─▒n─▒ bloke eder.",
        "A4 risk & boyutland─▒rma (`Q_final=null`): `Stop_ATR=null` (`STOP_MULTIPLIER_REGIME_UNDEFINED`), `comm=MISSING` ve `RECONCILIATION_REQUIRED` y├╝z├╝nden `Q_planned`/`Q_final` hesaplanamaz; tan─▒sal 60G korelasyon band─▒=`NO_CORR_CAP`, `max_corr_60d=0.1311`.",
        "A2/A3 sembol profili (`C_t=$7.19`): `s_tech_raw=0.1045`, `W-2026-11-B` (`S_growth=-0.868`, `S_health=+1.000`, `S_val=+0.406`) ÔÇö Nuvei aktif M&A s├Âzle┼şmesi; ROIC %21.4, OCF/NI 4.74x, net nakit."
      ],
      "bear_case": "PAYO (Financials) y├╝ksek volatilite (`VIX=24.61`, `SPY < SMA50/200`) ortam─▒nda `Gap_99=3.48%` kuyruk riski ta┼ş─▒r; Nuvei aktif M&A s├Âzle┼şmesi; ROIC %21.4, OCF/NI 4.74x, net nakit.",
      "conflicting_factors": [
        "STOP_MULTIPLIER_REGIME_UNDEFINED",
        "SPREAD_AVG_0.10_VS_1.0",
        "EDGE_0.002_CONFLICT",
        "PIT_MEMBERSHIP_UNVERIFIED"
      ],
      "user_override": null,
      "invalidation_conditions": "COLD_START'─▒n OOS>=200 ile `CALIBRATED` olmas─▒, python/SQL motorunun ├ğal─▒┼şt─▒r─▒l─▒p `S_news`/`S_macro`/`S_cross_asset`/`S_sector`/`Stop_ATR`/`Q_final` ├╝retmesi ve portf├Ây mutabakat─▒n─▒n tamamlanmas─▒.",
      "next_evaluation_trigger": "Portf├Ây mutabakat onay─▒ + ├ğal─▒┼şma zaman─▒ motor do─şrulamas─▒ + sonraki EOD kesiti"
    },
    {
      "symbol": "CRWV",
      "scope": "CANDIDATE_AL",
      "action": "WAIT",
      "operational_label": "BEKLE",
      "decision_basis": "TEMPORARY_GATE_OR_DATA_LOCK",
      "reason_codes": [
        "COLD_START_LOCK",
        "DATA_QUALITY",
        "CORR_50PCT_REDUCE_0_7909",
        "RECONCILIATION_REQUIRED"
      ],
      "arfez_score": null,
      "exit_risk_score": null,
      "q_final": null,
      "q_final_status": "NOT_COMPUTED",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_COMPUTED",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "reasons_top3": [
        "Sistem kilidi (`┬ğ75` & `┬ğ77` Ad─▒m 5/13): `CALIBRATION_MODE=COLD_START` (`WAIT('COLD_START_LOCK')`), `S_news=NOT_COMPUTED_BY_AGENT`, `Forecast P10/P50/P90=NOT_AVAILABLE` (`RUNTIME_UNVERIFIED`) ve `A0` A┼şama-6 `hard_blocks_for_a5` AL kap─▒s─▒n─▒ bloke eder.",
        "A4 risk & boyutland─▒rma (`Q_final=null`): `Stop_ATR=null` (`STOP_MULTIPLIER_REGIME_UNDEFINED`), `comm=MISSING` ve `RECONCILIATION_REQUIRED` y├╝z├╝nden `Q_planned`/`Q_final` hesaplanamaz; tan─▒sal 60G korelasyon band─▒=`50PCT_REDUCE_DIAG`, `max_corr_60d=0.7909`.",
        "A2/A3 sembol profili (`C_t=$39.55`): `s_tech_raw=-0.879`, `W-2026-11-B` (`S_growth=+0.993`, `S_health=-1.000`, `S_val=NOT_COMPUTED`) ÔÇö +%168 gelir b├╝y├╝mesi ama -$2.08B 9M zarar, $46.87B bor├ğ ($10.57B <12ay vade duvar─▒ + yeni DDTL); SKHY ¤ü=0.7909."
      ],
      "bear_case": "CRWV (Information Technology) y├╝ksek volatilite (`VIX=24.61`, `SPY < SMA50/200`) ortam─▒nda `Gap_99=9.51%` kuyruk riski ta┼ş─▒r; +%168 gelir b├╝y├╝mesi ama -$2.08B 9M zarar, $46.87B bor├ğ ($10.57B <12ay vade duvar─▒ + yeni DDTL); SKHY ¤ü=0.7909.",
      "conflicting_factors": [
        "STOP_MULTIPLIER_REGIME_UNDEFINED",
        "SPREAD_AVG_0.10_VS_1.0",
        "EDGE_0.002_CONFLICT",
        "PIT_MEMBERSHIP_UNVERIFIED"
      ],
      "user_override": null,
      "invalidation_conditions": "COLD_START'─▒n OOS>=200 ile `CALIBRATED` olmas─▒, python/SQL motorunun ├ğal─▒┼şt─▒r─▒l─▒p `S_news`/`S_macro`/`S_cross_asset`/`S_sector`/`Stop_ATR`/`Q_final` ├╝retmesi ve portf├Ây mutabakat─▒n─▒n tamamlanmas─▒.",
      "next_evaluation_trigger": "Portf├Ây mutabakat onay─▒ + ├ğal─▒┼şma zaman─▒ motor do─şrulamas─▒ + sonraki EOD kesiti"
    },
    {
      "symbol": "GLXY",
      "scope": "CANDIDATE_AL",
      "action": "WAIT",
      "operational_label": "BEKLE",
      "decision_basis": "TEMPORARY_GATE_OR_DATA_LOCK",
      "reason_codes": [
        "COLD_START_LOCK",
        "DATA_QUALITY",
        "INVALID_STRUCTURAL_STOP_ABOVE_ENTRY",
        "RECONCILIATION_REQUIRED"
      ],
      "arfez_score": null,
      "exit_risk_score": null,
      "q_final": null,
      "q_final_status": "NOT_COMPUTED",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_COMPUTED",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "reasons_top3": [
        "Sistem kilidi (`┬ğ75` & `┬ğ77` Ad─▒m 5/13): `CALIBRATION_MODE=COLD_START` (`WAIT('COLD_START_LOCK')`), `S_news=NOT_COMPUTED_BY_AGENT`, `Forecast P10/P50/P90=NOT_AVAILABLE` (`RUNTIME_UNVERIFIED`) ve `A0` A┼şama-6 `hard_blocks_for_a5` AL kap─▒s─▒n─▒ bloke eder.",
        "A4 risk & boyutland─▒rma (`Q_final=null`): `Stop_ATR=null` (`STOP_MULTIPLIER_REGIME_UNDEFINED`), `comm=MISSING` ve `RECONCILIATION_REQUIRED` y├╝z├╝nden `Q_planned`/`Q_final` hesaplanamaz; tan─▒sal 60G korelasyon band─▒=`NO_CORR_CAP`, `max_corr_60d=0.7234`.",
        "A2/A3 sembol profili (`C_t=$8.92`): `s_tech_raw=-0.916`, `W-2026-11-B` (`S_growth=-1.000`, `S_health=N/A`, `S_val=NOT_APPL`) ÔÇö 15.12 $445M tahvil nakden ├Âdendi; ancak broker gelir ┼şi┼şkinli─şi, FCF -$2.14B, k─▒r─▒k pivot."
      ],
      "bear_case": "GLXY (Financials) y├╝ksek volatilite (`VIX=24.61`, `SPY < SMA50/200`) ortam─▒nda `Gap_99=7.65%` kuyruk riski ta┼ş─▒r; 15.12 $445M tahvil nakden ├Âdendi; ancak broker gelir ┼şi┼şkinli─şi, FCF -$2.14B, k─▒r─▒k pivot.",
      "conflicting_factors": [
        "STOP_MULTIPLIER_REGIME_UNDEFINED",
        "SPREAD_AVG_0.10_VS_1.0",
        "EDGE_0.002_CONFLICT",
        "PIT_MEMBERSHIP_UNVERIFIED",
        "INVALID_STRUCTURAL_STOP_ABOVE_ENTRY"
      ],
      "user_override": null,
      "invalidation_conditions": "COLD_START'─▒n OOS>=200 ile `CALIBRATED` olmas─▒, python/SQL motorunun ├ğal─▒┼şt─▒r─▒l─▒p `S_news`/`S_macro`/`S_cross_asset`/`S_sector`/`Stop_ATR`/`Q_final` ├╝retmesi ve portf├Ây mutabakat─▒n─▒n tamamlanmas─▒.",
      "next_evaluation_trigger": "Portf├Ây mutabakat onay─▒ + ├ğal─▒┼şma zaman─▒ motor do─şrulamas─▒ + sonraki EOD kesiti"
    },
    {
      "symbol": "TPG",
      "scope": "CANDIDATE_AL",
      "action": "WAIT",
      "operational_label": "BEKLE",
      "decision_basis": "TEMPORARY_GATE_OR_DATA_LOCK",
      "reason_codes": [
        "COLD_START_LOCK",
        "DATA_QUALITY",
        "RECONCILIATION_REQUIRED"
      ],
      "arfez_score": null,
      "exit_risk_score": null,
      "q_final": null,
      "q_final_status": "NOT_COMPUTED",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_COMPUTED",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "reasons_top3": [
        "Sistem kilidi (`┬ğ75` & `┬ğ77` Ad─▒m 5/13): `CALIBRATION_MODE=COLD_START` (`WAIT('COLD_START_LOCK')`), `S_news=NOT_COMPUTED_BY_AGENT`, `Forecast P10/P50/P90=NOT_AVAILABLE` (`RUNTIME_UNVERIFIED`) ve `A0` A┼şama-6 `hard_blocks_for_a5` AL kap─▒s─▒n─▒ bloke eder.",
        "A4 risk & boyutland─▒rma (`Q_final=null`): `Stop_ATR=null` (`STOP_MULTIPLIER_REGIME_UNDEFINED`), `comm=MISSING` ve `RECONCILIATION_REQUIRED` y├╝z├╝nden `Q_planned`/`Q_final` hesaplanamaz; tan─▒sal 60G korelasyon band─▒=`NO_CORR_CAP`, `max_corr_60d=0.3993`.",
        "A2/A3 sembol profili (`C_t=$43.16`): `s_tech_raw=-0.2849`, `W-2026-11-B` (`S_growth=+0.506`, `S_health=N/A`, `S_val=NOT_APPL`) ÔÇö OCF/NI 2.71x, %34.2 SBC/Gelir, $2.28B bor├ğ + $2.62B NCI."
      ],
      "bear_case": "TPG (Financials) y├╝ksek volatilite (`VIX=24.61`, `SPY < SMA50/200`) ortam─▒nda `Gap_99=3.23%` kuyruk riski ta┼ş─▒r; OCF/NI 2.71x, %34.2 SBC/Gelir, $2.28B bor├ğ + $2.62B NCI.",
      "conflicting_factors": [
        "STOP_MULTIPLIER_REGIME_UNDEFINED",
        "SPREAD_AVG_0.10_VS_1.0",
        "EDGE_0.002_CONFLICT",
        "PIT_MEMBERSHIP_UNVERIFIED"
      ],
      "user_override": null,
      "invalidation_conditions": "COLD_START'─▒n OOS>=200 ile `CALIBRATED` olmas─▒, python/SQL motorunun ├ğal─▒┼şt─▒r─▒l─▒p `S_news`/`S_macro`/`S_cross_asset`/`S_sector`/`Stop_ATR`/`Q_final` ├╝retmesi ve portf├Ây mutabakat─▒n─▒n tamamlanmas─▒.",
      "next_evaluation_trigger": "Portf├Ây mutabakat onay─▒ + ├ğal─▒┼şma zaman─▒ motor do─şrulamas─▒ + sonraki EOD kesiti"
    },
    {
      "symbol": "ABCL",
      "scope": "CANDIDATE_AL",
      "action": "WAIT",
      "operational_label": "BEKLE",
      "decision_basis": "TEMPORARY_GATE_OR_DATA_LOCK",
      "reason_codes": [
        "COLD_START_LOCK",
        "DATA_QUALITY",
        "RECONCILIATION_REQUIRED"
      ],
      "arfez_score": null,
      "exit_risk_score": null,
      "q_final": null,
      "q_final_status": "NOT_COMPUTED",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_COMPUTED",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "reasons_top3": [
        "Sistem kilidi (`┬ğ75` & `┬ğ77` Ad─▒m 5/13): `CALIBRATION_MODE=COLD_START` (`WAIT('COLD_START_LOCK')`), `S_news=NOT_COMPUTED_BY_AGENT`, `Forecast P10/P50/P90=NOT_AVAILABLE` (`RUNTIME_UNVERIFIED`) ve `A0` A┼şama-6 `hard_blocks_for_a5` AL kap─▒s─▒n─▒ bloke eder.",
        "A4 risk & boyutland─▒rma (`Q_final=null`): `Stop_ATR=null` (`STOP_MULTIPLIER_REGIME_UNDEFINED`), `comm=MISSING` ve `RECONCILIATION_REQUIRED` y├╝z├╝nden `Q_planned`/`Q_final` hesaplanamaz; tan─▒sal 60G korelasyon band─▒=`NO_CORR_CAP`, `max_corr_60d=0.52`.",
        "A2/A3 sembol profili (`C_t=$10.82`): `s_tech_raw=-0.2332`, `W-2026-11-B` (`S_growth=N/A`, `S_health=-1.000`, `S_val=NOT_COMPUTED`) ÔÇö Nakit pisti 4.99 y─▒l ($164M nakit), ama ROIC -%15.5, SBC %72.0, derin negatif marj."
      ],
      "bear_case": "ABCL (Health Care) y├╝ksek volatilite (`VIX=24.61`, `SPY < SMA50/200`) ortam─▒nda `Gap_99=4.50%` kuyruk riski ta┼ş─▒r; Nakit pisti 4.99 y─▒l ($164M nakit), ama ROIC -%15.5, SBC %72.0, derin negatif marj.",
      "conflicting_factors": [
        "STOP_MULTIPLIER_REGIME_UNDEFINED",
        "SPREAD_AVG_0.10_VS_1.0",
        "EDGE_0.002_CONFLICT",
        "PIT_MEMBERSHIP_UNVERIFIED",
        "ABCL_STOP_STRUCT_A3_9.5259_VS_A4_10.2233"
      ],
      "user_override": null,
      "invalidation_conditions": "COLD_START'─▒n OOS>=200 ile `CALIBRATED` olmas─▒, python/SQL motorunun ├ğal─▒┼şt─▒r─▒l─▒p `S_news`/`S_macro`/`S_cross_asset`/`S_sector`/`Stop_ATR`/`Q_final` ├╝retmesi ve portf├Ây mutabakat─▒n─▒n tamamlanmas─▒.",
      "next_evaluation_trigger": "Portf├Ây mutabakat onay─▒ + ├ğal─▒┼şma zaman─▒ motor do─şrulamas─▒ + sonraki EOD kesiti"
    },
    {
      "symbol": "ASELS",
      "scope": "POSITION_BIST_OUT_OF_SCOPE",
      "action": "WAIT",
      "operational_label": "KAPSAM_DISI_FAZ2",
      "decision_basis": "OUT_OF_PHASE_1_SCOPE",
      "reason_codes": [
        "UNIVERSE_OUT_OF_SCOPE",
        "FAZ_2_PASIF"
      ],
      "arfez_score": null,
      "exit_risk_score": null,
      "q_final": null,
      "q_final_status": "NOT_COMPUTED",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_COMPUTED",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "reasons_top3": [
        "BIST/TRY pozisyonu (`39` lot @ Ôé║354.50) B├Âl├╝m 74.2 & 76.7 gere─şi Faz-1 ABD kapsam─▒ d─▒┼ş─▒ndad─▒r.",
        "Otomatik emir/sat─▒┼ş ├╝retilmez; portf├Ây toplam mutabakat─▒nda kur/kapsam ayr─▒m─▒yla izlenir.",
        "A0/A2/A3/A4 aras─▒nda tam mutabakatla kapsam d─▒┼ş─▒ / ret stat├╝s├╝ teyit edilmi┼ştir."
      ],
      "bear_case": "BIST kur/likidite riski (USDTRY=51.20) Faz-1 ABD risk motoru d─▒┼ş─▒ndad─▒r.",
      "conflicting_factors": [
        "USER_TOTAL_PORTFOLIO_INCLUDES_ASELS_VS_PHASE1_US_ONLY"
      ],
      "user_override": null,
      "invalidation_conditions": "Faz-2 BIST aktivasyonu veya kullan─▒c─▒n─▒n ASELS hari├ğ mutabakat─▒.",
      "next_evaluation_trigger": "Faz-2 kapsam aktivasyonu"
    },
    {
      "symbol": "ACHR",
      "scope": "CANDIDATE_REJECTED",
      "action": "REJECT",
      "operational_label": "RED",
      "decision_basis": "PERMANENT_UNIVERSE_EXCLUSION",
      "reason_codes": [
        "UNIVERSE_INELIGIBLE",
        "PRICE_LT_5_USD"
      ],
      "arfez_score": null,
      "exit_risk_score": null,
      "q_final": null,
      "q_final_status": "NOT_APPLICABLE_REJECTED",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_COMPUTED",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "reasons_top3": [
        "B├Âl├╝m 76.7 evren kap─▒s─▒ ihlali: ['UNIVERSE_INELIGIBLE', 'PRICE_LT_5_USD'].",
        "Yap─▒sal evren uygunsuzlu─şu nedeniyle W-2026-11-B veya Q_final de─şerlendirmesine al─▒nmaz.",
        "A0/A2/A3/A4 aras─▒nda tam mutabakatla kapsam d─▒┼ş─▒ / ret stat├╝s├╝ teyit edilmi┼ştir."
      ],
      "bear_case": "Fiyat<$5, <$20M ADV, <252G tarih├ğe veya NYSE non-S&P500 / REIT d─▒┼şlama kriteri kal─▒c─▒ likidite/yap─▒sal risk olu┼şturur.",
      "conflicting_factors": [],
      "user_override": null,
      "invalidation_conditions": "Sembol├╝n S&P 500 endeksine al─▒nmas─▒ + >=$5 + >=$20M ADV + >=252G i┼şlem tarih├ğesi ┼şartlar─▒n─▒n tamam─▒n─▒ sa─şlamas─▒.",
      "next_evaluation_trigger": "├çeyreklik S&P 500 / NASDAQ evren taramas─▒"
    },
    {
      "symbol": "TE",
      "scope": "CANDIDATE_REJECTED",
      "action": "REJECT",
      "operational_label": "RED",
      "decision_basis": "PERMANENT_UNIVERSE_EXCLUSION",
      "reason_codes": [
        "UNIVERSE_INELIGIBLE",
        "PRICE_LT_5_USD"
      ],
      "arfez_score": null,
      "exit_risk_score": null,
      "q_final": null,
      "q_final_status": "NOT_APPLICABLE_REJECTED",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_COMPUTED",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "reasons_top3": [
        "B├Âl├╝m 76.7 evren kap─▒s─▒ ihlali: ['UNIVERSE_INELIGIBLE', 'PRICE_LT_5_USD'].",
        "Yap─▒sal evren uygunsuzlu─şu nedeniyle W-2026-11-B veya Q_final de─şerlendirmesine al─▒nmaz.",
        "A0/A2/A3/A4 aras─▒nda tam mutabakatla kapsam d─▒┼ş─▒ / ret stat├╝s├╝ teyit edilmi┼ştir."
      ],
      "bear_case": "Fiyat<$5, <$20M ADV, <252G tarih├ğe veya NYSE non-S&P500 / REIT d─▒┼şlama kriteri kal─▒c─▒ likidite/yap─▒sal risk olu┼şturur.",
      "conflicting_factors": [],
      "user_override": null,
      "invalidation_conditions": "Sembol├╝n S&P 500 endeksine al─▒nmas─▒ + >=$5 + >=$20M ADV + >=252G i┼şlem tarih├ğesi ┼şartlar─▒n─▒n tamam─▒n─▒ sa─şlamas─▒.",
      "next_evaluation_trigger": "├çeyreklik S&P 500 / NASDAQ evren taramas─▒"
    },
    {
      "symbol": "EMXC",
      "scope": "CANDIDATE_REJECTED",
      "action": "REJECT",
      "operational_label": "RED",
      "decision_basis": "PERMANENT_UNIVERSE_EXCLUSION",
      "reason_codes": [
        "UNIVERSE_INELIGIBLE",
        "ETF_EXCLUDED"
      ],
      "arfez_score": null,
      "exit_risk_score": null,
      "q_final": null,
      "q_final_status": "NOT_APPLICABLE_REJECTED",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_COMPUTED",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "reasons_top3": [
        "B├Âl├╝m 76.7 evren kap─▒s─▒ ihlali: ['UNIVERSE_INELIGIBLE', 'ETF_EXCLUDED'].",
        "Yap─▒sal evren uygunsuzlu─şu nedeniyle W-2026-11-B veya Q_final de─şerlendirmesine al─▒nmaz.",
        "A0/A2/A3/A4 aras─▒nda tam mutabakatla kapsam d─▒┼ş─▒ / ret stat├╝s├╝ teyit edilmi┼ştir."
      ],
      "bear_case": "Fiyat<$5, <$20M ADV, <252G tarih├ğe veya NYSE non-S&P500 / REIT d─▒┼şlama kriteri kal─▒c─▒ likidite/yap─▒sal risk olu┼şturur.",
      "conflicting_factors": [],
      "user_override": null,
      "invalidation_conditions": "Sembol├╝n S&P 500 endeksine al─▒nmas─▒ + >=$5 + >=$20M ADV + >=252G i┼şlem tarih├ğesi ┼şartlar─▒n─▒n tamam─▒n─▒ sa─şlamas─▒.",
      "next_evaluation_trigger": "├çeyreklik S&P 500 / NASDAQ evren taramas─▒"
    },
    {
      "symbol": "ACCV",
      "scope": "CANDIDATE_REJECTED",
      "action": "REJECT",
      "operational_label": "RED",
      "decision_basis": "PERMANENT_UNIVERSE_EXCLUSION",
      "reason_codes": [
        "UNIVERSE_INELIGIBLE",
        "SHORT_HISTORY_LT_252D",
        "ADV_LT_20M"
      ],
      "arfez_score": null,
      "exit_risk_score": null,
      "q_final": null,
      "q_final_status": "NOT_APPLICABLE_REJECTED",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_COMPUTED",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "reasons_top3": [
        "B├Âl├╝m 76.7 evren kap─▒s─▒ ihlali: ['UNIVERSE_INELIGIBLE', 'SHORT_HISTORY_LT_252D', 'ADV_LT_20M'].",
        "Yap─▒sal evren uygunsuzlu─şu nedeniyle W-2026-11-B veya Q_final de─şerlendirmesine al─▒nmaz.",
        "A0/A2/A3/A4 aras─▒nda tam mutabakatla kapsam d─▒┼ş─▒ / ret stat├╝s├╝ teyit edilmi┼ştir."
      ],
      "bear_case": "Fiyat<$5, <$20M ADV, <252G tarih├ğe veya NYSE non-S&P500 / REIT d─▒┼şlama kriteri kal─▒c─▒ likidite/yap─▒sal risk olu┼şturur.",
      "conflicting_factors": [],
      "user_override": null,
      "invalidation_conditions": "Sembol├╝n S&P 500 endeksine al─▒nmas─▒ + >=$5 + >=$20M ADV + >=252G i┼şlem tarih├ğesi ┼şartlar─▒n─▒n tamam─▒n─▒ sa─şlamas─▒.",
      "next_evaluation_trigger": "├çeyreklik S&P 500 / NASDAQ evren taramas─▒"
    },
    {
      "symbol": "SUNB",
      "scope": "CANDIDATE_REJECTED",
      "action": "REJECT",
      "operational_label": "RED",
      "decision_basis": "PERMANENT_UNIVERSE_EXCLUSION",
      "reason_codes": [
        "UNIVERSE_INELIGIBLE",
        "SHORT_HISTORY_LT_252D",
        "NYSE_NON_SP500"
      ],
      "arfez_score": null,
      "exit_risk_score": null,
      "q_final": null,
      "q_final_status": "NOT_APPLICABLE_REJECTED",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_COMPUTED",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "reasons_top3": [
        "B├Âl├╝m 76.7 evren kap─▒s─▒ ihlali: ['UNIVERSE_INELIGIBLE', 'SHORT_HISTORY_LT_252D', 'NYSE_NON_SP500'].",
        "Yap─▒sal evren uygunsuzlu─şu nedeniyle W-2026-11-B veya Q_final de─şerlendirmesine al─▒nmaz.",
        "A0/A2/A3/A4 aras─▒nda tam mutabakatla kapsam d─▒┼ş─▒ / ret stat├╝s├╝ teyit edilmi┼ştir."
      ],
      "bear_case": "Fiyat<$5, <$20M ADV, <252G tarih├ğe veya NYSE non-S&P500 / REIT d─▒┼şlama kriteri kal─▒c─▒ likidite/yap─▒sal risk olu┼şturur.",
      "conflicting_factors": [],
      "user_override": null,
      "invalidation_conditions": "Sembol├╝n S&P 500 endeksine al─▒nmas─▒ + >=$5 + >=$20M ADV + >=252G i┼şlem tarih├ğesi ┼şartlar─▒n─▒n tamam─▒n─▒ sa─şlamas─▒.",
      "next_evaluation_trigger": "├çeyreklik S&P 500 / NASDAQ evren taramas─▒"
    },
    {
      "symbol": "DPC",
      "scope": "CANDIDATE_REJECTED",
      "action": "REJECT",
      "operational_label": "RED",
      "decision_basis": "PERMANENT_UNIVERSE_EXCLUSION",
      "reason_codes": [
        "UNIVERSE_INELIGIBLE",
        "SHORT_HISTORY_LT_252D",
        "NYSE_NON_SP500"
      ],
      "arfez_score": null,
      "exit_risk_score": null,
      "q_final": null,
      "q_final_status": "NOT_APPLICABLE_REJECTED",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_COMPUTED",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "reasons_top3": [
        "B├Âl├╝m 76.7 evren kap─▒s─▒ ihlali: ['UNIVERSE_INELIGIBLE', 'SHORT_HISTORY_LT_252D', 'NYSE_NON_SP500'].",
        "Yap─▒sal evren uygunsuzlu─şu nedeniyle W-2026-11-B veya Q_final de─şerlendirmesine al─▒nmaz.",
        "A0/A2/A3/A4 aras─▒nda tam mutabakatla kapsam d─▒┼ş─▒ / ret stat├╝s├╝ teyit edilmi┼ştir."
      ],
      "bear_case": "Fiyat<$5, <$20M ADV, <252G tarih├ğe veya NYSE non-S&P500 / REIT d─▒┼şlama kriteri kal─▒c─▒ likidite/yap─▒sal risk olu┼şturur.",
      "conflicting_factors": [],
      "user_override": null,
      "invalidation_conditions": "Sembol├╝n S&P 500 endeksine al─▒nmas─▒ + >=$5 + >=$20M ADV + >=252G i┼şlem tarih├ğesi ┼şartlar─▒n─▒n tamam─▒n─▒ sa─şlamas─▒.",
      "next_evaluation_trigger": "├çeyreklik S&P 500 / NASDAQ evren taramas─▒"
    },
    {
      "symbol": "YARW",
      "scope": "CANDIDATE_REJECTED",
      "action": "REJECT",
      "operational_label": "RED",
      "decision_basis": "PERMANENT_UNIVERSE_EXCLUSION",
      "reason_codes": [
        "UNIVERSE_INELIGIBLE",
        "ADV_LT_20M"
      ],
      "arfez_score": null,
      "exit_risk_score": null,
      "q_final": null,
      "q_final_status": "NOT_APPLICABLE_REJECTED",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_COMPUTED",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "reasons_top3": [
        "B├Âl├╝m 76.7 evren kap─▒s─▒ ihlali: ['UNIVERSE_INELIGIBLE', 'ADV_LT_20M'].",
        "Yap─▒sal evren uygunsuzlu─şu nedeniyle W-2026-11-B veya Q_final de─şerlendirmesine al─▒nmaz.",
        "A0/A2/A3/A4 aras─▒nda tam mutabakatla kapsam d─▒┼ş─▒ / ret stat├╝s├╝ teyit edilmi┼ştir."
      ],
      "bear_case": "Fiyat<$5, <$20M ADV, <252G tarih├ğe veya NYSE non-S&P500 / REIT d─▒┼şlama kriteri kal─▒c─▒ likidite/yap─▒sal risk olu┼şturur.",
      "conflicting_factors": [],
      "user_override": null,
      "invalidation_conditions": "Sembol├╝n S&P 500 endeksine al─▒nmas─▒ + >=$5 + >=$20M ADV + >=252G i┼şlem tarih├ğesi ┼şartlar─▒n─▒n tamam─▒n─▒ sa─şlamas─▒.",
      "next_evaluation_trigger": "├çeyreklik S&P 500 / NASDAQ evren taramas─▒"
    },
    {
      "symbol": "BCBP",
      "scope": "CANDIDATE_REJECTED",
      "action": "REJECT",
      "operational_label": "RED",
      "decision_basis": "PERMANENT_UNIVERSE_EXCLUSION",
      "reason_codes": [
        "UNIVERSE_INELIGIBLE",
        "ADV_LT_20M"
      ],
      "arfez_score": null,
      "exit_risk_score": null,
      "q_final": null,
      "q_final_status": "NOT_APPLICABLE_REJECTED",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_COMPUTED",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "reasons_top3": [
        "B├Âl├╝m 76.7 evren kap─▒s─▒ ihlali: ['UNIVERSE_INELIGIBLE', 'ADV_LT_20M'].",
        "Yap─▒sal evren uygunsuzlu─şu nedeniyle W-2026-11-B veya Q_final de─şerlendirmesine al─▒nmaz.",
        "A0/A2/A3/A4 aras─▒nda tam mutabakatla kapsam d─▒┼ş─▒ / ret stat├╝s├╝ teyit edilmi┼ştir."
      ],
      "bear_case": "Fiyat<$5, <$20M ADV, <252G tarih├ğe veya NYSE non-S&P500 / REIT d─▒┼şlama kriteri kal─▒c─▒ likidite/yap─▒sal risk olu┼şturur.",
      "conflicting_factors": [],
      "user_override": null,
      "invalidation_conditions": "Sembol├╝n S&P 500 endeksine al─▒nmas─▒ + >=$5 + >=$20M ADV + >=252G i┼şlem tarih├ğesi ┼şartlar─▒n─▒n tamam─▒n─▒ sa─şlamas─▒.",
      "next_evaluation_trigger": "├çeyreklik S&P 500 / NASDAQ evren taramas─▒"
    },
    {
      "symbol": "CCJ",
      "scope": "CANDIDATE_REJECTED",
      "action": "REJECT",
      "operational_label": "RED",
      "decision_basis": "PERMANENT_UNIVERSE_EXCLUSION",
      "reason_codes": [
        "UNIVERSE_INELIGIBLE",
        "NYSE_NON_SP500"
      ],
      "arfez_score": null,
      "exit_risk_score": null,
      "q_final": null,
      "q_final_status": "NOT_APPLICABLE_REJECTED",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_COMPUTED",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "reasons_top3": [
        "B├Âl├╝m 76.7 evren kap─▒s─▒ ihlali: ['UNIVERSE_INELIGIBLE', 'NYSE_NON_SP500'].",
        "Yap─▒sal evren uygunsuzlu─şu nedeniyle W-2026-11-B veya Q_final de─şerlendirmesine al─▒nmaz.",
        "A0/A2/A3/A4 aras─▒nda tam mutabakatla kapsam d─▒┼ş─▒ / ret stat├╝s├╝ teyit edilmi┼ştir."
      ],
      "bear_case": "Fiyat<$5, <$20M ADV, <252G tarih├ğe veya NYSE non-S&P500 / REIT d─▒┼şlama kriteri kal─▒c─▒ likidite/yap─▒sal risk olu┼şturur.",
      "conflicting_factors": [],
      "user_override": null,
      "invalidation_conditions": "Sembol├╝n S&P 500 endeksine al─▒nmas─▒ + >=$5 + >=$20M ADV + >=252G i┼şlem tarih├ğesi ┼şartlar─▒n─▒n tamam─▒n─▒ sa─şlamas─▒.",
      "next_evaluation_trigger": "├çeyreklik S&P 500 / NASDAQ evren taramas─▒"
    },
    {
      "symbol": "ITT",
      "scope": "CANDIDATE_REJECTED",
      "action": "REJECT",
      "operational_label": "RED",
      "decision_basis": "PERMANENT_UNIVERSE_EXCLUSION",
      "reason_codes": [
        "UNIVERSE_INELIGIBLE",
        "NYSE_NON_SP500"
      ],
      "arfez_score": null,
      "exit_risk_score": null,
      "q_final": null,
      "q_final_status": "NOT_APPLICABLE_REJECTED",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_COMPUTED",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "reasons_top3": [
        "B├Âl├╝m 76.7 evren kap─▒s─▒ ihlali: ['UNIVERSE_INELIGIBLE', 'NYSE_NON_SP500'].",
        "Yap─▒sal evren uygunsuzlu─şu nedeniyle W-2026-11-B veya Q_final de─şerlendirmesine al─▒nmaz.",
        "A0/A2/A3/A4 aras─▒nda tam mutabakatla kapsam d─▒┼ş─▒ / ret stat├╝s├╝ teyit edilmi┼ştir."
      ],
      "bear_case": "Fiyat<$5, <$20M ADV, <252G tarih├ğe veya NYSE non-S&P500 / REIT d─▒┼şlama kriteri kal─▒c─▒ likidite/yap─▒sal risk olu┼şturur.",
      "conflicting_factors": [],
      "user_override": null,
      "invalidation_conditions": "Sembol├╝n S&P 500 endeksine al─▒nmas─▒ + >=$5 + >=$20M ADV + >=252G i┼şlem tarih├ğesi ┼şartlar─▒n─▒n tamam─▒n─▒ sa─şlamas─▒.",
      "next_evaluation_trigger": "├çeyreklik S&P 500 / NASDAQ evren taramas─▒"
    },
    {
      "symbol": "BWA",
      "scope": "CANDIDATE_REJECTED",
      "action": "REJECT",
      "operational_label": "RED",
      "decision_basis": "PERMANENT_UNIVERSE_EXCLUSION",
      "reason_codes": [
        "UNIVERSE_INELIGIBLE",
        "NYSE_NON_SP500"
      ],
      "arfez_score": null,
      "exit_risk_score": null,
      "q_final": null,
      "q_final_status": "NOT_APPLICABLE_REJECTED",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_COMPUTED",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "reasons_top3": [
        "B├Âl├╝m 76.7 evren kap─▒s─▒ ihlali: ['UNIVERSE_INELIGIBLE', 'NYSE_NON_SP500'].",
        "Yap─▒sal evren uygunsuzlu─şu nedeniyle W-2026-11-B veya Q_final de─şerlendirmesine al─▒nmaz.",
        "A0/A2/A3/A4 aras─▒nda tam mutabakatla kapsam d─▒┼ş─▒ / ret stat├╝s├╝ teyit edilmi┼ştir."
      ],
      "bear_case": "Fiyat<$5, <$20M ADV, <252G tarih├ğe veya NYSE non-S&P500 / REIT d─▒┼şlama kriteri kal─▒c─▒ likidite/yap─▒sal risk olu┼şturur.",
      "conflicting_factors": [],
      "user_override": null,
      "invalidation_conditions": "Sembol├╝n S&P 500 endeksine al─▒nmas─▒ + >=$5 + >=$20M ADV + >=252G i┼şlem tarih├ğesi ┼şartlar─▒n─▒n tamam─▒n─▒ sa─şlamas─▒.",
      "next_evaluation_trigger": "├çeyreklik S&P 500 / NASDAQ evren taramas─▒"
    },
    {
      "symbol": "ALH",
      "scope": "CANDIDATE_REJECTED",
      "action": "REJECT",
      "operational_label": "RED",
      "decision_basis": "PERMANENT_UNIVERSE_EXCLUSION",
      "reason_codes": [
        "UNIVERSE_INELIGIBLE",
        "NYSE_NON_SP500"
      ],
      "arfez_score": null,
      "exit_risk_score": null,
      "q_final": null,
      "q_final_status": "NOT_APPLICABLE_REJECTED",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_COMPUTED",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "reasons_top3": [
        "B├Âl├╝m 76.7 evren kap─▒s─▒ ihlali: ['UNIVERSE_INELIGIBLE', 'NYSE_NON_SP500'].",
        "Yap─▒sal evren uygunsuzlu─şu nedeniyle W-2026-11-B veya Q_final de─şerlendirmesine al─▒nmaz.",
        "A0/A2/A3/A4 aras─▒nda tam mutabakatla kapsam d─▒┼ş─▒ / ret stat├╝s├╝ teyit edilmi┼ştir."
      ],
      "bear_case": "Fiyat<$5, <$20M ADV, <252G tarih├ğe veya NYSE non-S&P500 / REIT d─▒┼şlama kriteri kal─▒c─▒ likidite/yap─▒sal risk olu┼şturur.",
      "conflicting_factors": [],
      "user_override": null,
      "invalidation_conditions": "Sembol├╝n S&P 500 endeksine al─▒nmas─▒ + >=$5 + >=$20M ADV + >=252G i┼şlem tarih├ğesi ┼şartlar─▒n─▒n tamam─▒n─▒ sa─şlamas─▒.",
      "next_evaluation_trigger": "├çeyreklik S&P 500 / NASDAQ evren taramas─▒"
    },
    {
      "symbol": "NATL",
      "scope": "CANDIDATE_REJECTED",
      "action": "REJECT",
      "operational_label": "RED",
      "decision_basis": "PERMANENT_UNIVERSE_EXCLUSION",
      "reason_codes": [
        "UNIVERSE_INELIGIBLE",
        "NYSE_NON_SP500"
      ],
      "arfez_score": null,
      "exit_risk_score": null,
      "q_final": null,
      "q_final_status": "NOT_APPLICABLE_REJECTED",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_COMPUTED",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "reasons_top3": [
        "B├Âl├╝m 76.7 evren kap─▒s─▒ ihlali: ['UNIVERSE_INELIGIBLE', 'NYSE_NON_SP500'].",
        "Yap─▒sal evren uygunsuzlu─şu nedeniyle W-2026-11-B veya Q_final de─şerlendirmesine al─▒nmaz.",
        "A0/A2/A3/A4 aras─▒nda tam mutabakatla kapsam d─▒┼ş─▒ / ret stat├╝s├╝ teyit edilmi┼ştir."
      ],
      "bear_case": "Fiyat<$5, <$20M ADV, <252G tarih├ğe veya NYSE non-S&P500 / REIT d─▒┼şlama kriteri kal─▒c─▒ likidite/yap─▒sal risk olu┼şturur.",
      "conflicting_factors": [],
      "user_override": null,
      "invalidation_conditions": "Sembol├╝n S&P 500 endeksine al─▒nmas─▒ + >=$5 + >=$20M ADV + >=252G i┼şlem tarih├ğesi ┼şartlar─▒n─▒n tamam─▒n─▒ sa─şlamas─▒.",
      "next_evaluation_trigger": "├çeyreklik S&P 500 / NASDAQ evren taramas─▒"
    },
    {
      "symbol": "CLS",
      "scope": "CANDIDATE_REJECTED",
      "action": "REJECT",
      "operational_label": "RED",
      "decision_basis": "PERMANENT_UNIVERSE_EXCLUSION",
      "reason_codes": [
        "UNIVERSE_INELIGIBLE",
        "NYSE_NON_SP500"
      ],
      "arfez_score": null,
      "exit_risk_score": null,
      "q_final": null,
      "q_final_status": "NOT_APPLICABLE_REJECTED",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_COMPUTED",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "reasons_top3": [
        "B├Âl├╝m 76.7 evren kap─▒s─▒ ihlali: ['UNIVERSE_INELIGIBLE', 'NYSE_NON_SP500'].",
        "Yap─▒sal evren uygunsuzlu─şu nedeniyle W-2026-11-B veya Q_final de─şerlendirmesine al─▒nmaz.",
        "A0/A2/A3/A4 aras─▒nda tam mutabakatla kapsam d─▒┼ş─▒ / ret stat├╝s├╝ teyit edilmi┼ştir."
      ],
      "bear_case": "Fiyat<$5, <$20M ADV, <252G tarih├ğe veya NYSE non-S&P500 / REIT d─▒┼şlama kriteri kal─▒c─▒ likidite/yap─▒sal risk olu┼şturur.",
      "conflicting_factors": [],
      "user_override": null,
      "invalidation_conditions": "Sembol├╝n S&P 500 endeksine al─▒nmas─▒ + >=$5 + >=$20M ADV + >=252G i┼şlem tarih├ğesi ┼şartlar─▒n─▒n tamam─▒n─▒ sa─şlamas─▒.",
      "next_evaluation_trigger": "├çeyreklik S&P 500 / NASDAQ evren taramas─▒"
    },
    {
      "symbol": "CRBG",
      "scope": "CANDIDATE_REJECTED",
      "action": "REJECT",
      "operational_label": "RED",
      "decision_basis": "PERMANENT_UNIVERSE_EXCLUSION",
      "reason_codes": [
        "UNIVERSE_INELIGIBLE",
        "NYSE_NON_SP500"
      ],
      "arfez_score": null,
      "exit_risk_score": null,
      "q_final": null,
      "q_final_status": "NOT_APPLICABLE_REJECTED",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_COMPUTED",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "reasons_top3": [
        "B├Âl├╝m 76.7 evren kap─▒s─▒ ihlali: ['UNIVERSE_INELIGIBLE', 'NYSE_NON_SP500'].",
        "Yap─▒sal evren uygunsuzlu─şu nedeniyle W-2026-11-B veya Q_final de─şerlendirmesine al─▒nmaz.",
        "A0/A2/A3/A4 aras─▒nda tam mutabakatla kapsam d─▒┼ş─▒ / ret stat├╝s├╝ teyit edilmi┼ştir."
      ],
      "bear_case": "Fiyat<$5, <$20M ADV, <252G tarih├ğe veya NYSE non-S&P500 / REIT d─▒┼şlama kriteri kal─▒c─▒ likidite/yap─▒sal risk olu┼şturur.",
      "conflicting_factors": [],
      "user_override": null,
      "invalidation_conditions": "Sembol├╝n S&P 500 endeksine al─▒nmas─▒ + >=$5 + >=$20M ADV + >=252G i┼şlem tarih├ğesi ┼şartlar─▒n─▒n tamam─▒n─▒ sa─şlamas─▒.",
      "next_evaluation_trigger": "├çeyreklik S&P 500 / NASDAQ evren taramas─▒"
    },
    {
      "symbol": "OGE",
      "scope": "CANDIDATE_REJECTED",
      "action": "REJECT",
      "operational_label": "RED",
      "decision_basis": "PERMANENT_UNIVERSE_EXCLUSION",
      "reason_codes": [
        "UNIVERSE_INELIGIBLE",
        "NYSE_NON_SP500"
      ],
      "arfez_score": null,
      "exit_risk_score": null,
      "q_final": null,
      "q_final_status": "NOT_APPLICABLE_REJECTED",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_COMPUTED",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "reasons_top3": [
        "B├Âl├╝m 76.7 evren kap─▒s─▒ ihlali: ['UNIVERSE_INELIGIBLE', 'NYSE_NON_SP500'].",
        "Yap─▒sal evren uygunsuzlu─şu nedeniyle W-2026-11-B veya Q_final de─şerlendirmesine al─▒nmaz.",
        "A0/A2/A3/A4 aras─▒nda tam mutabakatla kapsam d─▒┼ş─▒ / ret stat├╝s├╝ teyit edilmi┼ştir."
      ],
      "bear_case": "Fiyat<$5, <$20M ADV, <252G tarih├ğe veya NYSE non-S&P500 / REIT d─▒┼şlama kriteri kal─▒c─▒ likidite/yap─▒sal risk olu┼şturur.",
      "conflicting_factors": [],
      "user_override": null,
      "invalidation_conditions": "Sembol├╝n S&P 500 endeksine al─▒nmas─▒ + >=$5 + >=$20M ADV + >=252G i┼şlem tarih├ğesi ┼şartlar─▒n─▒n tamam─▒n─▒ sa─şlamas─▒.",
      "next_evaluation_trigger": "├çeyreklik S&P 500 / NASDAQ evren taramas─▒"
    },
    {
      "symbol": "AA",
      "scope": "CANDIDATE_REJECTED",
      "action": "REJECT",
      "operational_label": "RED",
      "decision_basis": "PERMANENT_UNIVERSE_EXCLUSION",
      "reason_codes": [
        "UNIVERSE_INELIGIBLE",
        "NYSE_NON_SP500"
      ],
      "arfez_score": null,
      "exit_risk_score": null,
      "q_final": null,
      "q_final_status": "NOT_APPLICABLE_REJECTED",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_COMPUTED",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "reasons_top3": [
        "B├Âl├╝m 76.7 evren kap─▒s─▒ ihlali: ['UNIVERSE_INELIGIBLE', 'NYSE_NON_SP500'].",
        "Yap─▒sal evren uygunsuzlu─şu nedeniyle W-2026-11-B veya Q_final de─şerlendirmesine al─▒nmaz.",
        "A0/A2/A3/A4 aras─▒nda tam mutabakatla kapsam d─▒┼ş─▒ / ret stat├╝s├╝ teyit edilmi┼ştir."
      ],
      "bear_case": "Fiyat<$5, <$20M ADV, <252G tarih├ğe veya NYSE non-S&P500 / REIT d─▒┼şlama kriteri kal─▒c─▒ likidite/yap─▒sal risk olu┼şturur.",
      "conflicting_factors": [],
      "user_override": null,
      "invalidation_conditions": "Sembol├╝n S&P 500 endeksine al─▒nmas─▒ + >=$5 + >=$20M ADV + >=252G i┼şlem tarih├ğesi ┼şartlar─▒n─▒n tamam─▒n─▒ sa─şlamas─▒.",
      "next_evaluation_trigger": "├çeyreklik S&P 500 / NASDAQ evren taramas─▒"
    },
    {
      "symbol": "BXMT",
      "scope": "CANDIDATE_REJECTED",
      "action": "REJECT",
      "operational_label": "RED",
      "decision_basis": "PERMANENT_UNIVERSE_EXCLUSION",
      "reason_codes": [
        "UNIVERSE_INELIGIBLE",
        "NYSE_NON_SP500",
        "REIT_EXCLUDED"
      ],
      "arfez_score": null,
      "exit_risk_score": null,
      "q_final": null,
      "q_final_status": "NOT_APPLICABLE_REJECTED",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_COMPUTED",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED",
      "reasons_top3": [
        "B├Âl├╝m 76.7 evren kap─▒s─▒ ihlali: ['UNIVERSE_INELIGIBLE', 'NYSE_NON_SP500', 'REIT_EXCLUDED'].",
        "Yap─▒sal evren uygunsuzlu─şu nedeniyle W-2026-11-B veya Q_final de─şerlendirmesine al─▒nmaz.",
        "A0/A2/A3/A4 aras─▒nda tam mutabakatla kapsam d─▒┼ş─▒ / ret stat├╝s├╝ teyit edilmi┼ştir."
      ],
      "bear_case": "Fiyat<$5, <$20M ADV, <252G tarih├ğe veya NYSE non-S&P500 / REIT d─▒┼şlama kriteri kal─▒c─▒ likidite/yap─▒sal risk olu┼şturur.",
      "conflicting_factors": [],
      "user_override": null,
      "invalidation_conditions": "Sembol├╝n S&P 500 endeksine al─▒nmas─▒ + >=$5 + >=$20M ADV + >=252G i┼şlem tarih├ğesi ┼şartlar─▒n─▒n tamam─▒n─▒ sa─şlamas─▒.",
      "next_evaluation_trigger": "├çeyreklik S&P 500 / NASDAQ evren taramas─▒"
    }
  ],
  "evidence_records": [
    {
      "metric_or_claim_id": "CBOE_VIX_2026_12_14",
      "symbol_or_scope": "GLOBAL_MACRO",
      "value": {
        "vix_2026_12_14": 24.61,
        "vix_2026_12_11": 23.25,
        "vix_2026_12_10": 26.23,
        "vix_252d_median": 17.485
      },
      "source_url": "https://cdn.cboe.com/api/global/us_indices/daily_prices/VIX_History.csv",
      "source_type": "OFFICIAL_MACRO_FRED_BLS_CBOE",
      "published_at": "2026-12-14T21:15:00Z",
      "available_at": "2026-12-15T00:00:00Z",
      "asof_date": "2026-12-14",
      "retrieved_at": "2026-12-16T07:55:19Z",
      "revision_no": 1,
      "quality_status": "VALID",
      "calculation_method": "PYTHON_SQL_ENGINE",
      "calculation_status": "COMPUTED",
      "independent_verification_status": "VERIFIED_PRIMARY_MATCH"
    },
    {
      "metric_or_claim_id": "US_TREASURY_YIELD_AND_TBILL_4W_2026_12_14",
      "symbol_or_scope": "GLOBAL_MACRO",
      "value": {
        "us_10y_pct": 4.86,
        "us_2y_pct": 4.72,
        "spread_10y_2y_bps": 14.0,
        "tbill_4w_bd_pct": 4.11,
        "tbill_4w_ce_pct": 4.18
      },
      "source_url": "https://home.treasury.gov/resource-center/data-chart-center/interest-rates/daily-treasury-rates.csv/2026/all?type=daily_treasury_yield_curve&field_tdr_date_value=2026&page&_format=csv",
      "source_type": "OFFICIAL_MACRO_FRED_BLS_CBOE",
      "published_at": "2026-12-14T22:00:00Z",
      "available_at": "2026-12-15T00:00:00Z",
      "asof_date": "2026-12-14",
      "retrieved_at": "2026-12-16T07:55:19Z",
      "revision_no": 1,
      "quality_status": "VALID",
      "calculation_method": "FORMULA_SPEC_78_6",
      "calculation_status": "COMPUTED",
      "independent_verification_status": "VERIFIED_PRIMARY_MATCH"
    },
    {
      "metric_or_claim_id": "FRED_HY_OAS_252D_SERIES",
      "symbol_or_scope": "GLOBAL_MACRO",
      "value": null,
      "source_url": "https://fred.stlouisfed.org/graph/fredgraph.csv?id=BAMLH0A0HYM2",
      "source_type": "OFFICIAL_MACRO_FRED_BLS_CBOE",
      "published_at": "2026-12-14T23:00:00Z",
      "available_at": "2026-12-15T00:00:00Z",
      "asof_date": "2026-12-14",
      "retrieved_at": "2026-12-16T07:55:19Z",
      "revision_no": null,
      "quality_status": "MISSING",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "NOT_COMPUTED",
      "independent_verification_status": "UNVERIFIED"
    },
    {
      "metric_or_claim_id": "CROSS_ASSET_SPY_RSP_DXY_2026_12_14",
      "symbol_or_scope": "GLOBAL_CROSS_ASSET",
      "value": {
        "spy_close": 697.43,
        "spy_r20d_pct": -7.55,
        "rsp_r20d_pct": -4.94,
        "s_eqw_diag": 0.6535,
        "dxy_close": 105.92,
        "dxy_z20_sample": 2.0242,
        "s_dxy_diag": -0.8097,
        "breadth_pct": null
      },
      "source_url": "https://query1.finance.yahoo.com/v8/finance/chart/SPY",
      "source_type": "TERTIARY_FALLBACK",
      "published_at": "2026-12-14T21:00:00Z",
      "available_at": "2026-12-14T21:00:00Z",
      "asof_date": "2026-12-14",
      "retrieved_at": "2026-12-16T07:55:19Z",
      "revision_no": 1,
      "quality_status": "MISSING",
      "calculation_method": "FORMULA_SPEC_78_6",
      "calculation_status": "PARTIAL",
      "independent_verification_status": "VERIFIED_PRIMARY_MATCH"
    },
    {
      "metric_or_claim_id": "GICS_SECTOR_ETF_60D_RS_2026_12_14",
      "symbol_or_scope": "SECTOR_ETFS",
      "value": {
        "SPY": -8.44,
        "XLC": -1.77,
        "XLK": -19.2,
        "XLF": -3.94,
        "XLU": 2.55,
        "XLB": -1.78,
        "XLY": 3.96,
        "XLI": -4.48,
        "XLV": 5.94
      },
      "source_url": "https://query1.finance.yahoo.com/v8/finance/chart/XLK",
      "source_type": "TERTIARY_FALLBACK",
      "published_at": "2026-12-14T21:00:00Z",
      "available_at": "2026-12-14T21:00:00Z",
      "asof_date": "2026-12-14",
      "retrieved_at": "2026-12-16T07:55:19Z",
      "revision_no": 1,
      "quality_status": "VALID",
      "calculation_method": "PYTHON_SQL_ENGINE",
      "calculation_status": "PARTIAL",
      "independent_verification_status": "VERIFIED_PRIMARY_MATCH"
    },
    {
      "metric_or_claim_id": "BLS_NOV2026_CPI_AND_NFP_FOMC_DEC2026",
      "symbol_or_scope": "MACRO_CONTEXT",
      "value": {
        "cpi_nov_mom_pct": -0.1,
        "cpi_nov_yoy_pct": 3.7,
        "core_cpi_yoy_pct": 2.9,
        "nfp_nov_k": -6,
        "unemp_nov_pct": 4.0,
        "fed_funds_dec9_pct": "4.00-4.25",
        "indpro_oct_mom_pct": -0.4
      },
      "source_url": "https://www.bls.gov/cpi/",
      "source_type": "OFFICIAL_MACRO_FRED_BLS_CBOE",
      "published_at": "2026-12-10T13:30:00Z",
      "available_at": "2026-12-10T13:30:00Z",
      "asof_date": "2026-11-30",
      "retrieved_at": "2026-12-16T07:55:19Z",
      "revision_no": 1,
      "quality_status": "DELAYED",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "PARTIAL",
      "independent_verification_status": "VERIFIED_PRIMARY_MATCH"
    },
    {
      "metric_or_claim_id": "A2_SEC_EDGAR_FUNDAMENTALS_AND_MU_BLACKOUT",
      "symbol_or_scope": "CORE_25_FUNDAMENTALS",
      "value": {
        "sec_xbrl_valid_count": 24,
        "skhy_xbrl": "MISSING",
        "mu_earnings_date": "2026-12-17 AMC",
        "s_news": "NOT_COMPUTED_BY_AGENT"
      },
      "source_url": "https://data.sec.gov/api/xbrl/companyfacts/",
      "source_type": "SEC_EDGAR",
      "published_at": "2026-12-15T22:14:44Z",
      "available_at": "2026-12-15T22:14:44Z",
      "asof_date": "2026-12-14",
      "retrieved_at": "2026-12-16T07:55:19Z",
      "revision_no": 1,
      "quality_status": "VALID",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "PARTIAL",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED"
    },
    {
      "metric_or_claim_id": "A3_TECH_AND_A4_PORTFOLIO_RISK_RECONCILIATION",
      "symbol_or_scope": "PORTFOLIO_AND_CORE_25",
      "value": {
        "us_equity_1214_usd": 1849.59,
        "cash_usd": 1176.75,
        "var_252d": null,
        "kill_switch_reliability": "BLOCKED_BY_RECONCILIATION",
        "q_final_all": null
      },
      "source_url": "https://github.com/ArfezAI/ARFEZ_AI_v6.2.1_FINAL/blob/main/16122026_GOOGLE_AI_5.md",
      "source_type": "AGENT_REPORT",
      "published_at": "2026-12-16T07:55:19Z",
      "available_at": "2026-12-16T07:55:19Z",
      "asof_date": "2026-12-14",
      "retrieved_at": "2026-12-16T07:55:19Z",
      "revision_no": 1,
      "quality_status": "CONFLICT",
      "calculation_method": "NOT_EXECUTED",
      "calculation_status": "BLOCKED",
      "independent_verification_status": "NOT_INDEPENDENTLY_VERIFIED"
    }
  ],
  "spec_conflicts": [
    "WEEKLY_LOSS_STRUCTURAL_-0.10_VS_B80_TABLE",
    "SPREAD_AVG_OHLCV_PROXY_0.10_VS_1.0",
    "EDGE_0.002_B77_ADIM10_VS_B79B2",
    "QUALITY_ENUM_7_VS_6",
    "NEGATIVE_DATA_76_9_VS_78_3",
    "CASH_RUNWAY_YEAR_VS_MONTH_78_3",
    "S_NEWS_AGE_DAYS_78_8",
    "E5_14_SAT_SUBSCORE_CONFLICTS",
    "STOP_MULTIPLIER_REGIME_UNDEFINED_79_1",
    "FRACTIONAL_QTY_VS_79A4_FLOOR"
  ],
  "unverified_or_incomplete": [
    "0_PY_RUNTIME_ENGINE_NOT_DEPLOYED (RUNTIME_UNVERIFIED)",
    "PORTFOLIO_COST_UNIT_AMBIGUITY ($297/$198/$198) & MISSING_HWM_STOP_PEAK_EQUITY",
    "SKHY_SEC_XBRL_MISSING & SHORT_HISTORY_110D_LT_252D",
    "S_NEWS_NOT_COMPUTED_BY_AGENT & S_ANALYST_S_OPTIONS_NOT_AVAILABLE",
    "FORECAST_ENGINE_1D_5D_20D_NOT_AVAILABLE (COLD_START)",
    "VAR_ES_252D_NOT_COMPUTED (6_REPRODUCIBILITY_GAPS)",
    "MACRO_BREADTH_NH_NL_SMA_PCT_MISSING & FRED_252D_HY_OAS_UNREACHABLE",
    "COMMISSION_USD_MISSING & L2_L3_NBBO_MISSING",
    "PIT_INDEX_CONSTITUENT_HISTORY_UNVERIFIED",
    "GITHUB_WRITE_UNAVAILABLE (LOCAL_WORKSPACE_ONLY)"
  ]
}
```

---

## ├ûz-Denetim Protokol├╝ (`PORMPT_GEMINI ┬ğ8` ÔÇö `10` Zorunlu Kontrol Noktas─▒)

| # | Zorunlu Denetim Maddesi | Sonu├ğ Etiketi | Do─şrulama ├ûzeti |
|---|---|---|---|
| 1 | **G├╝ncel `A0ÔÇôA5` E┼şle┼şmesi** | **`GE├çT─░`** | `A0 = GOOGLE_AI_3`, `A3 = GOOGLE_AI_4`, `A4 = GOOGLE_AI_5` ve 8 a┼şamal─▒ g├╝ncel s─▒ra eksiksiz kullan─▒ld─▒. |
| 2 | **`A4 (GOOGLE AI_5)` Risk Denetimi** | **`GE├çT─░`** | 6 VaR/ES kriteri, 60G tam matris, 11 alanl─▒ State Store, 9 kan─▒tl─▒ Kill Switch, mutabakat blokaj─▒ ve `Q_final = null` do─şruland─▒; A4 vetosu a┼ş─▒lmad─▒. |
| 3 | **`A0` A┼şama-6 ve Kritik Hatalar** | **`GE├çT─░`** | `A0` A┼şama-6 `READY_WITH_LIMITATIONS` ve 4 `hard_blocks_for_a5` kural─▒ birebir uyguland─▒. |
| 4 | **`3M` Motor vs Senaryo Ayr─▒m─▒** | **`GE├çT─░`** | Katman A varsay─▒m/mant─▒─ş─▒ 25 hisse i├ğin haz─▒rland─▒; Katman B say─▒sal hedefler `null / NOT_AVAILABLE` b─▒rak─▒ld─▒. |
| 5 | **S─▒f─▒r (`0`) ve Sahte `false` Yasa─ş─▒** | **`GE├çT─░`** | Hesaplanamayan t├╝m skor, VaR, stres, hedef ve `q_final` alanlar─▒nda `null + NOT_COMPUTED/NOT_AVAILABLE` kullan─▒ld─▒. |
| 6 | **Kan─▒t JSON ─░zlenebilirli─şi** | **`GE├çT─░`** | `evidence_records[]` ve `three_month_scenarios[]` i├ğindeki t├╝m kay─▒tlarda 11 izlenebilirlik alan─▒ eksiksiz dolduruldu. |
| 7 | **├çeli┼şki ├ç├Âz├╝m Hiyerar┼şisi** | **`GE├çT─░`** | 5 kademeli hiyerar┼şi ve `3` ├ğekirdek + ek `SPEC_CONFLICT` kay─▒tlar─▒ tek merkezde (`┬ğ9`) korundu. |
| 8 | **Karar Dayanaklar─▒n─▒n Ayr─▒m─▒** | **`GE├çT─░`** | `HOLD` / `WAIT` / `REJECT` / `UNIVERSE_OUT_OF_SCOPE` net ayr─▒ld─▒; `T-BILL_4W` (`actual_bond_purchase: false`) korundu. |
| 9 | **Sa─şlay─▒c─▒ Ailesi D├╝r├╝stl├╝─ş├╝** | **`NOT_INDEPENDENTLY_VERIFIED`** | Ayn─▒ Google sa─şlay─▒c─▒ ailesi nedeniyle `ODR-12` gere─şi `NOT_INDEPENDENTLY_VERIFIED` i┼şaretlendi. |
| 10 | **22 B├Âl├╝m & `AK-10` S─▒n─▒r─▒** | **`GE├çT─░`** | 22 numaral─▒ b├Âl├╝m, 8 de─şi┼şmez kilit ve `AK-10` s─▒n─▒r─▒ tam korundu (`LOCAL_WORKSPACE_ONLY`). |

C:\Users\OMER\OpenUltron>
