# Project Estimation (COSMIC)

TITLE: Development of an Android-based Crowdsourced PUV Proximity Alert and Regulatory Compliance Platform using Supabase and Node.js for Philippine Commuters
TEAM: <Team Name>

## Estimate

```
# Project Estimation (Target)
Lakbay

## Data List
Data Group
User Accounts
Transit Corridors
Transit Reports
Moderation Records
Proximity Alerts
Privacy Consents
Commuter Subscriptions
Organizations
Audit Logs
API Credentials
Google Identity Profiles
Payment Transactions
Contextual Corridor Ads

## Process List
Process,Functional Process,Layer,Trigger,User
Authenticate user,Authenticate session,Back-end,User initiates sign-in or session check,Contributor
Authenticate user: Authenticate with Google,Sign in with Google,Back-end,User confirms Google account selection,Contributor
Authenticate user: Authenticate with Google,Sign out account,Front-end (Android),User taps sign out,Contributor
Authenticate user: Browse as guest,View guest corridor summary,Front-end (Android),Guest opens corridor overview,Guest
Manage users and moderation,Administer accounts and moderation,Front-end (Web),Administrator opens user management panel,Administrator
Manage users and moderation: Manage accounts and roles,List user accounts,Front-end (Web),Administrator requests user list,Administrator
Manage users and moderation: Manage accounts and roles,Create user account,Back-end,Administrator submits new account,Administrator
Manage users and moderation: Manage accounts and roles,Update account role or status,Back-end,Administrator updates role or deactivates account,Administrator
Manage users and moderation: Moderate flagged reports,List flagged reports,Front-end (Web),Moderator opens moderation queue,Moderator
Manage users and moderation: Moderate flagged reports,Record community guideline hit,Back-end,Moderator submits moderation decision,Moderator
Submit transit reports,Process transit report submission,Back-end,Contributor submits a transit report,Contributor
Submit transit reports: Submit PUV sighting,Create PUV sighting report,Front-end (Android),Contributor submits PUV sighting form,Contributor
Submit transit reports: Report corridor disruption,Create corridor disruption report,Front-end (Android),Contributor submits disruption report form,Contributor
Submit transit reports: Generalize contributor location,Snap and aggregate report location,Back-end,System receives raw contributor report coordinates,Contributor
Discover corridor status,Retrieve corridor status and alert state,Front-end (Android),User opens a transit corridor view,Contributor
Discover corridor status: View live proximity feed,Fetch live proximity feed,Back-end,User selects a corridor feed,Contributor
Discover corridor status: Configure proximity alerts,Save proximity alert preference,Back-end,Contributor configures route alert settings,Contributor
Discover corridor status: Configure proximity alerts,Dispatch proximity or disruption alert,Back-end,Published report matches active alert rule,Notification Service
Manage privacy consent,Inspect privacy settings,Front-end (Android),Contributor opens privacy settings screen,Contributor
Manage privacy consent: Update consent choices,Save consent choice update,Back-end,Contributor grants or withdraws consent,Contributor
Manage privacy consent: Request data erasure,View retention policies,Front-end (Android),Contributor opens data retention policy view,Contributor
Manage privacy consent: Request data erasure,Submit personal data erasure request,Back-end,Contributor confirms account deletion and anonymization,Contributor
Manage commuter subscription,View subscription status,Front-end (Android),Contributor opens subscription options screen,Contributor
Manage commuter subscription: Process subscription checkout,Subscribe or renew commuter plan,Back-end,Contributor submits commuter subscription payment,Contributor
Manage commuter subscription: Process subscription checkout,Cancel commuter subscription,Back-end,Contributor requests subscription cancellation,Contributor
Manage commuter subscription: Access subscriber utilities,Load offline corridor schedules and alerts,Front-end (Android),Subscriber opens offline schedules or multi-route alerts,Contributor
Display corridor advertisements,Evaluate ad eligibility for corridor,Front-end (Android),Free-tier user opens corridor screen,Guest
Display corridor advertisements: Render contextual corridor ads,Fetch and render contextual banner,Front-end (Android),App requests corridor-matched ad banner,Ad Network
Access compliance web portal,Load compliance portal workspace,Front-end (Web),Institutional subscriber opens compliance web portal,Institutional Subscriber
Access compliance web portal: View compliance and LPTRP dashboard,Query aggregated corridor density and service gaps,Back-end,Institutional subscriber filters dashboard analytics,Institutional Subscriber
Access compliance web portal: View compliance and LPTRP dashboard,View compliance audit logs,Front-end (Web),Institutional subscriber opens audit log tab,Institutional Subscriber
Access compliance web portal: Onboard transit organizations,Onboard organization and billing,Back-end,Administrator submits organization onboarding form,Administrator
Access compliance web portal: Onboard transit organizations,Configure monitored corridors,Back-end,Administrator assigns monitored corridors to organization,Administrator
Query corridor density API,Serve aggregated corridor density feed,Back-end,API client sends corridor density request,Institutional Subscriber
Query corridor density API: Manage API keys and queries,Generate scoped API key,Back-end,Institutional subscriber requests new API key,Institutional Subscriber
Query corridor density API: Manage API keys and queries,Revoke API key,Back-end,Institutional subscriber revokes active API key,Institutional Subscriber
Query corridor density API: Manage API keys and queries,Execute rate-limited density query,Back-end,Institutional subscriber queries corridor density endpoint,Institutional Subscriber

## Movement List
Process,Functional Process,Movement,Data Group
Authenticate user,Authenticate session,Entry,Google Identity Profiles
Authenticate user,Authenticate session,Read,User Accounts
Authenticate user,Authenticate session,Write,User Accounts
Authenticate user,Authenticate session,Exit,User Accounts
Authenticate user: Authenticate with Google,Sign in with Google,Entry,Google Identity Profiles
Authenticate user: Authenticate with Google,Sign in with Google,Read,User Accounts
Authenticate user: Authenticate with Google,Sign in with Google,Write,User Accounts
Authenticate user: Authenticate with Google,Sign in with Google,Exit,User Accounts
Authenticate user: Authenticate with Google,Sign out account,Entry,User Accounts
Authenticate user: Authenticate with Google,Sign out account,Write,User Accounts
Authenticate user: Authenticate with Google,Sign out account,Exit,User Accounts
Authenticate user: Browse as guest,View guest corridor summary,Entry,Transit Corridors
Authenticate user: Browse as guest,View guest corridor summary,Read,Transit Corridors
Authenticate user: Browse as guest,View guest corridor summary,Read,Transit Reports
Authenticate user: Browse as guest,View guest corridor summary,Exit,Transit Reports
Manage users and moderation,Administer accounts and moderation,Entry,User Accounts
Manage users and moderation,Administer accounts and moderation,Read,User Accounts
Manage users and moderation,Administer accounts and moderation,Read,Moderation Records
Manage users and moderation,Administer accounts and moderation,Write,User Accounts
Manage users and moderation,Administer accounts and moderation,Write,Audit Logs
Manage users and moderation,Administer accounts and moderation,Exit,User Accounts
Manage users and moderation: Manage accounts and roles,List user accounts,Entry,User Accounts
Manage users and moderation: Manage accounts and roles,List user accounts,Read,User Accounts
Manage users and moderation: Manage accounts and roles,List user accounts,Exit,User Accounts
Manage users and moderation: Manage accounts and roles,Create user account,Entry,User Accounts
Manage users and moderation: Manage accounts and roles,Create user account,Write,User Accounts
Manage users and moderation: Manage accounts and roles,Create user account,Write,Audit Logs
Manage users and moderation: Manage accounts and roles,Create user account,Exit,User Accounts
Manage users and moderation: Manage accounts and roles,Update account role or status,Entry,User Accounts
Manage users and moderation: Manage accounts and roles,Update account role or status,Read,User Accounts
Manage users and moderation: Manage accounts and roles,Update account role or status,Write,User Accounts
Manage users and moderation: Manage accounts and roles,Update account role or status,Write,Audit Logs
Manage users and moderation: Manage accounts and roles,Update account role or status,Exit,User Accounts
Manage users and moderation: Moderate flagged reports,List flagged reports,Entry,Moderation Records
Manage users and moderation: Moderate flagged reports,List flagged reports,Read,Moderation Records
Manage users and moderation: Moderate flagged reports,List flagged reports,Read,Transit Reports
Manage users and moderation: Moderate flagged reports,List flagged reports,Exit,Moderation Records
Manage users and moderation: Moderate flagged reports,Record community guideline hit,Entry,Moderation Records
Manage users and moderation: Moderate flagged reports,Record community guideline hit,Read,Transit Reports
Manage users and moderation: Moderate flagged reports,Record community guideline hit,Write,Moderation Records
Manage users and moderation: Moderate flagged reports,Record community guideline hit,Write,Audit Logs
Manage users and moderation: Moderate flagged reports,Record community guideline hit,Exit,Moderation Records
Submit transit reports,Process transit report submission,Entry,Transit Reports
Submit transit reports,Process transit report submission,Read,Privacy Consents
Submit transit reports,Process transit report submission,Read,Transit Corridors
Submit transit reports,Process transit report submission,Write,Transit Reports
Submit transit reports,Process transit report submission,Exit,Transit Reports
Submit transit reports: Submit PUV sighting,Create PUV sighting report,Entry,Transit Reports
Submit transit reports: Submit PUV sighting,Create PUV sighting report,Read,Privacy Consents
Submit transit reports: Submit PUV sighting,Create PUV sighting report,Read,Transit Corridors
Submit transit reports: Submit PUV sighting,Create PUV sighting report,Write,Transit Reports
Submit transit reports: Submit PUV sighting,Create PUV sighting report,Exit,Transit Reports
Submit transit reports: Report corridor disruption,Create corridor disruption report,Entry,Transit Reports
Submit transit reports: Report corridor disruption,Create corridor disruption report,Read,Privacy Consents
Submit transit reports: Report corridor disruption,Create corridor disruption report,Read,Transit Corridors
Submit transit reports: Report corridor disruption,Create corridor disruption report,Write,Transit Reports
Submit transit reports: Report corridor disruption,Create corridor disruption report,Exit,Transit Reports
Submit transit reports: Generalize contributor location,Snap and aggregate report location,Entry,Transit Reports
Submit transit reports: Generalize contributor location,Snap and aggregate report location,Read,Transit Corridors
Submit transit reports: Generalize contributor location,Snap and aggregate report location,Write,Transit Reports
Submit transit reports: Generalize contributor location,Snap and aggregate report location,Exit,Transit Reports
Discover corridor status,Retrieve corridor status and alert state,Entry,Transit Corridors
Discover corridor status,Retrieve corridor status and alert state,Read,Transit Corridors
Discover corridor status,Retrieve corridor status and alert state,Read,Transit Reports
Discover corridor status,Retrieve corridor status and alert state,Read,Proximity Alerts
Discover corridor status,Retrieve corridor status and alert state,Exit,Transit Reports
Discover corridor status: View live proximity feed,Fetch live proximity feed,Entry,Transit Corridors
Discover corridor status: View live proximity feed,Fetch live proximity feed,Read,Transit Corridors
Discover corridor status: View live proximity feed,Fetch live proximity feed,Read,Transit Reports
Discover corridor status: View live proximity feed,Fetch live proximity feed,Exit,Transit Reports
Discover corridor status: Configure proximity alerts,Save proximity alert preference,Entry,Proximity Alerts
Discover corridor status: Configure proximity alerts,Save proximity alert preference,Read,Transit Corridors
Discover corridor status: Configure proximity alerts,Save proximity alert preference,Read,Commuter Subscriptions
Discover corridor status: Configure proximity alerts,Save proximity alert preference,Write,Proximity Alerts
Discover corridor status: Configure proximity alerts,Save proximity alert preference,Exit,Proximity Alerts
Discover corridor status: Configure proximity alerts,Dispatch proximity or disruption alert,Entry,Transit Reports
Discover corridor status: Configure proximity alerts,Dispatch proximity or disruption alert,Read,Proximity Alerts
Discover corridor status: Configure proximity alerts,Dispatch proximity or disruption alert,Read,Transit Corridors
Discover corridor status: Configure proximity alerts,Dispatch proximity or disruption alert,Exit,Proximity Alerts
Manage privacy consent,Inspect privacy settings,Entry,Privacy Consents
Manage privacy consent,Inspect privacy settings,Read,Privacy Consents
Manage privacy consent,Inspect privacy settings,Exit,Privacy Consents
Manage privacy consent: Update consent choices,Save consent choice update,Entry,Privacy Consents
Manage privacy consent: Update consent choices,Save consent choice update,Read,Privacy Consents
Manage privacy consent: Update consent choices,Save consent choice update,Write,Privacy Consents
Manage privacy consent: Update consent choices,Save consent choice update,Write,Audit Logs
Manage privacy consent: Update consent choices,Save consent choice update,Exit,Privacy Consents
Manage privacy consent: Request data erasure,View retention policies,Entry,Privacy Consents
Manage privacy consent: Request data erasure,View retention policies,Read,Privacy Consents
Manage privacy consent: Request data erasure,View retention policies,Exit,Privacy Consents
Manage privacy consent: Request data erasure,Submit personal data erasure request,Entry,Privacy Consents
Manage privacy consent: Request data erasure,Submit personal data erasure request,Write,Privacy Consents
Manage privacy consent: Request data erasure,Submit personal data erasure request,Write,User Accounts
Manage privacy consent: Request data erasure,Submit personal data erasure request,Write,Proximity Alerts
Manage privacy consent: Request data erasure,Submit personal data erasure request,Write,Audit Logs
Manage privacy consent: Request data erasure,Submit personal data erasure request,Exit,Privacy Consents
Manage commuter subscription,View subscription status,Entry,Commuter Subscriptions
Manage commuter subscription,View subscription status,Read,Commuter Subscriptions
Manage commuter subscription,View subscription status,Exit,Commuter Subscriptions
Manage commuter subscription: Process subscription checkout,Subscribe or renew commuter plan,Entry,Commuter Subscriptions
Manage commuter subscription: Process subscription checkout,Subscribe or renew commuter plan,Entry,Payment Transactions
Manage commuter subscription: Process subscription checkout,Subscribe or renew commuter plan,Read,Commuter Subscriptions
Manage commuter subscription: Process subscription checkout,Subscribe or renew commuter plan,Write,Commuter Subscriptions
Manage commuter subscription: Process subscription checkout,Subscribe or renew commuter plan,Exit,Commuter Subscriptions
Manage commuter subscription: Process subscription checkout,Cancel commuter subscription,Entry,Commuter Subscriptions
Manage commuter subscription: Process subscription checkout,Cancel commuter subscription,Read,Commuter Subscriptions
Manage commuter subscription: Process subscription checkout,Cancel commuter subscription,Write,Commuter Subscriptions
Manage commuter subscription: Process subscription checkout,Cancel commuter subscription,Exit,Commuter Subscriptions
Manage commuter subscription: Access subscriber utilities,Load offline corridor schedules and alerts,Entry,Commuter Subscriptions
Manage commuter subscription: Access subscriber utilities,Load offline corridor schedules and alerts,Read,Commuter Subscriptions
Manage commuter subscription: Access subscriber utilities,Load offline corridor schedules and alerts,Read,Transit Corridors
Manage commuter subscription: Access subscriber utilities,Load offline corridor schedules and alerts,Read,Proximity Alerts
Manage commuter subscription: Access subscriber utilities,Load offline corridor schedules and alerts,Exit,Transit Corridors
Manage commuter subscription: Access subscriber utilities,Load offline corridor schedules and alerts,Exit,Proximity Alerts
Display corridor advertisements,Evaluate ad eligibility for corridor,Entry,Transit Corridors
Display corridor advertisements,Evaluate ad eligibility for corridor,Read,Commuter Subscriptions
Display corridor advertisements,Evaluate ad eligibility for corridor,Read,Contextual Corridor Ads
Display corridor advertisements,Evaluate ad eligibility for corridor,Exit,Contextual Corridor Ads
Display corridor advertisements: Render contextual corridor ads,Fetch and render contextual banner,Entry,Contextual Corridor Ads
Display corridor advertisements: Render contextual corridor ads,Fetch and render contextual banner,Read,Transit Corridors
Display corridor advertisements: Render contextual corridor ads,Fetch and render contextual banner,Read,Commuter Subscriptions
Display corridor advertisements: Render contextual corridor ads,Fetch and render contextual banner,Exit,Contextual Corridor Ads
Access compliance web portal,Load compliance portal workspace,Entry,Organizations
Access compliance web portal,Load compliance portal workspace,Read,Organizations
Access compliance web portal,Load compliance portal workspace,Read,Transit Corridors
Access compliance web portal,Load compliance portal workspace,Read,Audit Logs
Access compliance web portal,Load compliance portal workspace,Exit,Organizations
Access compliance web portal: View compliance and LPTRP dashboard,Query aggregated corridor density and service gaps,Entry,Transit Corridors
Access compliance web portal: View compliance and LPTRP dashboard,Query aggregated corridor density and service gaps,Read,Organizations
Access compliance web portal: View compliance and LPTRP dashboard,Query aggregated corridor density and service gaps,Read,Transit Corridors
Access compliance web portal: View compliance and LPTRP dashboard,Query aggregated corridor density and service gaps,Read,Transit Reports
Access compliance web portal: View compliance and LPTRP dashboard,Query aggregated corridor density and service gaps,Exit,Transit Reports
Access compliance web portal: View compliance and LPTRP dashboard,View compliance audit logs,Entry,Audit Logs
Access compliance web portal: View compliance and LPTRP dashboard,View compliance audit logs,Read,Organizations
Access compliance web portal: View compliance and LPTRP dashboard,View compliance audit logs,Read,Audit Logs
Access compliance web portal: View compliance and LPTRP dashboard,View compliance audit logs,Exit,Audit Logs
Access compliance web portal: Onboard transit organizations,Onboard organization and billing,Entry,Organizations
Access compliance web portal: Onboard transit organizations,Onboard organization and billing,Entry,Payment Transactions
Access compliance web portal: Onboard transit organizations,Onboard organization and billing,Write,Organizations
Access compliance web portal: Onboard transit organizations,Onboard organization and billing,Write,Audit Logs
Access compliance web portal: Onboard transit organizations,Onboard organization and billing,Exit,Organizations
Access compliance web portal: Onboard transit organizations,Configure monitored corridors,Entry,Transit Corridors
Access compliance web portal: Onboard transit organizations,Configure monitored corridors,Read,Organizations
Access compliance web portal: Onboard transit organizations,Configure monitored corridors,Write,Transit Corridors
Access compliance web portal: Onboard transit organizations,Configure monitored corridors,Write,Audit Logs
Access compliance web portal: Onboard transit organizations,Configure monitored corridors,Exit,Transit Corridors
Query corridor density API,Serve aggregated corridor density feed,Entry,API Credentials
Query corridor density API,Serve aggregated corridor density feed,Read,API Credentials
Query corridor density API,Serve aggregated corridor density feed,Read,Organizations
Query corridor density API,Serve aggregated corridor density feed,Read,Transit Corridors
Query corridor density API,Serve aggregated corridor density feed,Read,Transit Reports
Query corridor density API,Serve aggregated corridor density feed,Write,API Credentials
Query corridor density API,Serve aggregated corridor density feed,Exit,Transit Reports
Query corridor density API: Manage API keys and queries,Generate scoped API key,Entry,API Credentials
Query corridor density API: Manage API keys and queries,Generate scoped API key,Read,Organizations
Query corridor density API: Manage API keys and queries,Generate scoped API key,Write,API Credentials
Query corridor density API: Manage API keys and queries,Generate scoped API key,Write,Audit Logs
Query corridor density API: Manage API keys and queries,Generate scoped API key,Exit,API Credentials
Query corridor density API: Manage API keys and queries,Revoke API key,Entry,API Credentials
Query corridor density API: Manage API keys and queries,Revoke API key,Read,API Credentials
Query corridor density API: Manage API keys and queries,Revoke API key,Write,API Credentials
Query corridor density API: Manage API keys and queries,Revoke API key,Write,Audit Logs
Query corridor density API: Manage API keys and queries,Revoke API key,Exit,API Credentials
Query corridor density API: Manage API keys and queries,Execute rate-limited density query,Entry,Transit Corridors
Query corridor density API: Manage API keys and queries,Execute rate-limited density query,Read,API Credentials
Query corridor density API: Manage API keys and queries,Execute rate-limited density query,Read,Transit Corridors
Query corridor density API: Manage API keys and queries,Execute rate-limited density query,Read,Transit Reports
Query corridor density API: Manage API keys and queries,Execute rate-limited density query,Write,API Credentials
Query corridor density API: Manage API keys and queries,Execute rate-limited density query,Exit,Transit Reports
```
