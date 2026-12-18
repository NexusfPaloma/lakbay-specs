# Business Requirements

TITLE: Development of an Android-based Crowdsourced PUV Proximity Alert and Regulatory Compliance Platform using Supabase and Node.js for Philippine Commuters
TEAM: <Team Name>

## Requirements

```
# Requirements Determination

## User Requirements
1. The users can sign up, sign in, and sign out securely using Google Sign-In or registered accounts while guests can view limited public transit information.
2. Administrators will be able to manage user accounts, assign role levels, and enforce community guideline actions.
3. The users can submit anonymized public utility vehicle proximity sightings, terminal crowding updates, and corridor flood or safety disruptions.
3.1. The app will protect contributor location privacy by generalizing coordinates into spatial grids, removing per-user trails, and enforcing aggregation thresholds before publishing.
4. The users can discover live crowdsourced public utility vehicle proximity updates, route status, and corridor disruption alerts for their daily commute.
4.1. The app will notify users when tracked public utility vehicles approach selected stops or when corridor disruptions occur.
5. The users can grant, review, and withdraw explicit data privacy consent and request personal data deletion at any time.
6. The users can subscribe to a commuter premium plan for ad-free browsing, custom multi-route alerts, and offline corridor schedules.
7. The app will display contextual, non-personalized local corridor advertisements on the free commuter tier without tracking individual user profiles.
8. Institutional users will be able to access the regulatory compliance web portal for anonymized route-density analytics, audit logs, and local public transport route planning.
8.1. Administrators will be able to onboard transport organizations, configure monitored route corridors, and manage institutional setup fees and subscriptions.
9. Institutional users will be able to query anonymized, spatially aggregated corridor density feeds through an authenticated developer API.
---
-1. The app will provide a simplified, inclusive interface accessible to commuters with varying levels of digital literacy.
-2. The app will operate reliably over intermittent or low-bandwidth mobile connections with local caching and background synchronization.
-3. The system will maintain responsive lookup performance and apply rate limiting on telemetry ingestion.
-4. The app will present privacy settings and consent controls clearly without manipulative dark patterns.
-5. The system will maintain immutable security access logs, privacy impact assessment records, and automated retention-expiry purging.
-6. The app will support localized Philippine regional languages alongside English and Filipino.
-7. The app will avoid monetary, credit, or convertible contribution rewards so community participation remains intrinsically motivated.
-8. The web portal will render interactive real-time spatial heatmaps of commuter density across metropolitan corridors.
-9. The web portal will automate regulatory violation and sanction dispatch directly to transport enforcement agencies.
-10. The mobile app will support biometric sign-in and automated natural-language filtering of free-text commuter incident reports.

## Functional Requirements
1. Google Sign-In Authentication: The system shall allow the users to sign up, sign in, and sign out securely using Google Sign-In integration.
1. Guest Limited Access: The system shall allow the users to browse limited public transit corridor status without creating an account.
2. Role and Account Management: The system shall allow the users to create, edit, deactivate, and assign System Administrator, Administrator, Moderator, and Contributor roles when authorized as administrators.
2. Community Guideline Moderation: The system shall allow the users to review flagged commuter reports and record community-guideline hits without exposing visible reputation scores when authorized as moderators.
3. Crowdsourced PUV Sighting Submission: The system shall allow the users to submit time-limited public utility vehicle proximity sightings along active transit corridors.
3. Flood and Safety Disruption Reporting: The system shall allow the users to submit structured corridor flooding, route detour, and terminal safety incident reports.
3.1. Privacy-Preserving Location Aggregation: The system shall allow the users to contribute location reports that the system automatically snaps to spatial grids, strips of personal identifiers, and suppresses below minimum aggregation thresholds.
4. Live Corridor Proximity Feed: The system shall allow the users to view active crowdsourced public utility vehicle proximity and corridor disruption status.
4.1. Proximity and Disruption Alerts: The system shall allow the users to configure route-specific notifications for approaching public utility vehicles and active flood or safety alerts.
5. Granular Privacy Consent Management: The system shall allow the users to grant, inspect, and withdraw freely given, specific consent for location processing and optional services with equal ease.
5. Data Retention and Erasure Controls: The system shall allow the users to view active retention policies and request account deletion and personal data anonymization under Philippine data privacy rules.
6. Commuter Subscription Checkout: The system shall allow the users to subscribe to, renew, and cancel the commuter premium plan using supported digital payment channels.
6. Subscriber Utility Features: The system shall allow the users to access ad-free screens, multi-route custom alerts, and saved offline corridor schedules while holding an active commuter subscription.
7. Contextual Corridor Ad Display: The system shall allow the users to view non-tracked, corridor-relevant local advertisements on the free tier while suppressing ads for paying subscribers.
8. Regulatory Compliance and LPTRP Dashboard: The system shall allow the users to inspect aggregated corridor density, transit service gaps, and compliance audit logs on the web portal when authorized as institutional administrators.
8.1. Organization Onboarding and Billing: The system shall allow the users to onboard transport cooperatives and local government units, configure monitored corridors, and manage setup fees and recurring institutional subscriptions when authorized as administrators.
9. Aggregated Transit Data API: The system shall allow the users to manage API credentials and query rate-limited, spatially aggregated corridor density endpoints containing no personally identifiable information when authorized as API subscribers.
```
