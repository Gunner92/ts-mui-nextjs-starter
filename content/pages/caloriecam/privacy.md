---
type: Page
title: Calorie Cam Privacy Policy
sections:
  - type: PrivacySection
    title: Calorie Cam Privacy Policy
    lastUpdated: December 24, 2026
    content: >
      This policy describes how BG Mobile Dev ("we", "us", or "our") handles
      information in **Calorie Cam & AI Food Tracker** for iPhone (bundle
      identifier `com.bgmobile.caloriecam`, the "App"). It is specific to
      Calorie Cam and, for this App, it replaces our
      [general privacy policy](/privacy-policy).


      ## The short version


      - There is **no account**. No sign-up, no login, no e-mail address, no
      password — none exists anywhere in the App.

      - We run **no user database**. No server of ours holds your meals,
      photos, body stats or goals. We keep only a technical record for each
      installation, described below.

      - Your photos live **on your iPhone**. Your logs, goals and body stats
      live on your iPhone and, if you use iCloud, in **your own private
      iCloud**.

      - Your meal photo is sent to a third-party AI vision model so it can read
      the food. It is **not stored on our servers**. The provider's own
      abuse-monitoring retention is described below — we do not hide it.

      - Data read from **Apple Health stays on your device**.

      - There is **no third-party analytics SDK, no advertising, no tracking**
      and no advertising identifier, so the App never shows an App Tracking
      Transparency prompt.

      - You can **export your meals and day totals** as a CSV and **delete
      everything**, yourself, from Settings.


      ## No account, no user database


      Calorie Cam has no registration of any kind. We never ask for your name,
      e-mail address, phone number, postal address or a password, and we have
      no way to associate the App's data with your identity. Because there is
      no account, there is also no server-side profile to breach, sell or hand
      over.


      ## What stays on your device


      The following is created on your iPhone. Everything except the photos and
      your Settings choices also syncs to your own private iCloud database when
      iCloud is available:


      - Meal logs: foods, calorie ranges, macros, health grades, timestamps and
      the time zone each meal was captured in

      - The meal photos you take

      - The body stats you type in during onboarding (sex, age, height,
      weight, activity level) and your goal settings

      - Your daily calorie budget, streaks and day totals — all computed on the
      device

      - Your Settings choices (these do not sync)

      - A count of your recent scans, used for the fair-use limit


      We do not receive a copy of any of it.


      ## What happens when you scan a meal


      When you scan a meal, the App sends one or two photo frames in a single
      request, together with your device's language and region setting and any
      description you type to help identify the food. It may send the same
      photos again to correct a reading. Our analysis proxy forwards the request
      to **OpenAI's** vision model to read what is on the plate. Specifically:


      - The request travels over a connection authenticated with Apple's **App
      Attest**. It carries **no name, no e-mail address and no account** — the
      only identifier involved is the attested app-instance token Apple's
      framework issues, which exists so that only genuine copies of the App can
      use the endpoint.

      - **We store no photos.** For each installation our proxy keeps an App
      Attest key identifier, its public key, a security counter, the dates it
      was registered and last used, and a monthly count of requests. We use
      these to block abuse and enforce limits. They contain no name, e-mail
      address, photo or body stats.

      - Under OpenAI's standard API terms the request **may be retained by
      OpenAI for up to 30 days for abuse monitoring, then deleted**. That
      retention is the provider's, not ours, and is governed by OpenAI's own
      API terms and [privacy policy](https://openai.com/policies/privacy-policy).
      We state it here rather than claiming an absolute we cannot guarantee.

      - Your health grade and your daily budget are **not** computed by the AI.
      They are computed on your device by a fixed formula, which is why the
      same reading always gets the same grade.


      Your original photos remain in the App's container on your iPhone. They
      are yours, they are included in "Delete everything", and they are never
      uploaded anywhere other than that transient analysis call.


      ## Apple Health


      Health access is optional and **off by default**. If you turn it on, the
      App reads `Active Energy`, only to add the calories you burn to your daily
      budget. The App does not write to Apple Health.


      Values read from Apple Health are used on your device for display and
      calculation only. They are **never sent to us and never copied into any
      record the App stores outside your device**. If you decline Health
      access, nothing breaks: the earned-calories feature simply does not
      appear, and the App does not nag you about it.


      ## iCloud and backups


      We operate no cloud storage of your content. Your meals, goals, body stats
      and scan count sync through **your own private iCloud database, under your
      Apple Account, which we cannot read**. Meal photos do not sync between
      devices. If you have iCloud Backup enabled in iOS Settings, your App data
      is included in your own Apple-managed device backup, which we cannot
      access.


      ## Notifications


      All notifications are **local** — scheduled on your device by the App.
      There are no remote push notifications, and we therefore hold no push
      token or notification history. The App sends at most one notification a
      day. If you start the free trial and allow notifications, one
      reminder is scheduled for 24 hours before it ends.
      You can revoke notification permission at any time in iOS Settings.


      ## Purchases and subscriptions


      Purchases are processed entirely by **Apple's App Store**. We never see
      or receive your payment card, billing address or Apple Account
      credentials. The App reads your entitlement locally from StoreKit on your
      device to decide whether your plan is active.


      Apple also sends us **App Store Server Notifications** about subscription
      events for this App — a purchase, a renewal, a cancellation, a refund.
      Those messages identify a transaction, not a person: they carry no name,
      no e-mail address and no postal address. The App does not use them to
      decide whether your plan is active.


      ## Analytics


      Calorie Cam contains **no third-party analytics or attribution SDK**. The
      App records a small set of product events (for example, that a paywall
      was shown) through an internal interface whose production destination in
      this version is the **device's own system log**. Those events do not leave
      your iPhone and we do not collect them. If that ever changes, we will
      update this policy and the App's privacy disclosures in the same release.


      There is no advertising in the App, we do not use the advertising
      identifier (IDFA), and we do not track you across apps or websites.


      ## Your rights and how to exercise them


      Everything is self-service, inside the App, under **Settings → Your
      data**:


      - **Export my data** — writes a CSV of every meal you have logged.

      - **Delete everything** — removes every meal, photo and goal from this
      iPhone and from your iCloud, behind a typed confirmation. If iCloud is not
      reachable, the iCloud part finishes later. A count of recent scans stays on the device for the fair-use limit and can
      sync to your own iCloud again.


      Deleting the App removes its local files. Data in your iCloud stays there
      until you use Delete everything first or remove it in iCloud settings, and
      a technical security key may remain in the iOS Keychain. **Deleting the
      App does not cancel a subscription.**


      Depending on where you live you may additionally have rights to access,
      correct, delete or port personal information, or to object to its
      processing. Because we hold no database of your meals or
      identity, the practical answer to
      almost every such request is the export and delete controls above; if you
      believe we hold something about you, write to us at the address below and
      we will respond.


      ## Age


      Calorie Cam is built for adults and is **not intended for anyone under
      18**. The App asks for your age during setup and stops there if you are
      under 18. We do not knowingly collect information from children, and
      because there is no account we have no children's records to hold. If you
      believe a minor has used the App on your device, use "Delete everything"
      in Settings.


      ## Security


      The design is the security measure: no account to compromise, no server
      of ours holding your logs, and analysis requests that are attested and
      carry no identity. Traffic between the App and our proxy is encrypted in
      transit, and the proxy pins the model and request limits server-side.


      ## Changes to this policy


      We may update this policy as the App changes. The "last updated" date at
      the top of this page always reflects the current version, and material
      changes will be reflected in the App's disclosures in the same release.


      ## Contact


      Questions about this policy, or about your data:


      **Email:** [burak.guner@outlook.com](mailto:burak.guner@outlook.com)


      **Support:** [bgmobiledev.com/support](/support)
---
