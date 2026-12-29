# Daily Pocket · 每日口袋

**Spend in yen. Plan in yuan.** Daily Pocket is a native Android expense tracker for people living or studying in Japan. Keep rent and utility bills in your monthly total while tracking how much you have left for meals, groceries and other everyday spending.

[**Download v1.18 APK**](DailyPocket-v1.18.apk?raw=true) · [中文使用指南](README.zh-CN.md) · [Source & build guide (ZIP)](DailyPocket-GitHub.zip?raw=true) · [SHA-256](SHA256SUMS.txt)

Android 8.0+ · Chinese interface · Java · No account required

## A month at a glance

In **v1.18**, open **其他** (Other) under monthly fixed expenses to record several purchases separately. Each line has its own currency, note and amount. Tap a line to edit it or swipe left to change the note or delete it.

| Example entry | You enter | Monthly ledger |
| --- | ---: | ---: |
| Travel · 旅游 | JPY 10,000 | CNY 450.00 |
| Spare key · 买钥匙 | CNY 23.86 | CNY 23.86 |
| **Other · 其他** | **2 entries** | **CNY 473.86** |

This example uses an illustrative rate of CNY 0.045 per yen. The app uses [Frankfurter](https://frankfurter.dev/) daily reference rates or a rate you enter. It saves each conversion, so later rate changes leave past totals intact.

- **Everyday spending** groups meals and supermarket trips by day. Weekly and monthly views show totals by label while keeping individual receipts editable.
- **Fixed expenses** cover rent, electricity, water, gas, phone, transport and other costs. Water defaults to JPY 1,180 on the first of each month. Change the recurring amount in Settings or edit a single month in the ledger.
- **Local backups** let you export and restore the ledger as JSON. Importing replaces the current ledger.

## How much can I still spend?

The daily allowance is **CNY 75**. A full week starts with **CNY 525**, plus an optional **CNY 150**. If you spend CNY 221.73, the weekly screen shows both figures until you activate the extra allowance.

| Weekly view | Remaining |
| --- | ---: |
| Available before activation | CNY 303.27 |
| Full week including the extra allowance | **CNY 453.27** |

The home screen adds CNY 75 each day, so the monthly balance excludes future days. Unused weekly extras activate the following Monday at midnight in Japan. If the week crosses a month boundary, an unclaimed extra activates on the first of the new month. An extra already claimed stays in the previous month with no deduction or second credit.

## Optional QQ logging

Manual entry works without notification access. To use automatic entry, enable **开启QQ自动记账** in Settings and grant Android notification access. The bundled APK matches the fixed display name `夏日漱石`. Changing it requires a source edit and rebuild using the included `docs/Development.md`.

| QQ message | Recorded as |
| --- | --- |
| `288` | JPY 288 |
| `超市288` | JPY 288 tagged as groceries |
| `饭23.86rmb` | CNY 23.86 tagged as a meal |
| `3.82人民币` | CNY 3.82 |

The app reads visible notification fields and cannot verify a QQ account number. Hidden or grouped messages and phone background restrictions can cause missed or duplicate entries. Yen entries waiting for a rate stay out of totals until conversion succeeds.

## Install or update

1. Download the [APK](DailyPocket-v1.18.apk?raw=true) on your phone. If GitHub opens a file page, choose **Download raw file**.
2. If upgrading, export a backup under **设置 → 导出JSON备份** and install over the existing app. Uninstalling or clearing app data deletes the local ledger.
3. Open **账本** to start. Existing “Other” bills remain as individual entries after the update.

The ledger and notification diagnostics stay on the phone. Exchange-rate requests send currency codes and dates. Expense amounts and notes stay local.

The project ZIP includes Java source, build instructions and regression tests.
