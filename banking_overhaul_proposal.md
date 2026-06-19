# Banking Overhaul Proposal

## Goals

Restore the database as the source of truth for player banking while preserving the quality-of-life benefit of centralized bank access.

The new banking model should:

- Store player bank funds in the database, not on `Body`.
- Allow each character to have multiple named bank accounts.
- Allow each account to hold multiple currencies at once.
- Let players deposit and withdraw different currencies without manually exchanging everything first.
- Keep bank branches useful for access, exchange rates, and flavor.
- Provide a clear, reliable `bank` command surface that avoids command conflicts such as `check balance`.
- Preserve old command syntax as compatibility aliases where practical.
- Leave organization banking out of scope until organizations are redesigned, then revisit it as a later organizational-feature pass.

## Current Problems

Banking currently spans several different systems:

- `Body.BankValue` stores a flattened personal balance on the character.
- `EconomyDaemon` still reads and writes database rows in `ULUser.Finance`.
- Bank rooms implement player-facing banking behavior directly.
- Staff accounting can modify financial data for online and offline characters.
- `check balance` depends on room-level routing and can fall through silently.

This creates several issues:

- Online and offline financial data can disagree.
- The source of truth is unclear.
- Balances are flattened into one amount, losing branch and currency context.
- Bank commands are hard to extend cleanly.
- `check balance` overlaps awkwardly with other systems that use the word `balance`.

## Proposed Model

Treat banks as service locations and accounts as database records.

A character may have one or more named bank accounts. Each account may hold balances in multiple currencies.

Every character should automatically have a default personal account.

Decision: every character has an implicit `Default` account, created lazily on first banking interaction. Informational banking commands may be used anywhere, but all value-changing or account-changing transactions require being at a bank branch.

Example:

```text
Kael has:

Default Account
  1,250 crowns
     35 koban
      8 questa

Savings
  5,000 crowns

Travel Fund
    300 crowns
     20 nubi
```

## Database Shape

Suggested tables, all under the `ULUser` schema:

```text
BankAccount
  id
  character_id
  character_name_snapshot
  account_name
  normalized_account_name
  home_bank
  status
  is_default
  created_at
  updated_at
  closed_at
```

```text
BankAccountBalance
  account_id
  currency
  amount
  updated_at
```

```text
BankTransaction
  id
  transaction_type
  actor_character_id
  actor_name
  character_id
  character_name_snapshot
  bank_branch
  external_reference
  memo
  created_at
```

```text
BankTransactionEntry
  id
  transaction_id
  account_id
  currency
  amount_delta
  balance_after
  note_id
  memo
```

`BankAccount.character_id` is authoritative and should refer to `ULUser.characters.id`.
Character names stored on banking records are snapshots for display, migration review, and audit readability only.
They should not be used as the live ownership key.

`BankAccountBalance` should use `(account_id, currency)` as its composite key. It should only store non-zero balances unless there is a good reason to keep zero rows.

`BankTransaction` should be an append-only transaction header, and `BankTransactionEntry` should contain the signed balance changes. This supports deposits, withdrawals, transfers, exchanges, staff adjustments, future promissory note creation/redemption, and migration events without losing the audit trail.

`BankAccountBalance` is the fast current balance table. `BankTransactionEntry` is the historical source for receipts and review.

## Architecture Boundary

The overhaul should use a separate `BankingDaemon` rather than expanding `EconomyDaemon`.

`EconomyDaemon` should remain responsible for relatively static economy reference data:

- Loaded bank branch data.
- Bank display names.
- Branch base currencies.
- Exchange-rate and fee metadata.
- Short-term compatibility wrappers for old bank accessors during migration.

`BankingDaemon` should own mutable banking behavior:

- Character bank accounts.
- Currency balances.
- Deposits, withdrawals, transfers, and exchanges.
- Ledger transactions.
- Future promissory notes.
- Future common tender/payment handling for shops and player trades.

This follows the existing daemon architecture without turning `EconomyDaemon` into the owner of all money-related behavior.

Suggested files:

