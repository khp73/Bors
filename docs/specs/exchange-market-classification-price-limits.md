# SAN Specification: Exchange Market Classification & Price-Limit Engine

**Status:** Proposed implementation specification  
**Effective rules snapshot:** 1405-10-01 (2026-12-22)  
**Scope:** Tehran Stock Exchange (TSE), Iran Fara Bourse (IFB), listed equities, rights, and ETFs.

## 1. Objective

Every security shown, screened, ranked, backtested, or recommended by SAN must carry a verified exchange and market classification plus the applicable daily price-limit rule. SAN must never infer a security's board from its name, industry, price behavior, or an old news item.

This is a data-classification and market-rules capability. It does not itself imply that a security is financially sound or suitable for investment.

## 2. Required classification dimensions

Store these as separate fields; do not collapse them into one free-text label:

- exchange: TSE | IFB | OTHER | UNKNOWN
- market_segment: TSE_MAIN | IFB_FIRST | IFB_SECOND | IFB_NOAFARIN | IFB_BASE | IFB_AGREEMENT | OTHER | UNKNOWN
- base_board: YELLOW | ORANGE | RED | NOT_APPLICABLE | UNKNOWN
- instrument_type: EQUITY | RIGHT | ETF_EQUITY | ETF_LEVERAGED_EQUITY | ETF_MIXED | OTHER
- listing_status: LISTED | BASE_MARKET_REGISTERED | AGREEMENT_MARKET | SUSPENDED | DELISTED | UNKNOWN
- classification_source, source_record_id, verified_at, effective_from, effective_to, confidence, verification_status.

market_segment and base_board must be sourced from official exchange/IFB issuer or symbol records. A base-board value is valid only when market_segment=IFB_BASE.

## 3. Price-limit rules (effective 1405-10-01)

| Instrument / market | Daily price limit |
|---|---:|
| TSE listed shares and rights (ordinary rules) | ±5% |
| IFB First Market shares and rights | ±5% |
| IFB Second Market shares and rights | ±5% |
| IFB NoAfarin shares and rights | ±5% |
| IFB Base Market – Yellow board | ±3% |
| IFB Base Market – Orange board | ±2% |
| IFB Base Market – Red board | ±1% |
| IFB Agreement Market | Do not assume a percentage; apply the current official instrument/session rule |
| Listed equity and mixed ETFs, excluding leveraged equity ETFs, where covered by the 1405-10-01 notice | ±5% |
| Listed leveraged equity ETFs | ±8% |

Important exceptions and safeguards:
- The 1405-10-01 notice explicitly excludes the Agreement Market and Base Market from the general ±5% increase.
- Do not apply the ±5% rule to every IFB security merely because it is listed on IFB.
- The base-board percentages remain Yellow ±3%, Orange ±2%, Red ±1%.
- For special sessions, reopening auctions, corporate actions, price-discovery sessions, regulatory interventions, or instrument-specific notices, the latest official market notice overrides the ordinary rule.
- A limit is a trading constraint, not a forecast, volatility estimate, or recommendation.

## 4. Rules data model

Maintain effective-dated rules in a dedicated table/configuration store, not hard-coded throughout analysis code. Suggested fields:

rule_id, exchange, market_segment, base_board, instrument_type, lower_limit_pct, upper_limit_pct, effective_from, effective_to, exceptions, source_url, source_published_at, retrieved_at, verified_by.

Use signed lower/upper values (for example, -5 and +5). Keep historical rules so backtests use the rule that applied on the historical trading date, not today's rule.

## 5. Data ingestion and verification

1. Collect the official security master/listing classification from TSE/IFB sources.
2. Collect daily market notices and rule changes from official TSE/IFB channels.
3. Keep the raw source response immutable in the Bronze layer.
4. Normalize and validate classification in Silver; publish current and historical records to Gold/API.
5. Record provider, source URL/identifier, retrieval timestamp, effective date, freshness, validation result, and fallback/provider errors.
6. Reconcile symbol changes, transfers between boards/markets, suspensions, and delistings as dated events.
7. If sources conflict, are stale, or do not identify the board unambiguously, set verification_status=UNVERIFIED, keep the raw record, exclude the security from market-specific ranking, and raise a data-quality alert. Never guess.

## 6. Required SAN reports and UI

Provide a market-segmented universe and separate result sections in every relevant daily report:

1. بورس تهران
2. فرابورس – بازار اول
3. فرابورس – بازار دوم
4. فرابورس – بازار نوآفرین
5. فرابورس – بازار پایه زرد
6. فرابورس – بازار پایه نارنجی
7. فرابورس – بازار پایه قرمز
8. فرابورس – بازار توافقی
9. سایر / نامشخص (quarantined from recommendations until verified)

For each security display at minimum:
- symbol and issuer name;
- exchange, market segment, and base-board (where applicable);
- instrument type;
- current allowed lower and upper price limits;
- applicable rule ID and effective date;
- source and last verification time;
- verification status and any special-session override.

The user must be able to filter, sort, and export securities by exchange, market segment, board, and instrument type. Show each market's own shortlist; do not merge all markets into one ranked list without retaining the market labels.

## 7. Screening and recommendation controls

- Market classification and price-limit verification are mandatory preconditions for a symbol to enter a SAN recommendation shortlist.
- Unknown/unverified classifications may be displayed in a separate data-quality section but must not be treated as verified.
- Apply liquidity and exit-risk checks independently of the board label.
- Do not treat a wider price limit as evidence of better growth potential or lower risk.
- Show market-specific comparisons; do not compare raw percentage moves without accounting for differing price limits and trading constraints.

## 8. Acceptance tests

1. A verified TSE equity on the effective date resolves to ±5%.
2. A verified IFB First, Second, or NoAfarin equity resolves to ±5%.
3. IFB Base Yellow, Orange, and Red resolve respectively to ±3%, ±2%, and ±1%.
4. An IFB Agreement Market instrument does not inherit ±5%; it requires its own official rule.
5. A leveraged equity ETF covered by the notice resolves to ±8%; a non-leveraged covered ETF resolves to ±5%.
6. A symbol with missing or conflicting board metadata is marked UNVERIFIED and cannot enter the recommendation shortlist.
7. Historical queries resolve the rule effective on the requested historical date.
8. A newer official market notice overrides the ordinary rule for its stated scope and session only.
9. Daily report output contains separate market sections and retains the classification fields on export.
10. Every resolved rule can be traced to an official source and retrieval timestamp.

## 9. Initial symbols for regression checks (classification must be re-verified)

Use these symbols as test fixtures, not as hard-coded truths:
- فکور
- واحیا
- شرانل
- سباقر
- غگز
- کقزوی

For each fixture, SAN must obtain the current official market/board classification and independently resolve the limit. Do not encode a market or board for these symbols from this document or prior chat statements.

## 10. Official rule reference

IFB Media announcement reporting the IFB market-operations notice for implementation from 1405-10-01:
https://t.me/s/Farabourse_Media?before=19413

The announcement states: listed shares and rights in IFB First, Second, and NoAfarin markets (excluding Agreement and Base Markets) move from ±3% to ±5%; leveraged equity ETFs move from ±6% to ±8%; Base Market Yellow/Orange/Red remain ±3%/±2%/±1%; Agreement Market remains unchanged.

Before production deployment, engineering must archive and link the underlying official IFB notice and the corresponding TSE notice, and confirm any subsequent market-specific or session-specific amendments.
