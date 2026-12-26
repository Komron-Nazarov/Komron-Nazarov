<p align="center">
  <img src="assets/banner.svg" alt="Komron Nazarov · iOS Developer · Fintech" width="100%">
</p>

I'm an iOS developer at a fintech company in Dushanbe, in IT since 2023. I build native apps with Swift, SwiftUI and UIKit, and I focus on what happens between tapping **Confirm** and seeing a receipt, especially when the network drops.

Second layer: Go and PostgreSQL backends for my own apps, Telegram bots and workflow tools. Everything below is open, with tests you can run.

## Projects

**[KNFinance](https://github.com/Komron-Nazarov/KNFinance)** · iOS finance demo  
A transfer is saved before it is sent. If the response is lost, the app retries the same request after a restart, and the Go service makes sure the money moves only once. Fictional accounts, no real payments.  
`Swift` `SwiftUI` `Go` `PostgreSQL` · [recovery test](https://github.com/Komron-Nazarov/KNFinance/blob/main/KNFinanceTests/RecoveryTests.swift) · [server test](https://github.com/Komron-Nazarov/KNFinance/blob/main/backend/main_test.go)

**[Tg-Cargo-Bot](https://github.com/Komron-Nazarov/Tg-Cargo-Bot)** · Telegram workflow for a cargo service  
Client IDs, warehouse intake, consolidation, shipments and handover with payment records, built on transactions so a repeated tap doesn't create a second handover.  
`Python` `aiogram` `PostgreSQL` · [handover tests](https://github.com/Komron-Nazarov/Tg-Cargo-Bot/blob/master/tests/test_completion.py)

**[ProcessCanvas](https://github.com/Komron-Nazarov/ProcessCanvas)** · Approval workflows  
A visual editor where a team draws a process, runs it step by step and keeps version history.  
`Next.js` `TypeScript` `Go` · [live demo](https://processcanvas.vercel.app)

## Stack

**iOS:** Swift · SwiftUI · UIKit · Swift Concurrency · Keychain · XCTest / Swift Testing  
**Backend:** Go · PostgreSQL · REST · Docker  
**Also:** Python · TypeScript · Next.js · GitHub Actions

## Now

Taking KNFinance from unit tests to a full failure test: the server commits a transfer, the response is lost, the app restarts and still shows one receipt. Learning Swift Concurrency and system design along the way.

## Contact

[Telegram](https://t.me/KomronNazarov) · [Instagram](https://instagram.com/komronnazarov_) · [LinkedIn](https://linkedin.com/in/komron-nazarov-0aa193361)