```text
Daemons/BankingDaemon.cs
Lib/Data/Daemons/Banking/BankAccount.cs
Lib/Data/Daemons/Banking/BankAccountBalance.cs
Lib/Data/Daemons/Banking/BankTransaction.cs
Lib/Data/Daemons/Banking/BankTransactionEntry.cs
Lib/Data/Daemons/Banking/BankNote.cs
Lib/Data/Daemons/Banking/BankExchangeQuote.cs
Lib/Data/Daemons/Banking/BankingRepository.cs
Lib/Data/Daemons/Banking/BankingResult.cs
Lib/Data/Daemons/Banking/TenderService.cs
Lib/Data/Daemons/Banking/TenderResult.cs
Lib/BaseObject/Banking/PromissoryNote.cs
```

`BankingDaemon` should be the public game-facing facade. Commands, bank rooms, shops, trade systems, and staff tools should call it instead of writing financial rows directly.

`BankingRepository` should own SQL and database transactions. Money mutations should happen inside database transactions rather than as scattered single-row updates.

Initialization should happen after `EconomyDaemon`, because banking may need loaded branch and currency metadata.

## Account Ownership

For this pass, accounts belong only to characters and should be keyed by
`character_id` from the beginning.

Organizations are intentionally excluded because they are largely unused right
now and need their own future redesign. Organization banking, shared accounts,
and organization-specific banking permissions should be treated as a
low-priority later pass. The schema can be extended later with an owner type if
needed, but the first implementation should avoid building unused complexity.

## Account Names

Account names should be case-preserving but case-insensitive.

Names should:

- Trim leading and trailing whitespace.
- Collapse repeated internal whitespace.
- Have a maximum length of 32 characters.
- Allow letters, numbers, spaces, apostrophes, and hyphens.
- Reject color tags, markup, command syntax, and other punctuation.

Reserved names and command words should not be allowed as account names:

```text
default
all
from
to
into
in
cash
note
balance
accounts
history
open
close
rename
deposit
withdraw
transfer
exchange
redeem
verify
help
```

`Default` is protected and may not be renamed or closed.

Closing an account should require the account to be empty. The command should not automatically transfer or withdraw funds as part of closing.

When promissory notes are implemented, if they are tied to the issuing account's status, closing should also require that no active notes remain issued from that account.

## Branches

Bank branches should no longer mean "one balance per branch."

Instead, branches should represent:

- Where the player can access banking services.
- Which currencies the bank handles naturally.
- Which exchange rates and fees apply.
- Room/NPC flavor.
- Future restrictions, if desired.

This preserves the fantasy of regional banks without forcing players to travel between branches just to inspect or access basic funds.

## Currencies

Bank accounts should hold currency-specific balances.

Each stored currency balance should be an integer number of that economy's base units. The existing money model already uses a base-10 denomination ladder for each economy.

Depositing money should preserve its currency:

```text
deposit 100 crowns
deposit 20 koban
deposit all
```

`deposit all` should scan held money, carried inventory money, and money in open accessible containers. It should skip closed or inaccessible containers, ground money, and future promissory notes.

Withdrawing money should allow a currency to be specified:

```text
withdraw 100 crowns
withdraw 20 koban
```

If no currency is specified, the bank should default to the local economy currency for that bank branch.

For withdrawals, omitted currency means the bank branch's local currency. It should never mean "first available currency in the account."

Example: at an Imperial Exchequer branch, `bank withdraw 100` means `bank withdraw 100 crowns`.

If the account does not have enough of the requested currency, the bank should not silently convert funds. It should provide clear feedback:

```text
You do not have 20 koban in that account.
You have enough value in other currencies. Use BANK EXCHANGE if you want to convert funds.
```

Explicit exchange should remain a separate action.

Value-changing commands should end with a receipt-style summary of the affected account's new balance.

## Exchange Rates And Fees

Exchange rate and bank fee should be separate mechanics.

Current exchange behavior treats `ExchangeRate` as a fee percentage: exchanging 100 crowns at `0.1` produces 90 units of the target currency. The new system should not preserve that naming confusion.

Definitions:

- Exchange rate: how much target currency one unit of source currency is worth.
- Exchange fee: how much the bank charges for performing the exchange.

