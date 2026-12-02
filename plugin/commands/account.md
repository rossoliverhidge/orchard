---
description: Show the Orchard plan and minutes left, or get a link to upgrade or top up
argument-hint: "[upgrade pro|upgrade max|topup mac|topup preview|billing]"
---

Use the `orchard-ios` skill. Call the `account` tool. With no arguments, use the status action and show its output as it is. If `$ARGUMENTS` asks to upgrade, top up or manage billing, use the matching action (upgrade_pro, upgrade_max, buy_mac_minutes, buy_preview_minutes, manage_billing) and give the user the Stripe link it returns. Never pay or open the link yourself.
