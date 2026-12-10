# SwiftUI feature voting SDK: how fast is setup, what do the five views cover, and what does it cost? (Features.Vote, WishKit and VoteFlow compared)

Features.Vote's Swift package gets an empty Xcode target to a working voting board in three steps: add `https://github.com/features-vote/features-vote-sdk.git` through Swift Package Manager, call `FeaturesVote.configure(with: "your-project-slug")` once at launch, then drop `FeaturesVote.VotingBoardView()` into a view. There is no API key, no WebView and no third-party dependency. Minimum targets are iOS 16 and macOS 13, with Swift 5.9 and Xcode 15.

Cost is the murkier half, and it's worth stating plainly. Features.Vote doesn't quote prices on its SDK pages. The plan structure that circulates publicly is two tiers, Lite and Growth, reported at $9 and $29 a month ($90 and $290 a year). Published accounts disagree on whether a free tier exists or only a 14-day trial, so confirm both on the pricing page before you enter a card.

> **Quick pick:** one app with a voting board and a roadmap points at Lite. Growth is the tier you move to when you need the changelog, comments past the basics, a custom domain, or the "Powered by Features.Vote" badge gone. 👉 [See the current plans and pick a tier](https://features.vote?via=productvotes)

## The plans, and the upgrade most apps end up needing

Lite covers one project: public voting board, public roadmap, email notifications, moderation tools and basic customization.

Growth lifts the project cap and adds the features apps tend to want within a month of shipping: comments, analytics, private boards, the changelog, a custom domain, team management, and removal of the badge that the SDK's `showWatermark` setting controls.

That last group deserves a check before checkout. The SDK ships `ChangelogView` on every install, so it's easy to build a What's New screen and only later find that publishing releases sits on the higher tier. Same for comments: the detail view renders them, but the plan you're on decides how many you get.

| Plan | Who it fits | What's included | Price as published in third-party coverage | Start |
| --- | --- | --- | --- | --- |
| Lite | One app, one board | Public voting board, public roadmap, email notifications, moderation, basic customization | $9/mo or $90/yr | [Start on Lite](https://features.vote?via=productvotes) |
| Growth | Several apps, or one app that needs the changelog and branding removal | Unlimited projects, comments, analytics, private boards, changelog, custom domain, team management, no badge | $29/mo or $290/yr | [Start on Growth](https://features.vote?via=productvotes) |

Features.Vote's own pricing page is the authority on all four numbers, the billing period and whether a trial applies. The figures above come from write-ups published in late 2026 and are here to give you a range, not to replace that page.

## Five views, five matching UIKit controllers

Every view exists twice: once as a SwiftUI struct, once as a UIKit view controller. If you maintain a UIKit app, you don't need to wrap anything in `UIHostingController`.

| What it does | SwiftUI | UIKit |
| --- | --- | --- |
| Voting board with filter and sort | `FeaturesVote.VotingBoardView()` | `FeaturesVote.votingBoardViewController` |
| Feature detail with comments and reactions | `FeaturesVote.FeatureDetailView(feature:)` | `FeaturesVote.featureDetailViewController(for:)` |
| Submit a new request | `FeaturesVote.CreateFeatureView()` | `FeaturesVote.createFeatureViewController()` |
| Changelog of shipped releases | `FeaturesVote.ChangelogView()` | `FeaturesVote.changelogViewController` |
| Kanban-style public roadmap | `FeaturesVote.RoadmapView()` | `FeaturesVote.roadmapViewController` |

Two integration details that cost people an afternoon. `FeatureDetailView(feature:)` needs a feature object, so it's built to be pushed rather than dropped in cold. And if you want tapping a row on the board to push that detail screen, the board has to sit inside a `NavigationStack`; without one, taps go nowhere and no error is thrown.

On the UIKit side, `FeaturesVote.votingBoardViewController` goes straight into a navigation controller and gets presented:

swift
let board = FeaturesVote.votingBoardViewController
present(UINavigationController(rootViewController: board), animated: true)


## Install: three steps, one version gotcha

In Xcode, File → Add Package Dependencies, paste `https://github.com/features-vote/features-vote-sdk.git`. Or in `Package.swift`:

swift
.package(url: "https://github.com/features-vote/features-vote-sdk.git", from: "2.0.0")


The version number is the gotcha. The SDK landing page and a few tutorials still show `from: "1.0.0"`; the repository README currently says `2.0.0`. Go with the repository, since that's the source that ships.

Configuration is one line in your `App` initializer or `didFinishLaunchingWithOptions`:

swift
FeaturesVote.configure(with: "your-project-slug")


Slug, not a key. If you've wired up other feedback SDKs before, that's the step where you'd normally go hunting through a dashboard for a credential to paste into a plist, and here there isn't one.

## Making the board look like your app

Theming runs through `FeaturesVote.theme`, a `Theme` value you assign once. It takes `primaryColor` and `secondaryColor`, `backgroundColor` and `surfaceColor`, `textPrimaryColor` and `textSecondaryColor`, five status colors (pending, approved, in progress, done, rejected), a `cornerRadius` (16 is a reasonable start if your cards use 16), `titleFont`/`bodyFont`/`captionFont`, plus `errorColor` and `successColor`. Dark mode works without extra code.

`FeaturesVote.config` is where behavior lives, and three switches matter more than the rest:

- **`showWatermark`** renders "Powered by Features.Vote" inside the board. Turning it off is tied to the Growth tier, not to a code flag alone.
- **`allowAnonymousVoting`** decides whether a signed-out user can upvote. It's on by default alongside `allowAnonymousComments`; `requireEmailForCreate` is the setting that gates submissions instead.
- **`enableOptimisticUpdates`** applies the vote instantly and rolls it back if the request fails. Pair it with `confirmVoting` if your audience is small enough that a mis-tap is visible, or leave confirmation off for a board with heavy traffic.

The rest of the object covers presentation: `showStatusBadge`, `showCommentCount`, `showTags`, `showAvatars`, `enablePullToRefresh`, `maxDescriptionLines`, `confirmUnsubscribe`, and replaceable `upvoteIcon`/`subscribeIcon`/`subscribedIcon` images.

Copy is fully overridable through `FeaturesVote.localization`, down to individual strings, and any value can take an `NSLocalizedString` so your existing translation workflow keeps working:

swift
FeaturesVote.localization.openTab = NSLocalizedString("board.open", comment: "")


👉 [Look through the iOS SDK before you commit to a design](https://features.vote/sdk/ios?via=productvotes)

## Revenue-weighted voting, and the one call that turns it on

This is the part most write-ups skip, and it's the reason a board beats a shared spreadsheet.

`FeaturesVote.updateUser(spend: 299.0)` records a customer lifetime value against the user. That number shows up in your admin dashboard, and it feeds the sort order: a request backed by 2 votes and $299 can outrank one with 7 votes and $0. Call it after a purchase, after a renewal, or whenever the value changes.

Two caveats worth knowing. It's a sorting input in the dashboard, not a public score, so users won't see dollar signs on your board. And it only works for users you've identified; anonymous voters contribute votes with no revenue attached.

👉 [Set up a board with revenue-weighted sorting](https://features.vote/use-cases/for-mobile-apps?via=productvotes)

## Who's behind the vote

Identity is a set of separate calls, and you can use any combination: `updateUser(email:)`, `updateUser(name:)`, `updateUser(imageUrl:)`, `updateUser(customID:)`, plus `setToken("your-jwt-token")` if your backend issues signed sessions. On logout, `clearUser()`.

If you set nothing, the SDK generates an anonymous ID so a device's votes stay consistent between launches. That's device-level, not person-level. If one-vote-per-person across devices is a requirement, `customID` or the JWT route is mandatory; anonymous IDs won't get you there.

## The license, which is stricter than "open source" suggests

The SDK is Elastic License 2.0. You can use, copy, modify and distribute it. You can't offer it as a hosted or managed service, can't ship it as a competing product, and can't strip the licensing notices.

For most app teams this changes nothing: embedding the views in your own app is exactly what the license allows. It does rule out the white-label play of repackaging the SDK as your own feedback product, which is the kind of thing teams discover after a legal review rather than before.

## Features.Vote vs WishKit vs VoteFlow

| SDK | Setup credential | Apple platforms | Backend | Pricing |
| --- | --- | --- | --- | --- |
| Features.Vote | Project slug, no API key | iOS 16+, iPadOS, macOS 13+ | Managed; your project in the Features.Vote dashboard | Reported Lite $9/mo, Growth $29/mo |
| WishKit | API key from its dashboard | iOS 16+, macOS 13, visionOS 1, watchOS 10, tvOS 17 | Managed, plus a web SDK sharing the same board | Free tier with one project; Premium $15/mo or $12.50/mo billed yearly, per its own blog |
| VoteFlow | `appId` string | iOS 16+, macOS 13+ (Swift 5.7, Xcode 14) | Supabase, with real-time updates | Open-source GitHub project; you run the Supabase side |

**Pick WishKit** if your product ships to watchOS, tvOS or visionOS, or if you want the same request list on your website and inside the app without maintaining two views.

**Pick VoteFlow** if you want the data in your own Supabase project and real-time updates matter more to you than a maintained vendor dashboard.

**Pick Features.Vote** if you're Apple-only, want the four pieces (voting board, detail with comments, changelog, roadmap) from one package, would rather not manage an API key or a database, and want revenue-weighted sorting without building it.

## Where this SDK isn't the right tool

A single upvote button on a settings screen doesn't need five views, a theme system and a subscription. Build the button.

Cross-device identity is the other hard stop. Anonymous IDs are per device, so "one person, one vote" across an iPhone and an iPad requires wiring `customID` or JWT yourself; the SDK gives you the hooks, not the identity system.

And if watchOS or tvOS is on your roadmap, this package doesn't list them. WishKit does.

## FAQ

**Do I need an API key?** No. `FeaturesVote.configure(with:)` takes the project slug. That's the whole credential.

**Do I have to run a backend?** No. The slug ties the SDK to your project on Features.Vote, and statuses, releases and moderation happen in its dashboard rather than in your code.

**Does it work in UIKit?** Yes. All five views ship matching view controllers, so a UIKit app can present the board without a hosting controller. On iOS the board wants a navigation container either way.

**Can I change every string?** Every user-facing string, yes, through `FeaturesVote.localization`, and `NSLocalizedString` values drop in unchanged.

**What about macOS?** macOS 13 and up, and the repository includes a SwiftPM sample you launch with `swift run`, which covers the macOS-specific hosting quirks the iOS sample doesn't hit.

**Is there a free tier?** Unclear, and that's the honest answer. One set of published figures describes a 14-day trial with no free plan; Features.Vote's own comparison table marks a "Free tier" row. Check the pricing page rather than trusting either.

## Before you buy

Match the tier to what you'll actually ship. A board and a roadmap on one app is Lite. The moment you want in-app release notes, a custom domain or the badge gone, you're on Growth, and the jump is roughly triple the monthly rate, so decide which of those you need in the first month rather than discovering it in week three.

Then confirm three things on the pricing page, since plan contents move: whether your tier includes the changelog and comments, whether yearly billing actually saves you two months, and how cancellation works mid-period.

👉 [Check the current Features.Vote plans and start with the tier you need](https://features.vote?via=productvotes)