Example:

```text
Exchange quote:
  From: 100 crowns
  Rate: 1 crown = 1.05 koban
  Gross: 105 koban
  Fee: 5 koban
  To: 100 koban
```

The first implementation may use static exchange rates, but the data model and service should be compatible with dynamic rotating rates.

Suggested exchange-rate data:

```text
BankExchangeRate
  id
  bank_branch
  from_currency
  to_currency
  rate
  fee_basis_points
  minimum_fee
  maximum_fee
  valid_from
  valid_until
  source
```

`rate` should not use binary floating point for money math. Prefer a database decimal type or a rational numerator/denominator representation.

`fee_basis_points` is the percentage fee in hundredths of a percent. For example, `500` means 5%.

The banking service should produce an exchange quote before performing the exchange. The quote should include:

- Source amount.
- Exchange rate.
- Gross target amount before fees.
- Fee amount.
- Final target amount.
- Account affected.

All exchanges should require confirmation before funds are moved.

Dynamic rotating rates are a later feature. They can be added by updating the active `BankExchangeRate` rows on a schedule, while keeping the player command and transaction logic unchanged.

Future dynamic rates could also support speculative play, allowing players to intentionally exchange currencies in hopes of profiting from later rate movement. This should be treated as an economy feature after the base banking system is stable, not as a requirement for the initial overhaul.

## Player Commands

Add a dedicated `bank` command:

```text
bank
bank balance
bank balance <account>
bank accounts
bank history [account]
bank open <account>
bank close <account>
bank rename <account> to <new name>
bank deposit <amount|all> [currency] [into <account>]
bank withdraw <amount> [currency] [from <account>]
bank transfer <amount> [currency] from <account> to <account>
bank exchange <amount> <currency> to <currency> [in <account>]
bank help
```

The default account should be used when no account is specified.

Remote informational commands:

```text
bank
bank balance
bank balance <account>
bank accounts
bank history [account]
bank verify <note>
bank help
```

Bank-branch-only commands:

```text
bank open <account>
bank close <account>
bank rename <account> to <new name>
bank deposit <amount|all> [currency] [into <account>]
bank withdraw <amount> [currency] [from <account>]
bank transfer <amount> [currency] from <account> to <account>
bank exchange <amount> <currency> to <currency> [in <account>]
bank note <amount> [currency] [from <account>]
bank redeem <note> [into <account>]
bank cash <note>
```

Compatibility aliases can route into the same banking service:

```text
check balance
deposit <amount|all>
withdraw <amount>
exchange <amount|all> for <currency>
bankaccount
bankaccounts
```

These aliases should remain for player muscle memory, but help text should point players toward `bank`.

## Example Output

`bank balance`

```text
Your bank accounts:

Default
  1,250 crowns
     35 koban
      8 questa
  Estimated local value: 1,612 crowns

Savings
  5,000 crowns
  Estimated local value: 5,000 crowns
```

`bank balance savings`

```text
Savings
  5,000 crowns
  Estimated local value: 5,000 crowns
```

`bank accounts`

```text
Your bank accounts:
  Default
  Savings
  Travel Fund
```

`bank history`

```text
Recent banking activity:

Date        Type       Account      Change          Balance        Details
2026-05-25  Deposit    Default       +300 crowns      1,550 crowns  Imperial Exchequer
2026-05-25  Note       Savings       -500 crowns      4,500 crowns  note IE-5026-000183
2026-05-24  Exchange   Travel Fund    -20 nubi            20 nubi    to 18 crowns
2026-05-24  Exchange   Travel Fund    +18 crowns         318 crowns  from 20 nubi
```

`bank history savings`

```text
Recent banking activity for Savings:

Date        Type       Change          Balance        Details
2026-05-25  Note        -500 crowns      4,500 crowns  note IE-5026-000183
2026-05-20  Deposit   +5,000 crowns      5,000 crowns  Imperial Exchequer
```

`bank deposit all into travel fund`

