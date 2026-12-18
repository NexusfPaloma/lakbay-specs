# Use Case Model

TITLE: Development of an Android-based Crowdsourced PUV Proximity Alert and Regulatory Compliance Platform using Supabase and Node.js for Philippine Commuters
TEAM: <Team Name>

## Diagram

```
# Use case diagram

## Use cases
A. Authenticate user: Sign up, sign in, sign out, or browse as guest
    a. Authenticate with Google
    b. Browse as guest
B. Manage users and moderation: Administer accounts, roles, and community guidelines
    c. Manage accounts and roles
    d. Moderate flagged reports
C. Submit transit reports: Post anonymized PUV sightings and corridor disruptions
    e. Submit PUV sighting
    f. Report corridor disruption
    g. Generalize contributor location
D. Discover corridor status: View live PUV proximity and configure commuter alerts
    h. View live proximity feed
    i. Configure proximity alerts
E. Manage privacy consent: Grant or withdraw consent and request data erasure
    j. Update consent choices
    k. Request data erasure
F. Manage commuter subscription: Subscribe, renew, or cancel the premium commuter plan
    l. Process subscription checkout
    m. Access subscriber utilities
G. Display corridor advertisements: Show non-tracked corridor ads on the free tier
    n. Render contextual corridor ads
H. Access compliance web portal: Inspect anonymized analytics and onboard organizations
    o. View compliance and LPTRP dashboard
    p. Onboard transit organizations
I. Query corridor density API: Fetch anonymized aggregated corridor density feeds
    q. Manage API keys and queries

## Actors
1. Guest
2. Contributor
3. Institutional Subscriber
4. Moderator
5. Administrator
6. System Administrator
7. Google Sign-In Service
8. Payment Gateway
9. Notification Service
10. Ad Network

## Generalizations

## Communications
1 -> {A, D, G}
2 -> {A, C, D, E, F, G}
3 -> {A, H, I}
A <- 7
B <- {4, 5, 6}
D <- 9
E <- 5
F <- 8
G <- 10
H <- {5, 6, 8}
I <- 6

## Relationships
a <- A
b <- A
B -> c
d <- B
C -> g
e <- C
f <- C
D -> h
i <- D
E -> j
k <- E
F -> {l, m}
G -> n
H -> o
p <- H
I -> q

## Specifications
A:
- pre-condition: The user opens the mobile app or web portal.
- post-condition: The user has an active authenticated session or limited guest access.
- exception: If authentication fails, then show an authentication error on the sign-in screen.
B:
- pre-condition: The administrator or moderator is signed in with an authorized administrative role.
- post-condition: The user account roles or moderation actions are saved in the audit log.
- exception: If the actor lacks permission for the target role, then show an access denied message on the administration dashboard.
C:
- pre-condition: The contributor is signed in and has granted active location consent.
- post-condition: The system stores a spatially generalized report without personal identifiers and publishes it once the aggregation threshold is met.
- exception: If the location cannot be generalized or fails validation, then show a submission error on the report screen.
D:
- pre-condition: The user has opened the corridor view on the mobile app.
- post-condition: The user sees active anonymized proximity updates and receives alerts for configured routes.
- exception: If no corridor reports meet the aggregation threshold, then show an unavailable data notice on the corridor screen.
E:
- pre-condition: The contributor is signed in to an active account.
- post-condition: The updated consent settings or personal data erasure request take effect immediately.
- exception: If the consent update fails to save, then show a retry notice on the privacy settings screen.
F:
- pre-condition: The contributor is signed in and views the subscription options.
- post-condition: The subscription status updates and subscriber utilities unlock or revert accordingly.
- exception: If the payment gateway declines the transaction, then show a payment failure message on the checkout screen.
G:
- pre-condition: The guest or free-tier contributor opens a corridor screen.
- post-condition: The app displays a non-tracked contextual corridor advertisement without storing personal profiles.
- exception: If the ad network does not return an advertisement, then show the corridor screen without an ad banner on the app view.
H:
- pre-condition: The institutional subscriber or administrator is signed in to the regulatory web portal.
- post-condition: The dashboard displays anonymized corridor analytics and audit records or saves organization onboarding changes.
- exception: If the organization subscription is inactive, then show a subscription renewal notice on the web portal.
I:
- pre-condition: The institutional subscriber holds an active API subscription and valid API key.
- post-condition: The API returns a rate-limited, spatially aggregated corridor density payload without personal identifiers.
- exception: If the API key is invalid or the rate limit is exceeded, then show an error response on the API client.

## Basic flow
A:
1. The user opens the sign-in screen. -> The system displays Google Sign-In and guest access options.
2. The user selects Google Sign-In. -> The Google Sign-In Service prompts the user to select an account.
3. The user confirms the account. -> {"The system verifies the token and resolves the assigned role.", "The home screen loads."}
B:
1. The administrator opens the user management panel. -> The system lists accounts, roles, and flagged reports.
2. The administrator updates a role or records a community-guideline hit. -> {"The system saves the change.", "The system writes an immutable audit log entry."}
C:
1. The contributor opens the report form and chooses a PUV sighting or disruption type. -> The app requests the current location and route details.
2. The contributor submits the report. -> {"The system snaps the coordinates to a spatial grid and strips personal identifiers.", "The system publishes the update once the aggregation threshold is met."}
D:
1. The user selects a transit corridor. -> The system retrieves active anonymized proximity and disruption summaries.
2. The user enables alerts for a route. -> {"The system saves the alert preference.", "The Notification Service sends alerts when matching vehicles approach or disruptions occur."}
E:
1. The contributor opens the privacy settings screen. -> The system displays current consent choices and data retention notices.
2. The contributor withdraws consent or requests account erasure. -> {"The system stops optional processing or anonymizes personal account data.", "The system confirms the privacy change."}
F:
1. The contributor selects the commuter premium plan. -> The app opens checkout through the Payment Gateway.
2. The contributor completes payment. -> {"The Payment Gateway confirms settlement.", "The system activates the subscription and unlocks ad-free, multi-route alert, and offline schedule features."}
G:
1. The user opens a corridor feed on the free tier. -> The system checks subscription status and requests a corridor-matched ad from the Ad Network.
2. The Ad Network returns a contextual banner. -> The app renders the advertisement without personal tracking.
H:
1. The institutional subscriber opens the regulatory web portal. -> The system loads anonymized corridor density metrics, LPTRP service gaps, and audit logs.
2. The administrator onboards a new organization and configures its corridors. -> {"The Payment Gateway records setup and subscription billing.", "The system activates the organization workspace."}
I:
1. The institutional subscriber generates an API key on the web portal. -> The system issues scoped credentials bound to the organization subscription.
2. The subscriber client sends a corridor density request with the API key. -> {"The system validates the key and enforces rate limits.", "The API returns aggregated corridor density data with no personal identifiers."}
```