```text
The teller accepts your coins and deposits them into Travel Fund.

Deposited:
  300 crowns
   20 nubi

Your balance in Travel Fund is now:
  300 crowns
   20 nubi
```

`bank withdraw 20 koban`

```text
The teller withdraws 20 koban from your Default account.

Your balance in Default is now:
  1,250 crowns
     15 koban
      8 questa
```

`bank withdraw 20 koban` when the player has enough value but not enough koban:

```text
You do not have 20 koban in your Default account.
You have enough value in other currencies. Use BANK EXCHANGE if you want to convert funds.
```

## Transaction History

Players should be able to review recent activity for their own accounts.

Suggested syntax:

```text
bank history
bank history <account>
bank history <account> <count>
```

`bank history` should be a read-only informational command and may be used remotely.

The default output should show the most recent 20 transaction entries across all accounts, with an upper limit such as 50 entries per request. Larger audit searches can remain staff-only.

History output should include:

- Date.
- Transaction type.
- Account name.
- Signed amount changed.
- Balance after the transaction.
- Brief details such as branch, note serial, exchange target, or staff memo.

Transfers and exchanges may produce multiple entries because each currency/account balance change has its own `BankTransactionEntry`. This is intentional and keeps the audit trail honest.

Player-visible history should not expose another character's private account names or hidden staff-only notes. Staff-facing audit commands can show the full ledger.

## Banking Service

Create a central banking service instead of keeping banking logic in bank rooms and `Body`.

In current UL terms, this service should be exposed as `BankingDaemon`.

Suggested responsibilities:

- `GetAccounts(characterId)`
- `GetAccount(characterId, accountName)`
- `GetBalances(accountId)`
- `OpenAccount(characterId, accountName, homeBank)`
- `CloseAccount(characterId, accountName)`
- `RenameAccount(characterId, oldName, newName)`
- `Deposit(characterId, accountName, currency, amount, actorName)`
- `Withdraw(characterId, accountName, currency, amount, actorName)`
- `Transfer(characterId, fromAccount, toAccount, currency, amount, actorName)`
- `Exchange(characterId, accountName, fromCurrency, toCurrency, amount, bankBranch, actorName)`
- `GetExchangeQuote(characterId, accountName, fromCurrency, toCurrency, amount, bankBranch)`
- `GetTransactionHistory(characterId, accountName, limit)`
- `RecordTransaction(...)`

Bank rooms and commands should call this service rather than directly editing `Body.BankValue` or `ULUser.Finance`.
Command parsing may resolve a character by name at the edge, but banking service
and repository methods should use stable IDs internally.

## Promissory Notes Post-V1 Design

Promissory notes should be deferred until after the first banking implementation
is stable. The design below is retained as post-v1 direction so the base schema
and service do not accidentally block it.

When implemented, promissory notes should be bank-issued, database-backed
currency objects. The safest first note version is closer to a cashier's check
than a personal check:

- The player asks the bank to create a note for a specific amount and currency.
- The funds are immediately removed from the source bank account.
- The bank charges a small issuance fee.
- The bank creates a physical note object with a unique serial number.
- Whoever holds the note can trade it, hand it off, store it, spend it, or redeem it at a bank.
- Redeeming the note deposits its value into a bank account or pays out physical currency.

This avoids bounced checks and makes the note itself the bearer instrument.

Promissory notes should be generic bearer instruments. They should not be payable to named characters in the post-v1 initial note design.

Issuing a promissory note should cost 0.1% of the note value, with a minimum fee of 1 base currency unit. The note's face value remains the requested amount; the fee is charged separately from the source account.

Suggested command syntax:

```text
bank note <amount> [currency] [from <account>]
bank redeem <note> [into <account>]
bank cash <note>
bank verify <note>
```

`bank verify <note>` may be used remotely because it only checks the note's recorded status and value. Creating, redeeming, or cashing notes requires a bank branch.

Example:

```text
bank note 500 crowns from savings
```

```text
The teller withdraws 500 crowns from your Savings account and writes a promissory note.
```

The resulting object might appraise or look like:

```text
A promissory note for 500 crowns, issued by the Imperial Exchequer.
Serial: IE-5026-000183
Payable to bearer.
```

### Physical Note Object

Promissory notes should be real physical items, but they should not inherit from `Money`.

`Money` represents coin piles and already has merge, split, denomination, and pickup behavior. A promissory note is a bearer instrument with a database record behind it. Treating it as a money pile would create confusing behavior and possible duplication edge cases.

Suggested object:

```text
PromissoryNote : BaseObject, IReadable
```

Suggested stored XML fields:

```text
NoteId
SerialNumber
IssuedBank
Currency
Amount
IssuedAt
```

The XML fields are for display and lookup only. The database remains authoritative for whether the note is active, spent, redeemed, voided, or expired.

The note should use a template such as:

```text
/xml/items/banking/promissory_note.xml
```

Recommended display:

```text
Short: an Imperial Exchequer promissory note for 500 crowns
Ids: note, promissory note, banknote, exchequer note
Adjs: imperial, exchequer, promissory, bank
```

`look note` and `read note` should show:

```text
This is an Imperial Exchequer promissory note for 500 crowns.
Serial: IE-5026-000183
Payable to bearer.
```

If the note is no longer active, the display should make that obvious:

```text
This is an Imperial Exchequer promissory note for 500 crowns.
Serial: IE-5026-000183
Payable to bearer.

This note has already been redeemed.
```

`appraise note` should verify the note through `BankingDaemon` and report the current status:

```text
The note appears to be valid and active.
It may be redeemed or cashed at a bank branch.
```

If verification fails because the database cannot be reached, the command should say that the note cannot currently be verified rather than treating it as valid.

Because these are high-value bearer instruments, ordinary `trash note` behavior should not silently destroy them. The safest first pass is to make promissory notes protected from ordinary trashing and direct players to redeem, cash, or visit a bank if they need staff help with a stale note.

Losing the physical note should matter. The database will still show an active note, but because the note is payable to bearer, the bank should not automatically restore lost notes through normal player commands. Staff can handle void/reissue policies later with audit commands.

### Note Data

Suggested table:

```text
BankNote
  id
  serial_number
  issuing_bank
  issuing_account_id
  issuing_character_id
  issuing_character_name_snapshot
  currency
  amount
  issue_fee
  parent_note_id
  status
  created_at
  spent_at
  spent_by
  spent_context
  redeemed_at
  redeemed_by
  redeemed_account_id
  memo
```

Suggested statuses:

```text
active
spent
redeemed
voided
expired
```

The physical note object should store only enough data to reference the database record, such as the serial number or note id. The database remains authoritative.

### Currency Behavior

Promissory notes should be valid tender for player-to-player exchanges because they are physical objects with backed value.

Promissory notes should also be valid tender in shops and automated purchase systems.

Payment systems should accept both coin objects and promissory notes through a common tender/payment helper rather than each shop checking only for `Money`.

The common helper should live with the banking layer, for example `TenderService`, and should be used by shops, player trade/exchange, bank cashing, and future purchase systems.

The helper should understand:

- Physical `Money`.
- Active `PromissoryNote` objects.

The first post-v1 tender integration pass should not support mixed payments. A purchase or priced trade should be paid with either physical coins or one promissory note, not coins plus notes together.

This keeps hand-state handling simple. Mixed payments can easily require both hands to be full at the moment a purchase resolves, which creates awkward races around destroying tender, creating change, and placing the purchased item into the buyer's hands.

The helper should not rely on `BaseObject.Value` for promissory notes. A redeemed or copied note may still have old XML fields, so every note spend must verify against the database before value is accepted.

Suggested tender flow:

1. Gather candidate tender from the player based on command context.
2. Verify every note through `BankingDaemon`.
3. Confirm all tender uses the required currency.
4. Confirm total value covers the price.
5. In a single banking operation, mark spent notes spent, create any change note, and record the transaction.
6. Only after successful verification/update should the physical objects be destroyed, moved, or replaced with change.

For the first post-v1 tender integration pass, tender selection should be intentionally conservative:

- If the player is paying with coins, use one held `Money` object.
- If the player is paying with a note, use one held `PromissoryNote` object.
- Do not combine multiple notes.
- Do not combine a note with coins.
- If the command cannot identify a single intended tender object, stop before touching any money and ask the player how they want to pay.

Ambiguous tender messaging should be direct:

```text
You are holding both coins and a promissory note. How do you want to pay?
Use PAY WITH COINS or PAY WITH NOTE.
```

If command-specific syntax is not available yet, the fallback can be:

```text
You are holding both coins and a promissory note. Hold only the coins or note you want to spend, then try again.
```

For first-pass post-v1 shop behavior:

- Shops accept active promissory notes of the correct currency.
- Shops reject voided, redeemed, or mismatched-currency notes.
- If the note is exactly equal to the price, the note is consumed/redeemed as payment.
- If the note is larger than the price, the shop consumes the original note and returns change.
- Change of 100 base currency units or more should be returned as a new promissory note.
- Change below 100 base currency units should be returned as physical coins.

Example:

```text
Price: 350 crowns
Tender: promissory note for 1,000 crowns

Shop receives: 350 crowns
Customer receives: promissory note for 650 crowns
```

```text
Price: 975 crowns
Tender: promissory note for 1,000 crowns

Shop receives: 975 crowns
Customer receives: 25 crowns in coins
```

Shop change notes should preserve the original note's issuing bank and currency. Treat the change note as a split of the original note, not as a brand-new bank issuance. The player should not be charged a second note issuance fee for receiving change.

Example:

```text
Original note: Imperial Exchequer note for 1,000 crowns
Purchase: 350 crowns
Shop receives: 350 crowns
Customer receives: Imperial Exchequer note for 650 crowns
```

The original note should be marked `spent`, and the change note should record the original note as `parent_note_id`.

If two physical notes with the same serial number somehow exist, the database status controls the outcome. The first successful spend/redeem operation wins; later copies should verify as spent, redeemed, voided, or otherwise invalid.

Exact note payments should mark the note `spent` and destroy the physical object after the database update succeeds.

Bank redemption should mark the note `redeemed`, destroy the physical object, and either credit the chosen account or produce physical coins.

For shop purchases with change:

- Original note is marked `spent`.
- Child note is created as `active`.
- Child note records `parent_note_id`.
- Physical original note is destroyed.
- Physical child note is given to the buyer, or placed in the room if the buyer cannot hold it.

If the database update succeeds but the physical change note cannot be created, the system should fail loudly to staff logs. The player should receive clear messaging and the transaction should be recoverable from the ledger.

### Player Trade And Exchange

The existing `trade` verb aliases `exchange`, but it is currently item-for-item rather than item-for-a-price. Promissory notes work naturally with the existing item-for-item version because the note is a physical object.

Implementation note: the repository currently has both a `Trade` verb that advertises `trade`/`exchange` and an `Exchange` verb that advertises `exchange`. The banking overhaul should reconcile this duplicate command surface so player item trades, bank currency exchange, and fallback messaging do not compete unpredictably.

Existing-style flow:

```text
trade sword for note
```

The post-v1 trade/tender pass should also add or extend priced trade syntax:

```text
trade <item> to <character> for <amount> <currency>
exchange <item> to <character> for <amount> <currency>
```

The offer should clearly show the requested price to both players and should accept payment using coins, promissory notes, or a combination if the payment helper eventually supports it.

Example:

```text
You offer a shining mace to Tomoe for 500 crowns.
Tomoe has thirty seconds to ACCEPT or DECLINE.
```

On acceptance, the system should atomically transfer the item and payment. If the buyer no longer has valid tender for the price, the offer should fail cleanly.

### Security Rules

Promissory notes should:

- Be backed by funds at creation time.
- Have immutable amount, currency, and serial number.
- Be redeemable only once.
- Be spendable only once.
- Check the database before redemption.
- Check the database before shop or trade payment.
- Log creation, spending, redemption, voiding, and staff adjustments as transactions.
- Be excluded from ordinary coin stacking/splitting logic.
- Be marked clearly if voided or already redeemed.
- Be protected from ordinary trash/destruction commands in the first note implementation.

## Migration

Migration needs special care because `Body.BankValue` may already contain flattened balances migrated from old bank rows.

Player state is stored in XML under `/secure/players/`, so migration should be an offline maintenance step. The engine should be stopped to prevent live player saves from racing the migration.

The migration should be done with a PowerShell or Node.js script that parses player XML directly and inserts database rows. It should not write to player files.

The migration script should not load each file through `Player.Load`/`BaseObject.Load`. Loading full player objects can trigger normal deserialization behavior and other maintenance side effects. A targeted XML reader only needs:

- character file/name
- `BankValue`
- `HasConvertedBanks`
- any legacy `BankInfo` rows still present in the player XML

The database character list should be used to cross-check which player XML files are expected, and the script should report missing, duplicate, malformed, or unmatched files instead of silently skipping them.

Before changing data, produce a report:

```text
character | Body.BankValue | HasConvertedBanks | old DB bank total | old DB bank rows
```

Suggested migration rule:

- First pass: if XML `BankValue > 0`, migrate that value into the character's default account as Kaezar currency. This covers characters who recently logged in and were converted to the flattened `Body.BankValue` model.
- Second pass: find old `ULUser.Finance` bank rows for characters who still do not have any new bank account rows. Migrate those old DB rows into default accounts.
- Do not add XML `BankValue` and old DB bank rows together unless manual review confirms they represent separate funds.
- All migration scripts must be idempotent. If the character already has a new banking account or migration transaction, the script should skip that character unless explicitly run in a repair mode.
- Record each migration as a `BankTransaction`.
- Leave old data untouched until the migrated totals have been verified.
- Leave binary backup files untouched as pre-migration recovery artifacts.

After migration is verified, new engine code should ignore legacy `Body.BankValue` on login and stop saving it on logout. Player XML should not be rewritten by the migration process.

Old branch balances may not map cleanly to currencies. If branch currency cannot be trusted, migrate as Kaezar crowns and log the source branch in the transaction memo.

## Compatibility

Short-term compatibility:

- `check balance` should continue to work in bank rooms.
- `check balance` should never return a blank line.
- `bankaccount` and `bankaccounts` should show the new `bank balance` output.
- Existing `deposit`, `withdraw`, and `exchange` verbs should route to the banking service when used in a bank.

Long-term compatibility:

- Keep old commands as aliases unless they become actively harmful.
- Update help files and bank room messaging to prefer `bank`.

## Legacy Recurring Payments

The current `EconomyDaemon` also owns legacy recurring payments loaded from the bank XML files. These payments are processed by `JanitorDaemon` during periodic cleanup.

This behavior should not be silently carried into the new banking system.

Before the banking overhaul goes live:

- Audit all `RecurringPayments` in `/xml/tables/economy/*.xml`.
- Remove stale or empty recurring-payment containers.
- Disable or remove any active legacy recurring payments unless they are explicitly approved.
- Include recurring payments in the migration report, even if the intended action is "do not migrate."

If recurring payments are needed later, they should be rebuilt as explicit scheduled ledger transactions through `BankingDaemon`, with:

- Character name.
- Source/purpose.
- Amount and currency.
- Frequency.
- Last processed timestamp.
- Staff-visible reason.
- Audit entries for every payment.

The first-pass banking overhaul should not implement recurring payments unless there is a known active need. Legacy XML recurring payments should be treated as cleanup/migration data, not as a supported banking feature.

## Out Of Scope For V1

The first banking implementation does not include:

- Organization bank accounts.
- Organization banking features or permissions.
- Shared accounts.
- Account permissions.
- Loans.
- Interest.
- Bank robbery, fraud, or lockbox mechanics.
- Promissory notes.
- Shop tender integration.
- Priced player trade.
- New recurring payment mechanics.
- Regional access restrictions beyond exchange rates and branch flavor.

These can be considered later once the base system is stable.

## Recommended V1 Implementation Steps

1. Add `bank balance` as a safe read-only command backed by current data.
2. Fix `check balance` to route reliably or produce a useful failure message.
3. Add the new `ULUser` banking tables using `character_id` as the authoritative owner key.
4. Build the central banking service.
5. Implement read-only account listing against the new tables.
6. Write and review a migration report.
7. Run migration into default accounts.
8. Switch deposits and withdrawals to the banking service.
9. Add multiple account commands.
10. Add multi-currency deposit, withdrawal, and exchange.
11. Update staff accounting to use the new banking service.
12. Deprecate direct use of `Body.BankValue`.
13. Update help files, bank room messaging, and staff documentation.

Start implementation on a dedicated Engine branch/worktree when development
begins. Until then, keep this as a planning proposal only.

## Post-V1 Implementation Candidates

1. Add bank-issued promissory notes as redeemable player-trade objects.
2. Add shop tender integration for promissory notes.
3. Add priced player trade and reconcile the `trade`/`exchange` command surface.
4. Revisit organization banking after the organization system is redesigned.

## Decisions So Far

- Decision: new banking tables should live under the `ULUser` schema.
- Decision: `BankAccount.character_id` is authoritative from the first implementation. Character names are display/audit snapshots, not ownership keys.
- Decision: every character has an implicit `Default` account, created lazily on first banking interaction.
- Decision: read-only banking commands may be used remotely, while all value-changing or account-changing transactions require a bank branch.
- Decision: account names are case-preserving but case-insensitive, limited to 32 characters, and restricted to letters, numbers, spaces, apostrophes, and hyphens.
- Decision: `Default` is protected and may not be renamed or closed.
- Decision: closing an account requires it to be empty and should not automatically move funds.
- Decision: `bank withdraw <amount>` defaults to the local branch currency, never the first available account currency.
- Decision: `deposit all` scans held money, carried inventory money, and money in open accessible containers. It skips closed/inaccessible containers, ground money, and promissory notes.
- Decision: value-changing commands should show a receipt-style summary of the affected account's new balance.
- Decision: the banking schema should use a transaction header plus signed transaction entries, with `BankAccountBalance` as the fast current-balance table.
- Decision: players should be able to review recent activity for their own bank accounts with `bank history`.
- Decision: `bank history` is read-only and may be used remotely, with a modest default and maximum entry count.
- Decision: organization banking is a future pass after organizations are redesigned.

## Additional Decisions

- Decision: exchange rate and bank fee should be separate mechanics.
- Decision: exchange quotes should show source amount, rate, gross target amount, fee, final target amount, and affected account.
- Decision: all exchanges should require confirmation before funds are moved.
- Decision: the first implementation may use static exchange rates. Dynamic rotating rates and money-market play are later features.
- Decision: player commands should be implemented first. Staff accounting should migrate to the same banking service afterward, once player behavior defines the service shape.
- Decision: promissory notes, shop note tender, and priced player trade are post-v1 features.
- Decision: promissory notes are generic bearer instruments, not named-payee checks.
- Decision: banks charge 0.1% to issue promissory notes, with a minimum fee of 1 base currency unit.
- Decision: promissory notes should be physical `PromissoryNote` objects, not `Money` objects.
- Decision: promissory note XML stores lookup/display fields only; the database remains authoritative.
- Decision: notes must be verified against the database before redemption, shop payment, or priced player trade payment.
- Decision: promissory notes should be protected from ordinary trash/destruction commands in the first note implementation.
- Decision: the first tender integration pass should not support mixed payments. A purchase or priced trade uses either one held `Money` object or one held `PromissoryNote`, not coins plus notes together.
- Decision: ambiguous tender should stop the purchase/trade before money is touched and ask whether the player wants to pay with coins or a note.
- Decision: shops and automated purchase systems should accept promissory notes as valid tender.
- Decision: shop change should be returned as another promissory note when the change is 100 base currency units or more, otherwise as coins.
- Decision: shop change notes preserve the original note's issuing bank and currency, record the original note as `parent_note_id`, and do not charge a second issuance fee.
- Decision: the existing `trade`/`exchange` offer system should support promissory notes and should be extended with explicit item-for-price syntax.
- Decision: legacy XML recurring payments should be audited and disabled/removed unless explicitly approved. New recurring payment mechanics are out of scope for v1.
