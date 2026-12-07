# AutoInn (`autoinn` / Autocloud) — Comprehensive Project Documentation

> **Document Status & Evidence Policy**
> All factual statements in this document are derived from direct inspection of the files in this repository. Every finding is labeled as **Verified** (directly observed in code, configuration, native projects, or tests), **Inferred** (reasoned from repository evidence such as API shapes or React Native conventions), or **Needs confirmation** (cannot be proven from this repository alone, such as backend implementation or runtime execution without `node_modules`).
>
> No application code, tests, configuration, or existing files were modified during this investigation. Commands listed in this document were **not** executed because `node_modules/` and `ios/Pods/` are absent from this checkout.

---

## Table of Contents

- [1. Project Overview](#1-project-overview)
- [2. Product Behavior and User Journeys](#2-product-behavior-and-user-journeys)
- [3. Technology Stack and Dependency Inventory](#3-technology-stack-and-dependency-inventory)
- [4. Setup, Development, and Commands](#4-setup-development-and-commands)
- [5. Repository Map and File-Path Guide](#5-repository-map-and-file-path-guide)
- [6. Complete Component, Module, and Service Inventory](#6-complete-component-module-and-service-inventory)
- [7. Architecture and Complete System Diagrams](#7-architecture-and-complete-system-diagrams)
- [8. Detailed Component and Workflow Walkthroughs](#8-detailed-component-and-workflow-walkthroughs)
- [9. API and Interface Reference](#9-api-and-interface-reference)
- [10. Data Model, Storage, and Lifecycle](#10-data-model-storage-and-lifecycle)
- [11. Configuration and Environment Reference](#11-configuration-and-environment-reference)
- [12. Third-Party Integrations and Data Sent](#12-third-party-integrations-and-data-sent)
- [13. Security and Privacy](#13-security-and-privacy)
- [14. Testing and Quality](#14-testing-and-quality)
- [15. Build, Release, Deployment, and Operations](#15-build-release-deployment-and-operations)
- [16. Performance, Reliability, and Scaling](#16-performance-reliability-and-scaling)
- [17. Troubleshooting](#17-troubleshooting)
- [18. Limitations, Risks, and Open Questions](#18-limitations-risks-and-open-questions)
- [19. Interview Preparation and Revision Guide](#19-interview-preparation-and-revision-guide)
- [20. Glossary and Source References](#20-glossary-and-source-references)
- [21. What I Could Not Verify](#21-what-i-could-not-verify)

---

## 1. Project Overview

### 30-Second Project Introduction (**Verified**)
- **Name & Branding**: Package name is `autoinn` ([package.json](./package.json#L2)); UI header displays **AUTOCLOUD** ([AppRouter.js](./src/routes/AppRouter.js#L30)).
- **Platform & Stack**: Cross-platform mobile app built with **React Native 0.63.4** (`react` 16.13.1, JavaScript/JSX) targeting **Android** and **iOS**.
- **Domain**: Field-sales and Customer Relationship Management (CRM) companion app for **two-wheeler automotive dealerships** (evidenced by `SCOOTER` / `MOTORCYCLE` filters in [SelectVehicleForm/index.js](./src/screens/Main-Content/Quotations/AddQuotation/SelectVehicleForm/index.js#L229-L242), motorcycle icon in [Dashboard/index.js](./src/screens/Dashboard/index.js#L76), and [assets/1bikeSub.png](./assets/1bikeSub.png)).
- **Repository Scope**: Contains **only the mobile frontend client**—there is no backend server, database, or CI/CD pipeline in this repo.

### Problem It Solves (**Verified** / **Inferred**)
- **Verified**: Dealership sales executives need a mobile interface to select their dealership workspace (`<workspace>.autocloud.in`), authenticate with phone number and password, browse and search customer follow-ups, generate multi-vehicle price quotations with insurance options, share quotation PDFs via SMS or device browser/viewer, and log walk-in or SMS follow-up activities.
- **Inferred**: Eliminates desktop-only bottlenecks on the showroom floor by letting sales executives capture customer photos, check on-road pricing across insurance plans (`1+5`, `5+5`, `1+5 ZD`, `5+5 ZD`), and schedule follow-ups directly from a phone.

### Intended Users and Main Use Cases (**Verified**)
- **Primary Actor**: Dealership sales executives / staff belonging to a specific dealership tenant (`test.autocloud.in`, `pacer.autocloud.in`, `nandiyamaha.autocloud.in`) and branch (`loginCredintials.branch`).
- **Use Cases**:
  1. Multi-tenant dealership workspace onboarding and phone-based login/password reset.
  2. Viewing and searching scheduled customer follow-ups (`FollowUpListing`).
  3. Managing quotations: searching, viewing price breakdowns, creating a 4-step quotation, generating brochure/non-brochure PDFs, and sending quotation SMS links (implemented in `QuotationRoute`, though currently commented out of the active Drawer in [HomeScreen/index.js](./src/routes/HomeScreen/index.js#L40)).
  4. Customer 360-degree follow-up workspace: timeline of quotation/booking/SMS/walk-in activities, purchased vehicle details, SMS history, new SMS creation, walk-in activity logging, and activity modification.
  5. Booking Register workflow (mounted in the Drawer, currently UI stub screens only).

### Complete Feature List Table (**Verified**)

Use this master cheat-sheet table to explain every feature, its exact **form fields / UI controls with examples**, implementation status, and source files.

| # | Feature Area | Specific Feature / Capability | Form Fields / UI Controls & Examples | Status in Code | Key Files |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | **Multi-Tenant Onboarding** | Workspace subdomain validation (`<slug>.autocloud.in`) & `AsyncStorage` persistence | **Text Input**: Workspace slug (`placeholder="your-workspace"`, suffix `.autocloud.in`; e.g., `test`, `pacer`, `nandiyamaha`) · **Button**: `Continue` | **Active** (HTTP only) | [DomainSelection.js](./src/screens/Domain/DomainSelection.js) |
| 2 | **App Splash & Auto-Login** | Startup reachability check for saved domain + `/api/user/currentUser` check | **No form fields** — displays [assets/splash.png](./assets/splash.png) while routing to `Domain`, `Login`, or `HomeScreen` | **Active (Buggy)** (`App.js:11` overwrites token) | [splashScreen.js](./src/screens/Domain/splashScreen.js), [App.js](./App.js#L11) |
| 3 | **User Login** | Phone + password authentication and loading user/branch profile into `ContextAPI` | **Phone Number**: numeric input (`e.g., 9876543210`) · **Password**: masked input + eye toggle · **Buttons**: `Sign-In`, `Forgot Password` | **Active** (spinner bug on error) | [Authentication/index.js](./src/screens/Authentication/index.js) |
| 4 | **Forgot & Reset Password** | Request reset SMS, verify deep-link token, and update password | **Forgot**: `Phone Number` (numeric) + `Send SMS` / `Resend Sms` · **Reset**: `Password`, `Confirm Password` (eye toggles, match check) + `Change Password` | **Implemented (Broken deep link)** (Expo `Linking` calls) | [forgotPassword.js](./src/screens/Authentication/forgotPassword.js), [resetPassword.js](./src/screens/Authentication/resetPassword.js) |
| 5 | **Drawer Navigation & Sign-Out** | Side drawer displaying profile photo/name, navigation menu, and sign-out | **Display**: Executive avatar + `Welcome <name>` · **Menu Items**: `Dashboard`, `Follow up`, `Booking Register`, `Signout` (`Quotations` commented out) | **Active** (`Quotations` disabled) | [HomeScreen/index.js](./src/routes/HomeScreen/index.js), [customDrawer.js](./src/routes/HomeScreen/customDrawer.js) |
| 6 | **Dashboard** | Home screen entry cards & Android hardware back-button lock | **Cards**: `Quotations` (active card) · `Booking Register` card commented out in JSX | **Active (Partial)** | [Dashboard/index.js](./src/screens/Dashboard/index.js) |
| 7 | **Follow-Up Listing** | Branch-scoped customer follow-up list with search & pull-to-refresh | **SearchBar**: `Search Follow up` · **Card Row**: `Quotation ID`, `Customer Name`, `Phone Number`, `Scheduled Date & Time` (`DD-MM-YYYY , HH:mm`) · **FAB**: `arrow-up` scroll-to-top | **Active** (row tap targets unmounted `Follow Up`) | [FollowUpListing/index.js](./src/screens/Main-Content/FollowUpListing/index.js) |
| 8 | **Quotations Listing & Search** | Branch quotation feed (`size: 50`), search, refresh & add trigger | **SearchBar**: `Search Quotations` · **Row**: `quotationId`, `locality`, vehicle thumbnail, `Model Name`, `Customer Name`, `Follow Up` date/time · **FABs**: `arrow-up`, `+` | **Implemented, Unmounted** (`QuotationRoute` commented out) | [Quotations/index.js](./src/screens/Main-Content/Quotations/index.js) |
| 9 | **Quotation Swipe / Quick Actions** | Row swipe actions for Print, Call (`tel:`/`telprompt:`), and Delete | **Swipe Buttons (defined, not rendered)**: `Print` (PDF / SMS alert), `Call` (dialer alert), `Delete` (confirmation alert -> `DELETE /api/quotation/:id`) | **Partially wired** (`<Swipeout>` not in JSX) | [Quotations/index.js](./src/screens/Main-Content/Quotations/index.js#L307-L425) |
| 10 | **Quotation Step 1: Customer Details** | Capture photo, auto-lookup customer at 10 digits, and enter customer profile | **Photo**: Avatar + `Take Picture` / `Camera Roll` · **Phone Number**: numeric + search icon (auto-lookup at 10 digits) · **Customer Name**: text (required) · **Gender**: `Male` / `Female` toggle · **Location**: `Locality` text (required, e.g., `Indiranagar`) · **Test Drive Taken**: `Yes` / `No` toggle · **Expected Date of Sale**: date picker (`DD-MM-YYYY`) · **Button**: `CONTINUE` | **Implemented, Unmounted** (Android `granted` typo) | [CustomerDetailsForm](./src/screens/Main-Content/Quotations/AddQuotation/CustomerDetailsForm/index.js), [imageupload.js](./src/screens/Main-Content/Quotations/AddQuotation/CustomerDetailsForm/imageupload.js) |
| 11 | **Quotation Step 2: Vehicle Selection** | Load manufacturers/models, filter by category, and multi-select models | **Dropdown 1**: `Select Manufacturer` (e.g., Yamaha) · **Dropdown 2**: `Category` (`All Category`, `Scooter`, `Motorcycles`) · **2-Column Grid**: Model cards (`modelCode - modelName` + photo, multi-select >=1) · **Button**: `CONTINUE` | **Implemented, Unmounted** | [SelectVehicleForm](./src/screens/Main-Content/Quotations/AddQuotation/SelectVehicleForm/index.js) |
| 12 | **Quotation Step 3: Pricing & Insurance** | Browse vehicle colors, pick insurance plans, and view dynamic on-road price table | **Carousel**: `<` / `>` color image switcher + color name · **Checkboxes (`Insurance Type`)**: `1+5`, `5+5`, `1+5 ZD`, `5+5 ZD` · **Table (`Type` & `Price`)**: `Ex-showroom Price`, `Road Tax`, `Warranty Price`, `Registration Fee`, `Handling Charges`, + computed `On-Road Price(...)` · **Button**: `CONTINUE` | **Implemented, Unmounted** | [PricingForm](./src/screens/Main-Content/Quotations/AddQuotation/PricingForm/index.js) |
| 13 | **Quotation Step 4: Lead Data & Submit** | Capture branch/lead metadata, generate IDs, upload multipart `FormData`, and trigger PDF | **Dropdowns**: `Select Branch` (from user branches), `Select Enquiry Type` (`Hot`, `Warm`, `Cold`), `Select Lead Source` (`Walk In`, `Call Enquiry`, `Referral`, `Social Media`, `SMS`, `Newspaper`, `Television Ad`, `Leaflet`) · **Pickers**: `Scheduled Follow Up - Date` (`DD-MM-YYYY`), `Time` (`HH:mm`) · **Remarks**: 4-line text area (required) · **Button**: `SUBMIT` | **Implemented, Unmounted** | [LeadDataForm](./src/screens/Main-Content/Quotations/AddQuotation/LeadDataForm/index.js) |
| 14 | **Quotation PDF Generation & Print** | Generate brochure & non-brochure PDFs on server and open URL in browser | **Alert Dialog Actions**: `Cancel`, `Send Via SMS`, `Print PDF` (or `PDF With Brochure` / `PDF Without Brochure` / `Generate PDF` in `ViewQuotation`) | **Implemented, Unmounted** | [Quotations/index.js](./src/screens/Main-Content/Quotations/index.js#L249-L305), [ViewQuotation](./src/screens/Main-Content/Quotations/ViewQuotation/index.js#L178-L333) |
| 15 | **Quotation SMS Sharing** | Send customer quotation summary + PDF links via SMS | **No extra form** — auto-builds `{cname, qtno, vname[], slex, link, linkWithoutBrochure, phone, dlr}` and posts to `api/sendSms/quotation` | **Implemented, Unmounted** | [Quotations/index.js](./src/screens/Main-Content/Quotations/index.js#L203-L247), [ViewQuotation](./src/screens/Main-Content/Quotations/ViewQuotation/index.js#L216-L264) |
| 16 | **View Quotation Details** | Read-only quotation detail page with vehicle carousel, pricing table, PDF & follow-up links | **Read-only Display**: `QUOTATION ID`, Photo, `Customer Name`, `Gender`, `Phone`, `Locality`, `Test Drive Taken`, `Expected Date of Sale`, `Quoted Vehicles` (`Previous`/`Next` carousel + price table), `Branch`, `Enquiry Type`, `Lead Source`, `Next Schedule Date/Time`, `Remarks` · **Buttons**: `PDF`, `Follow-up`, `CANCEL` | **Implemented, Unmounted** | [ViewQuotation/index.js](./src/screens/Main-Content/Quotations/ViewQuotation/index.js) |
| 17 | **Customer Follow-Up 360** | Unified customer profile carousel, activity timeline, purchased vehicles, and quotations | **Header Carousel (`<` / `>`)**: Avatar, `name`, `Customer Id`, `Customer Type`, `gender`, age, `locality` · **Action Icons**: Phone (unwired), File (`NewActivity`), Envelope (`Messages`) · **Tabs**: `Activity` (cards + `Modify` button) vs `Details` (vehicle carousel + `Qto No` & `Quoted Vehicle` table) | **Implemented, Unmounted** (phone icon & `Link Quotation` unwired) | [FollowUp/index.js](./src/screens/Main-Content/Quotations/FollowUp/index.js) |
| 18 | **Walk-In Activity Logging** | Log a new walk-in interaction for a customer | **Dropdowns**: `Interaction Type` (`WALK-IN`), `Select Enquiry Type` (`Hot`, `Warm`, `Cold`) · **Pickers**: `Follow Up - Date`, `Follow Up - Time` · **Remarks**: multiline text input (`0/450` char counter) · **Button**: `Create Activity` | **Implemented, Unmounted** | [NewActivity/index.js](./src/screens/Main-Content/Quotations/FollowUp/NewActivity/index.js) |
| 19 | **Activity Details, Edit & In-App PDF** | Inspect/edit activity fields, view SMS delivery info, and view linked PDFs | **Header**: `Act. ID`, `Date`, `Time` · **Tabs**: `Details` (`Select Enquiry Type`, `Scheduled Follow Up - Date/Time`, `Remarks`) vs `Communication` (`Interaction Type`, vehicle/color, `Associated Documents` table with `View` -> `PdfView`, SMS status/text) · **Button**: `SAVE` or `CLOSE` | **Implemented, Unmounted** (`PdfView` `FileReader` bug) | [ActivityView/index.js](./src/screens/Main-Content/Quotations/FollowUp/ActivityView/index.js), [PdfView/index.js](./src/screens/Main-Content/Quotations/FollowUp/ActivityView/PdfView/index.js) |
| 20 | **Customer SMS History & Custom SMS** | View past SMS messages and send a new custom follow-up SMS | **Messages**: Pull-to-refresh SMS cards (`smsDeliveredTime`, `smsText`) + `CREATE NEW SMS` button · **CreateSMS**: `Phone Number` dropdown, `Follow Up - Date`, `Follow Up - Time`, `SMS Text` (`0/450` char counter), `Send SMS` button | **Implemented, Unmounted** | [Messages/index.js](./src/screens/Main-Content/Quotations/FollowUp/Messages/index.js), [CreateSMS/index.js](./src/screens/Main-Content/Quotations/FollowUp/Messages/CreateSMS/index.js) |
| 21 | **Booking Register (4-Step Wizard)** | List + 4 sequential screens (`VehicleDetailForm1` -> `VehicleDetailForm2` -> `ObservationForm` -> `JobDetailsForm`) | **List**: `Search Booking Register` search bar (unwired) + `+` FAB · **Wizard Forms**: **NO input fields implemented yet** (only screen title + `Click Here To Proceed` / `Submit` button; `Input`/`ButtonGroup` imports are unused) | **UI Stub Only** | [BookingRegister/index.js](./src/screens/Main-Content/BookingRegister/index.js), [BookingRegisterRoute](./src/routes/BookingRegisterRoute/index.js) |

### Main Capabilities and Important Limitations (**Verified**)
| Area | Status in Repository | Evidence |
| :--- | :--- | :--- |
| Workspace Domain Selection | Active, hardcoded 3-domain allowlist over HTTP | [DomainSelection.js](./src/screens/Domain/DomainSelection.js#L35-L47) |
| Auth (Login / Forgot / Reset) | Implemented, contains critical startup/linking bugs | [App.js](./App.js#L11), [Authentication/index.js](./src/screens/Authentication/index.js#L26-L57) |
| Dashboard | Minimal shell with 1 active card (`Quotations`); `Booking Register` card commented out | [Dashboard/index.js](./src/screens/Dashboard/index.js#L60-L81) |
| Follow-Up Listing | Active in Drawer; fetches `/api/customer/unique/phone` | [FollowUpListing/index.js](./src/screens/Main-Content/FollowUpListing/index.js#L157-L158) |
| Quotations & Deep Follow-Up | Full screens exist in `QuotationRoute`, **but `QuotationRoute` is commented out in Drawer** | [HomeScreen/index.js](./src/routes/HomeScreen/index.js#L40), [QuotationRoute/index.js](./src/routes/QuotationRoute/index.js#L19-L244) |
| Booking Register | Mounted in Drawer, **UI stub only** (API calls commented out, 4 empty form screens) | [BookingRegister/index.js](./src/screens/Main-Content/BookingRegister/index.js#L85-L157) |

### Major Inputs, Outputs, and Project Maturity (**Verified**)
- **Inputs**: Workspace subdomain string, phone number + password, deep-link reset token, customer phone/name/gender/locality/photo, selected vehicle models and insurance tiers, follow-up date/time/remarks, SMS text (max 450 characters).
- **Outputs**: Authenticated HTTP requests (`x-access-token` header) to `<workspace>.autocloud.in/api/*`, multipart `FormData` quotation submissions, external URL opens for generated PDFs and `tel:`/`telprompt:` phone dialers, and in-app base64 PDF rendering.
- **Tech & Maturity**: JavaScript (ES6+/JSX, React 16.13.1, React Native 0.63.4), single git commit (`e579a1d`), version `0.0.1` in `package.json` (`1.0` native), **early-stage / work-in-progress prototype** with active placeholders, commented-out routes, and unguarded runtime bugs.

---

## 2. Product Behavior and User Journeys

### Actors (**Verified**)
1. **Dealership Sales Executive (Authenticated User)**: Logs in with phone and password against a dealership workspace, manages quotations and customer follow-ups, sends SMS messages.
2. **Prospective / Existing Customer (Indirect / Data Subject)**: Provides phone number, name, gender, locality, optional camera/gallery photo, and receives SMS messages with quotation PDF links.
3. **Dealership Backend (`*.autocloud.in`) (External System)**: Validates workspace availability, issues auth tokens, serves customer/vehicle/quotation/activity/SMS data, and generates PDFs.

### Major User Journeys (**Verified**)

#### Journey 1: App Launch, Domain Selection, and Authentication
- **Files**: [App.js](./App.js), [splashScreen.js](./src/screens/Domain/splashScreen.js), [DomainSelection.js](./src/screens/Domain/DomainSelection.js), [Authentication/index.js](./src/screens/Authentication/index.js), [forgotPassword.js](./src/screens/Authentication/forgotPassword.js), [resetPassword.js](./src/screens/Authentication/resetPassword.js)
- **Normal Flow**:
  1. **App Mount**: `App` wraps `AppRouter` in `MenuProvider` and opens `splashScreen`.
  2. **Saved Domain Check**: `splashScreen` reads `domainName` from `AsyncStorage`; if missing or unreachable via `GET`, it redirects to `Domain`.
  3. **Auto-Login Check**: After a 1000ms `setTimeout`, `splashScreen` calls `GET /api/user/currentUser`:
     - If `data.code === 200` and `response.code === 200`: builds `loginCredintials` in `ContextAPI` and navigates to `HomeScreen`.
     - Otherwise: navigates to `Login`.
  4. **Workspace Selection (`DomainSelection`)**:
     - User types a workspace slug (UI appends `.autocloud.in`).
     - App sends `GET http://<slug>.autocloud.in/` and checks two rules: HTTP `200` AND domain is one of `test.autocloud.in`, `pacer.autocloud.in`, or `nandiyamaha.autocloud.in`.
     - On success: saves `http://<slug>.autocloud.in/` to `AsyncStorage` (`domainName`) and navigates to `Login`.
  5. **Login (`Authentication`)**:
     - User enters numeric `phone` and `password` (with eye toggle).
     - `loginAction` sends `POST /api/user/login` -> stores token via `setAccessToken` -> calls `GET /api/user/currentUser` -> saves profile in `ContextAPI` -> navigates to `HomeScreen`.
  6. **Forgot & Reset Password**:
     - `Forgetpassword` sends `POST /api/user/sendForgotPassword` with `{phone, mobileLink}`.
     - Deep link listener in `Authentication` intends to forward `queryParams.token` to `ResetPassword`.
     - `ResetPassword` verifies token via `POST /api/user/checkForgotPassword` and submits `{password, id}` to `POST /api/user/updatePassword`.
- **Verified Bugs & Edge Cases**:
  - `App.js:11` runs `await AsyncStorage.setItem('token', 'a')` on every launch, overwriting any real saved token.
  - `splashScreen.js:34`, `Authentication/index.js:57`, and `forgotPassword.js:14` check `if (AsyncStorage.getItem('token'))` without `await` (a `Promise` is always truthy).
  - `Authentication/index.js:28` (`Linking.parse`) and `forgotPassword.js:16` (`Linking.makeUrl`) call Expo APIs that do not exist on React Native's `Linking`.
  - `Authentication/index.js:117-121` sets `setError(true)` on failed login **without calling `setLoading(false)`**, leaving the spinner stuck.
  - No offline detection or retry exists; `DomainSelection.js:49,55` calls `setDomain(null)` on failure.

#### Journey 2: Navigation & Sign-Out (`HomeScreen` Drawer + `Dashboard`)
- **Files**: [HomeScreen/index.js](./src/routes/HomeScreen/index.js), [customDrawer.js](./src/routes/HomeScreen/customDrawer.js), [Dashboard/index.js](./src/screens/Dashboard/index.js)
- **Behavior**:
  - **Drawer Content**: Displays user `profilePicture`, `"Welcome {employeeName}"`, links (`Dashboard`, `Follow up`, `Booking Register`), and `Signout`.
  - **Sign-Out**: Removes `domainName` and `token` from `AsyncStorage` and navigates to `Domain` ([customDrawer.js:33-37](./src/routes/HomeScreen/customDrawer.js#L33-L37)). Note: `ContextAPI` (`loginCredintials`) is not cleared.
  - **Dashboard**: Suppresses Android hardware back button (`BackHandler` returns `true`). Tapping the `Quotations` card calls `navigation.navigate('Quotations')`, **which currently fails silently** because `QuotationRoute` is commented out at [HomeScreen/index.js:40](./src/routes/HomeScreen/index.js#L40).

#### Journey 3: Follow-Up Listing & Customer 360 Follow-Up Workspace
- **Files**: [FollowUpListing/index.js](./src/screens/Main-Content/FollowUpListing/index.js), [FollowUp/index.js](./src/screens/Main-Content/Quotations/FollowUp/index.js), [NewActivity/index.js](./src/screens/Main-Content/Quotations/FollowUp/NewActivity/index.js), [ActivityView/index.js](./src/screens/Main-Content/Quotations/FollowUp/ActivityView/index.js), [PdfView/index.js](./src/screens/Main-Content/Quotations/FollowUp/ActivityView/PdfView/index.js), [Messages/index.js](./src/screens/Main-Content/Quotations/FollowUp/Messages/index.js), [CreateSMS/index.js](./src/screens/Main-Content/Quotations/FollowUp/Messages/CreateSMS/index.js)
- **Behavior**:
  1. **Follow-Up List (`FollowUpListing`)**: Calls `POST /api/customer/unique/phone` (`page`, `size: 50`, `branch: loginCredintials.branch.id`, `searchString`). Typing in `SearchBar` clears the list, sets `page = 1`, and re-fetches.
  2. **Open Customer 360**: Tapping a row calls `navigation.navigate('Follow Up', {phone})` (**currently blocked** while `QuotationRoute` is commented out).
  3. **Data Aggregation (`FollowUp`)**:
     - `GET /api/customer/phone-no/:phone` -> loads matching customer profiles (left/right arrows switch profiles).
     - `POST /api/activity/customers` -> loads chronological activity cards.
     - `POST /api/customer/merge` -> loads purchased vehicles and quotation summary table.
  4. **Activity Tab (`selectedTab === 0`)**:
     - Color-codes status: `Quoted` (green), Booking (`PENDING` orange / `ACCEPTED` green / else red), SMS (`DELIVRD` green / else red), `Walk-In Activity` (blue).
     - Color-codes enquiry temperature: `Cold` (blue), `Warm` (orange), `Hot`/default (red).
     - `Modify` button opens `ActivityInfo` (`modify: true`).
  5. **Details Tab (`selectedTab === 1`)**:
     - Fetches `GET /api/vehicle/:id` for the active vehicle in the carousel.
     - Renders `Quotations` table (`Qto No`, `Quoted Vehicle`). Note: `"Link Quotation"` text ([FollowUp/index.js:678](./src/screens/Main-Content/Quotations/FollowUp/index.js#L678)) has no `onPress` handler.
  6. **Quick Actions**:
     - **Phone icon**: Rendered with no `onPress` handler.
     - **File icon**: Opens `NewActivity` to log a `WALK IN` activity (`Hot`/`Warm`/`Cold`, date/time, max 450-char remarks).
     - **Envelope icon**: Opens `Messages` (`GET /api/customer/smsHistory/:customerId`) -> `CreateSMS` (`POST /api/sendsms/all`).
  7. **ActivityInfo & PdfView**: Views/updates activity (`PUT /api/activity/:id`), lists quotation/booking PDFs, and opens `PdfView` (which uses `react-native-view-pdf`).

#### Journey 4: Quotations Listing, 4-Step Creation Wizard, PDF & SMS Sharing (Currently Unmounted)
- **Files**: [QuotationRoute/index.js](./src/routes/QuotationRoute/index.js), [Quotations/index.js](./src/screens/Main-Content/Quotations/index.js), [ViewQuotation/index.js](./src/screens/Main-Content/Quotations/ViewQuotation/index.js), [CustomerDetailsForm/index.js](./src/screens/Main-Content/Quotations/AddQuotation/CustomerDetailsForm/index.js), [imageupload.js](./src/screens/Main-Content/Quotations/AddQuotation/CustomerDetailsForm/imageupload.js), [SelectVehicleForm/index.js](./src/screens/Main-Content/Quotations/AddQuotation/SelectVehicleForm/index.js), [PricingForm/index.js](./src/screens/Main-Content/Quotations/AddQuotation/PricingForm/index.js), [LeadDataForm/index.js](./src/screens/Main-Content/Quotations/AddQuotation/LeadDataForm/index.js)
- **Behavior**:
  1. **Quotation List (`Quotations`)**: Calls `POST /api/quotation/get` (`size: 50`, `reverse: true`). Row tap opens `ViewQuotation` (`view: true`); `+` button starts creation wizard (`view: false`).
  2. **Step 1 — `CustomerDetailsForm`**:
     - Requests Android `CAMERA` permission (broken variable `granted` vs `grand` at line 130).
     - Allows camera/gallery photo capture via `imageupload.js`.
     - Auto-searches existing customer when 10 digits are entered (`GET api/customer/phone/:phone`).
     - Validates required fields: `phone`, `location`, and `customerName`.
  3. **Step 2 — `SelectVehicleForm`**:
     - Loads manufacturers (`GET /api/manufacturer`) and models (`GET /api/vehicleMaster/man/:id`).
     - Filters `vehicleStatus === 'AVAILABLE' && model.price[0]` and supports `ALL` / `SCOOTER` / `MOTORCYCLE` filtering.
     - Requires at least 1 selected vehicle to proceed.
  4. **Step 3 — `PricingForm`**:
     - Shows per-vehicle color carousel and price breakdown table (`Ex-showroom`, `Road Tax`, `Warranty`, `Registration`, `Handling`).
     - Toggling insurance checkboxes (`1+5`, `5+5`, `1+5 ZD`, `5+5 ZD`) recalculates and appends `On-Road Price(...)` rows.
  5. **Step 4 — `LeadDataForm`**:
     - Requires `Branch`, `Enquiry Type` (`Hot`/`Warm`/`Cold`), `Lead Source` (`WALK IN`, `CALL ENQUIRY`, etc.), and `Remarks`, plus follow-up date/time.
     - On `SUBMIT`: calls `POST /api/idGenerate/quotation` -> uploads multipart `FormData` (`photo` + `finalData` JSON) to `POST /api/quotation` -> calls `POST api/quotation/pdfGenerate` -> prompts `Cancel` / `Send Via SMS` (`POST api/sendSms/quotation`) / `Print PDF` (`Linking.openURL`).

#### Journey 5: Booking Register (UI Stub)
- **Files**: [BookingRegisterRoute/index.js](./src/routes/BookingRegisterRoute/index.js), [BookingRegister/index.js](./src/screens/Main-Content/BookingRegister/index.js), [VehicleDetailForm1](./src/screens/Main-Content/BookingRegister/AddBookingRegister/VehicleDetailForm1/index.js), [VehicleDetailForm2](./src/screens/Main-Content/BookingRegister/AddBookingRegister/VehicleDetailForm2/index.js), [ObservationForm](./src/screens/Main-Content/BookingRegister/AddBookingRegister/ObservationForm/index.js), [JobDetailsForm](./src/screens/Main-Content/BookingRegister/AddBookingRegister/JobDetailsForm/index.js)
- **Behavior**:
  - Mounted in the Drawer (`Booking Register`).
  - Listing screen renders a `Search Booking Register` bar (calls commented out) and an empty `ScrollView` because all API calls (`GET /api/quotation`, `POST /api/idGenerate/quotation`, `POST /api/quotation/search`) are commented out.
  - Tapping `+` walks through 4 placeholder screens (`VehicleDetailForm1` -> `VehicleDetailForm2` -> `ObservationForm` -> `JobDetailsForm`) that **currently render zero form fields** (only title text + `Click Here To Proceed` / `Submit` button, even though `Input`/`ButtonGroup` are imported and `phone`/`input`/`location` styles are defined in CSS) and returns to `JobOrder` on `"Submit"` without saving or calling any API.

---

## 3. Technology Stack and Dependency Inventory

### Explanation of Key Technologies & Third-Party Packages (**Verified**)

Below is every runtime, UI, build, test, and native tool declared in [package.json](./package.json), [android/app/build.gradle](./android/app/build.gradle), and [ios/Podfile](./ios/Podfile), including **What it is** and **How this project uses it**.

| Technology / Package | Category | Manifest / Config | Status | What It Is & How This Project Uses It |
| :--- | :--- | :--- | :--- | :--- |
| **React** (`16.13.1`) | Runtime / UI Core | [package.json](./package.json#L20) | **Active use** | **What it is**: Declarative UI library using components, hooks, and Context. **How this project uses it**: Powers all screens, functional components (`useState`, `useEffect`, `useRef`, `useContext`), and global session state in [ContextAPI/index.js](./src/ContextAPI/index.js). |
| **React Native** (`0.63.4`) | Runtime / Mobile Framework | [package.json](./package.json#L21) | **Active use** | **What it is**: Cross-platform mobile framework compiling JS/React logic to native iOS/Android views. **How this project uses it**: Core application shell (`AppRegistry` in [index.js](./index.js#L8), `Linking`, `PermissionsAndroid`, `BackHandler`, `Alert`, `StyleSheet`, `View`, `ScrollView`, `FlatList`, `Image`). |
| **@react-navigation/native** (`^5.8.10`), **stack** (`^5.12.8`), **drawer** (`^5.11.4`) | Runtime / Navigation | [package.json](./package.json#L15-L17) | **Active use** | **What it is**: Routing and screen-transition library for React Native. **How this project uses it**: Root `Stack.Navigator` in [AppRouter.js](./src/routes/AppRouter.js), `Drawer.Navigator` in [HomeScreen/index.js](./src/routes/HomeScreen/index.js), and feature stacks in [BookingRegisterRoute](./src/routes/BookingRegisterRoute/index.js) and [QuotationRoute](./src/routes/QuotationRoute/index.js). |
| **@react-native-community/async-storage** (`^1.12.1`) | Runtime / Persistence | [package.json](./package.json#L13) | **Active use** | **What it is**: Unencrypted asynchronous key-value local storage for React Native. **How this project uses it**: Persists `domainName` and `token` across launches ([src/api/index.js](./src/api/index.js#L4-L16), [DomainSelection.js](./src/screens/Domain/DomainSelection.js#L14,L45), [customDrawer.js](./src/routes/HomeScreen/customDrawer.js#L34-L35)). |
| **axios** (`^0.21.0`) | Runtime / HTTP Client | [package.json](./package.json#L18) | **Active use** | **What it is**: Promise-based HTTP client for JS. **How this project uses it**: Powers `platformApi` with `x-access-token` request interceptor in [src/api/index.js](./src/api/index.js#L20-L37) and direct `axios.get` domain checks in [splashScreen.js](./src/screens/Domain/splashScreen.js#L15) and [DomainSelection.js](./src/screens/Domain/DomainSelection.js#L17,L36). |
| **react-native-elements** (`^3.0.0-alpha.1`) | Runtime / UI Kit | [package.json](./package.json#L23) | **Active use** | **What it is**: Cross-platform UI toolkit for React Native. **How this project uses it**: Provides `Header`, `Input`, `Button`, `ButtonGroup`, `Card`, `SearchBar`, `Avatar`, `CheckBox`, `Text`, and `Image` across almost every screen. |
| **react-native-vector-icons** (`^7.1.0`) | Runtime / UI Icons | [package.json](./package.json#L33) | **Active use** | **What it is**: Bundled icon font library. **How this project uses it**: `FontAwesome` icons across headers, forms, cards, and drawer; 16 `.ttf` font files are bundled in [android/app/src/main/assets/fonts/](./android/app/src/main/assets/fonts) and [ios/autoinn/Info.plist](./ios/autoinn/Info.plist#L56-L74). |
| **react-native-gesture-handler** (`^1.9.0`) | Runtime / Native Gestures | [package.json](./package.json#L24) | **Active use** | **What it is**: Native-driven gesture and scroll primitives required by React Navigation. **How this project uses it**: Explicitly linked in [settings.gradle](./android/settings.gradle#L4-L5) and [Podfile](./ios/Podfile#L11); provides `ScrollView`, `FlatList`, `TouchableOpacity`, `TouchableWithoutFeedback`, `TextInput` in many screens. |
| **react-native-reanimated** (`^1.13.2`) | Runtime / Animations | [package.json](./package.json#L28) | **Active use** (peer + unused import) | **What it is**: Native-thread animation library required by React Navigation Drawer v5. **How this project uses it**: Required by `@react-navigation/drawer`; also has unused `import {color} from 'react-native-reanimated'` in [FollowUpListing/index.js](./src/screens/Main-Content/FollowUpListing/index.js#L12) and [Quotations/index.js](./src/screens/Main-Content/Quotations/index.js#L26). |
| **react-native-safe-area-context** (`^3.1.9`) & **react-native-screens** (`^2.15.0`) & **@react-native-community/masked-view** (`^0.1.10`) | Runtime / Navigation Peers | [package.json](./package.json#L14,L29-L30) | **Active use** (peer deps) | **What it is**: Native safe-area insets, native screen container optimization, and masked header views required by `@react-navigation/stack`. **How this project uses it**: Linked automatically by React Native autolinking for React Navigation v5; `SafeAreaView` is also imported (unused) in [SelectVehicleForm/index.js](./src/screens/Main-Content/Quotations/AddQuotation/SelectVehicleForm/index.js#L6). |
| **react-native-image-picker** (`^2.3.4`) | Runtime / Media Capture | [package.json](./package.json#L25) | **Active use** (in unmounted route) | **What it is**: Native camera and photo library picker. **How this project uses it**: Manually linked in [settings.gradle](./android/settings.gradle#L2-L3) and [Podfile](./ios/Podfile#L13); called in [imageupload.js](./src/screens/Main-Content/Quotations/AddQuotation/CustomerDetailsForm/imageupload.js#L42,L75) to capture customer photos for quotations. |
| **react-native-datepicker** (`^1.7.2`) | Runtime / UI Picker | [package.json](./package.json#L22) | **Active use** (in unmounted route) | **What it is**: Cross-platform date and time modal picker wrapper. **How this project uses it**: Picks follow-up and expected purchase dates/times in `CustomerDetailsForm`, `LeadDataForm`, `NewActivity`, `ActivityView`, and `CreateSMS`. |
| **react-native-material-dropdown** (`git+https://github.com/noway/react-native-material-dropdown.git`) | Runtime / UI Dropdown | [package.json](./package.json#L26) | **Active use** (in unmounted route) | **What it is**: Material Design dropdown selector (sourced from a GitHub fork). **How this project uses it**: Renders `Branch`, `Enquiry Type`, `Lead Source`, `Manufacturer`, `Category`, `Interaction Type`, and `Phone Number` dropdowns. |
| **react-native-table-component** (`^1.2.1`) | Runtime / UI Table | [package.json](./package.json#L32) | **Active use** (in unmounted route) | **What it is**: Grid/table component (`Table`, `Row`, `Rows`, `TableWrapper`). **How this project uses it**: Displays vehicle pricing breakdowns (`PricingForm`, `ViewQuotation`), customer quotations (`FollowUp`), and associated documents (`ActivityView`). |
| **react-native-view-pdf** (`^0.11.0`) | Runtime / Document Viewer | [package.json](./package.json#L34) | **Active use** (in unmounted route, buggy input) | **What it is**: Native PDF renderer (`PDFView`) supporting URL/base64/file resources. **How this project uses it**: Used in [PdfView/index.js](./src/screens/Main-Content/Quotations/FollowUp/ActivityView/PdfView/index.js#L50-L57) with `resourceType="base64"`. |
| **react-native-popup-menu** (`^0.15.9`) | Runtime / UI Menu | [package.json](./package.json#L27) | **Initialized; usage commented out** | **What it is**: Context/overflow popup menu library. **How this project uses it**: `MenuProvider` wraps the entire app in [App.js](./App.js#L21), while actual `<Menu>` usage in [FollowUp/index.js](./src/screens/Main-Content/Quotations/FollowUp/index.js#L508-L515) is commented out. |
| **react-native-swipeout** (`^2.3.6`) | Runtime / UI Swipe Row | [package.json](./package.json#L31) | **Dependency + dead setup; not rendered** | **What it is**: iOS-style swipeable list row actions. **How this project uses it**: Imported in [Quotations/index.js](./src/screens/Main-Content/Quotations/index.js#L22) with `swipeBtns` defined (Print/Call/Delete), but `<Swipeout>` is never rendered in JSX; commented out in [FollowUpListing/index.js](./src/screens/Main-Content/FollowUpListing/index.js#L7). |
| **react-native-webview** (`^11.0.0`) | Runtime / WebView | [package.json](./package.json#L35) | **Dependency only (unused imports)** | **What it is**: Native embedded browser view (`WebView`). **How this project uses it**: Imported in [ActivityView/index.js](./src/screens/Main-Content/Quotations/FollowUp/ActivityView/index.js#L23) and [PdfView/index.js](./src/screens/Main-Content/Quotations/FollowUp/ActivityView/PdfView/index.js#L21), but never rendered. |
| **moment** (`^2.29.1`) | Runtime / Date Utility | [package.json](./package.json#L19) | **Active use** | **What it is**: Date parsing, manipulation, and formatting library. **How this project uses it**: Formats dates/times (`DD-MM-YYYY`, `HH:mm`, `h:mm:ss a`) and computes customer age (`moment().diff(..., 'years')`) across follow-ups, quotations, and SMS screens. |
| **Flipper** (`0.54.0` Android / Podfile `use_flipper!`) | Dev / Debug Tool | [gradle.properties](./android/gradle.properties#L28), [ReactNativeFlipper.java](./android/app/src/debug/java/com/autoinn/ReactNativeFlipper.java), [AppDelegate.m](./ios/autoinn/AppDelegate.m#L7-L24) | **Active in Debug builds only** | **What it is**: Meta's desktop mobile debugging platform. **How this project uses it**: Enables Network, Layout Inspector, React DevTools, Databases, SharedPreferences, Fresco, and CrashReporter plugins strictly in `DEBUG` builds. |
| **Babel / Metro / ESLint / Prettier / Jest / Flow** | Build, Lint & Test | [package.json](./package.json#L37-L49), [metro.config.js](./metro.config.js), [.eslintrc.js](./.eslintrc.js), [.flowconfig](./.flowconfig) | **Dev/Build/Test** | Standard RN 0.63.4 JS transpilation (`metro-react-native-babel-preset`), Metro bundler, `@react-native-community` ESLint config, Prettier formatting, Jest + `react-test-renderer` smoke test, and template `.flowconfig` (no `@flow` annotations used in `src/`). |

---

## 4. Setup, Development, and Commands

> [!NOTE]
> All commands below are **Found in repository** ([package.json](./package.json#L5-L11), [ios/Podfile](./ios/Podfile), [android/gradlew](./android/gradlew)) or **Inferred** from React Native 0.63.4 tooling. **None were executed** because `node_modules/` and `ios/Pods/` are not installed in this checkout.

### Prerequisites and Version Requirements (**Found in repository** / **Inferred**)
- **Node.js & npm**: Required for React Native 0.63.4 and `package-lock.json` dependencies (**Inferred**: RN 0.63.4 typically targets Node 10–14; exact Node version constraint is not pinned via `.nvmrc` or `engines`).
- **Git**: Required during `npm install` because `react-native-material-dropdown` is fetched from `git+https://github.com/noway/react-native-material-dropdown.git` ([package.json](./package.json#L26)).
- **Android**: JDK 8 (`JavaVersion.VERSION_1_8` in [android/app/build.gradle](./android/app/build.gradle#L127-L128)), Android SDK Platform 29 (`compileSdkVersion 29`, `buildToolsVersion "29.0.2"` in [android/build.gradle](./android/build.gradle#L5-L8)), Gradle 6.2 wrapper ([gradle-wrapper.properties](./android/gradle/wrapper/gradle-wrapper.properties#L3)).
- **iOS**: macOS + Xcode (scheme `LastUpgradeVersion = "1130"` in [autoinn.xcscheme](./ios/autoinn.xcodeproj/xcshareddata/xcschemes/autoinn.xcscheme#L3)), CocoaPods targeting iOS `10.0` ([ios/Podfile](./ios/Podfile#L4)).

### Installation and Local Setup (**Inferred**)
1. Install JavaScript dependencies (requires internet and `git` for the GitHub dropdown dependency):
   ```bash
   npm install
   ```
2. For iOS on macOS, install CocoaPods dependencies:
   ```bash
   cd ios && pod install && cd ..
   ```
3. Configure environment variables: **Not applicable** — there are no `.env` files or environment-variable loaders in this repository. All API base URLs are selected dynamically at runtime via the `DomainSelection` screen and stored in `AsyncStorage` (`domainName`).

### Commands Reference

| Action | Command | Source / Status | Notes |
| :--- | :--- | :--- | :--- |
| Start Metro bundler | `npm start` (`react-native start`) | **Found in repository** ([package.json](./package.json#L8)) | Listens on port `8081` by default (see [project.pbxproj](./ios/autoinn.xcodeproj/project.pbxproj#L436)). |
| Run Android app | `npm run android` (`react-native run-android`) | **Found in repository** ([package.json](./package.json#L6)) | Builds debug APK using `android/app/debug.keystore` and installs on emulator/device. |
| Run iOS app | `npm run ios` (`react-native run-ios`) | **Found in repository** ([package.json](./package.json#L7)) | Builds `autoinn` Xcode target for iOS Simulator. |
| Run JS unit test | `npm test` (`jest`) | **Found in repository** ([package.json](./package.json#L9)) | Runs [__tests__/App-test.js](./__tests__/App-test.js) using `react-native` Jest preset. |
| Run linter | `npm run lint` (`eslint .`) | **Found in repository** ([package.json](./package.json#L10)) | Uses `@react-native-community` rules ([.eslintrc.js](./.eslintrc.js)). |
| Android Gradle assemble release | `cd android && ./gradlew assembleRelease` | **Inferred** (standard RN Gradle) | Uses `signingConfigs.debug` in current `build.gradle`! See [Section 15](#15-build-release-deployment-and-operations). |

### Expected Success Behavior & Common Setup Failures (**Inferred**)
- **Expected**: Metro starts on `http://localhost:8081`; app launches to `splashScreen` ([assets/splash.png](./assets/splash.png)), then transitions to `Domain` (`AUTOCLOUD` workspace input) or `Login` if `domainName` is already saved and reachable.
- **Common Failures**:
  - *Git dependency fetch failure*: `react-native-material-dropdown` points to `git+https://github.com/noway/react-native-material-dropdown.git`; if GitHub/git is inaccessible or the fork disappears, `npm install` fails.
  - *Android `jcenter()` / Gradle 6.2*: [android/build.gradle](./android/build.gradle#L12,L34) uses `jcenter()` (since sunset) and old `com.android.tools.build:gradle:3.5.3`; modern JDKs (>8/11) or offline environments may fail Gradle sync.
  - *Missing native module mocks in Jest*: `__tests__/App-test.js` renders `<App />` which imports `@react-native-community/async-storage`, `react-native-popup-menu`, and `react-native-gesture-handler`; without Jest mocks in setup, `jest` may fail on native module resolution (**Inferred**).
  - *Android Release HTTP blocked*: [android/app/src/debug/AndroidManifest.xml](./android/app/src/debug/AndroidManifest.xml#L8) sets `usesCleartextTraffic="true"`, while [android/app/src/main/AndroidManifest.xml](./android/app/src/main/AndroidManifest.xml) does not — release Android builds on API 28+ will block `http://<domain>.autocloud.in/` requests.

---

## 5. Repository Map and File-Path Guide

### Directory Overview (**Verified**)
```text
AutoInn/
├── index.js                         # Native AppRegistry entry point ("autoinn")
├── App.js                           # Root component (MenuProvider + AppRouter + token bug)
├── app.json                         # App name & displayName ("autoinn")
├── package.json / package-lock.json # JS dependencies and npm scripts
├── babel.config.js / metro.config.js / .eslintrc.js / .prettierrc.js / .flowconfig / .buckconfig
├── __tests__/App-test.js            # Single Jest smoke test
├── assets/                          # Static PNGs (1bikeSub.png, icon.png, logo.png, splash.png, user.png)
├── android/                         # Android Gradle project, manifests, MainApplication/Activity, Flipper, fonts
├── ios/                             # iOS/tvOS Xcode project, Podfile, AppDelegate, Info.plist, XCTest
└── src/
    ├── api/index.js                 # Axios instance (platformApi), token helpers, polling IIFE
    ├── ContextAPI/index.js          # React Context holding user/branch profile (loginCredintials)
    ├── components/Header/index.js   # Shared red header bar with Drawer toggle button
    ├── routes/                      # Navigation hierarchy (Root Stack, Home Drawer, Booking Stack, Quotation Stack)
    └── screens/                     # Domain/Splash, Auth, Dashboard, FollowUpListing, BookingRegister, Quotations
```

### Important Files Reference (**Verified**)

| Relative Path | Responsibility | Component / Workflow | Why Developers / Interviewees Need It | Related Config / Tests |
| :--- | :--- | :--- | :--- | :--- |
| [index.js](./index.js) | Registers React root component `autoinn` | App Bootstrap | First JS file executed by Metro/native runtime | [app.json](./app.json) |
| [App.js](./App.js) | Wraps `AppRouter` in `MenuProvider`; sets `'token'` to `'a'` on mount | App Bootstrap | Contains a critical startup defect overwriting persisted auth token | [__tests__/App-test.js](./__tests__/App-test.js) |
| [src/api/index.js](./src/api/index.js) | Initializes `platformApi` (`axios`), injects `x-access-token`, swallows errors | HTTP / API Client | Central networking layer; demonstrates async initialization race & infinite loop bug | [AndroidManifest.xml](./android/app/src/main/AndroidManifest.xml), [Info.plist](./ios/autoinn/Info.plist) |
| [src/ContextAPI/index.js](./src/ContextAPI/index.js) | Exports `ContextAPI` (`React.createContext({})`) | Session State | Shared user profile, `employeeId`, and `branch` state across screens | [AppRouter.js](./src/routes/AppRouter.js#L14-L16) |
| [src/routes/AppRouter.js](./src/routes/AppRouter.js) | Root `Stack.Navigator` (`splashScreen`, `Domain`, `Login`, `Forgetpassword`, `ResetPassword`, `HomeScreen`) | Root Routing | Controls auth gate and owns `ContextAPI.Provider` state | — |
| [src/routes/HomeScreen/index.js](./src/routes/HomeScreen/index.js) | `Drawer.Navigator` (`Dashboard`, `Follow up`, `Booking Register`; `Quotations` commented out) | App Shell Routing | Explains why Quotation/Follow-up detail routes are currently unreachable | [customDrawer.js](./src/routes/HomeScreen/customDrawer.js) |
| [src/routes/QuotationRoute/index.js](./src/routes/QuotationRoute/index.js) | 12-screen `Stack.Navigator` for Quotations, Follow-Up 360, Activity, SMS, and PDF | Quotation & CRM Stack | Houses the bulk of the app's implemented business workflows (currently unmounted) | [HomeScreen/index.js](./src/routes/HomeScreen/index.js#L40) |
| [src/routes/BookingRegisterRoute/index.js](./src/routes/BookingRegisterRoute/index.js) | 5-screen `Stack.Navigator` for Booking Register | Booking Register Stack | Shows active but unimplemented job-order stub flow | — |
| [src/screens/Domain/splashScreen.js](./src/screens/Domain/splashScreen.js) | Bootstraps domain check & auto-login check | Startup Flow | Decides initial route (`Domain`, `Login`, or `HomeScreen`) | [assets/splash.png](./assets/splash.png) |
| [src/screens/Domain/DomainSelection.js](./src/screens/Domain/DomainSelection.js) | Multi-tenant subdomain selection (`*.autocloud.in`) | Tenant Onboarding | Enforces 3-domain allowlist and writes `domainName` to `AsyncStorage` | — |
| [src/screens/Authentication/index.js](./src/screens/Authentication/index.js) | Phone/password login, deep-link listener, current user fetch | Authentication | Main login flow and deep-link handling | — |
| [src/screens/Main-Content/FollowUpListing/index.js](./src/screens/Main-Content/FollowUpListing/index.js) | Searchable list of customer follow-ups | Follow-Up List | Active Drawer screen calling `/api/customer/unique/phone` | — |
| [src/screens/Main-Content/Quotations/index.js](./src/screens/Main-Content/Quotations/index.js) | Quotation list, search, PDF generation, SMS trigger, delete handler | Quotations List | Main listing screen for quotations | [1bikeSub.png](./assets/1bikeSub.png) |
| [src/screens/Main-Content/Quotations/AddQuotation/LeadDataForm/index.js](./src/screens/Main-Content/Quotations/AddQuotation/LeadDataForm/index.js) | Final step of quotation wizard: ID gen, multipart upload, PDF gen, SMS | Quotation Creation | Orchestrates multi-API submission chain (`idGenerate` -> `quotation` -> `pdfGenerate` -> `sendSms`) | — |
| [src/screens/Main-Content/Quotations/FollowUp/index.js](./src/screens/Main-Content/Quotations/FollowUp/index.js) | Customer profile/vehicle carousels, activity feed, quotations table | Customer Follow-Up 360 | Richest CRM screen integrating customer, activity, vehicle, quotation, and SMS views | — |

### Compact Component-to-File-Path Index (**Verified**)
- **Bootstrap**: [index.js](./index.js), [App.js](./App.js)
- **API & Context**: [src/api/index.js](./src/api/index.js), [src/ContextAPI/index.js](./src/ContextAPI/index.js)
- **Shared UI**: [src/components/Header/index.js](./src/components/Header/index.js)
- **Navigation**: [AppRouter.js](./src/routes/AppRouter.js), [HomeScreen/index.js](./src/routes/HomeScreen/index.js), [customDrawer.js](./src/routes/HomeScreen/customDrawer.js), [QuotationRoute/index.js](./src/routes/QuotationRoute/index.js), [BookingRegisterRoute/index.js](./src/routes/BookingRegisterRoute/index.js)
- **Domain & Auth**: [splashScreen.js](./src/screens/Domain/splashScreen.js), [DomainSelection.js](./src/screens/Domain/DomainSelection.js), [Authentication/index.js](./src/screens/Authentication/index.js), [forgotPassword.js](./src/screens/Authentication/forgotPassword.js), [resetPassword.js](./src/screens/Authentication/resetPassword.js)
- **Dashboard & Follow-Up List**: [Dashboard/index.js](./src/screens/Dashboard/index.js), [FollowUpListing/index.js](./src/screens/Main-Content/FollowUpListing/index.js)
- **Quotations**: [Quotations/index.js](./src/screens/Main-Content/Quotations/index.js), [ViewQuotation/index.js](./src/screens/Main-Content/Quotations/ViewQuotation/index.js), [CustomerDetailsForm](./src/screens/Main-Content/Quotations/AddQuotation/CustomerDetailsForm/index.js), [imageupload.js](./src/screens/Main-Content/Quotations/AddQuotation/CustomerDetailsForm/imageupload.js), [SelectVehicleForm](./src/screens/Main-Content/Quotations/AddQuotation/SelectVehicleForm/index.js), [PricingForm](./src/screens/Main-Content/Quotations/AddQuotation/PricingForm/index.js), [LeadDataForm](./src/screens/Main-Content/Quotations/AddQuotation/LeadDataForm/index.js)
- **Follow-Up CRM & Comms**: [FollowUp/index.js](./src/screens/Main-Content/Quotations/FollowUp/index.js), [NewActivity](./src/screens/Main-Content/Quotations/FollowUp/NewActivity/index.js), [ActivityView](./src/screens/Main-Content/Quotations/FollowUp/ActivityView/index.js), [PdfView](./src/screens/Main-Content/Quotations/FollowUp/ActivityView/PdfView/index.js), [Messages](./src/screens/Main-Content/Quotations/FollowUp/Messages/index.js), [CreateSMS](./src/screens/Main-Content/Quotations/FollowUp/Messages/CreateSMS/index.js)
- **Booking Register (Stubs)**: [BookingRegister/index.js](./src/screens/Main-Content/BookingRegister/index.js), [VehicleDetailForm1](./src/screens/Main-Content/BookingRegister/AddBookingRegister/VehicleDetailForm1/index.js), [VehicleDetailForm2](./src/screens/Main-Content/BookingRegister/AddBookingRegister/VehicleDetailForm2/index.js), [ObservationForm](./src/screens/Main-Content/BookingRegister/AddBookingRegister/ObservationForm/index.js), [JobDetailsForm](./src/screens/Main-Content/BookingRegister/AddBookingRegister/JobDetailsForm/index.js)
- **Native Hosts**: [MainApplication.java](./android/app/src/main/java/com/autoinn/MainApplication.java), [MainActivity.java](./android/app/src/main/java/com/autoinn/MainActivity.java), [ReactNativeFlipper.java](./android/app/src/debug/java/com/autoinn/ReactNativeFlipper.java), [AppDelegate.m](./ios/autoinn/AppDelegate.m)

---

## 6. Complete Component, Module, and Service Inventory

> [!IMPORTANT]
> **Deployment Boundary Classification**: This repository contains **one monolithic React Native client application** (`autoinn`). There are **no microservices**, backend services, workers, or scheduled jobs inside this repository. Every JavaScript module below runs **in-process** inside the mobile app's JS runtime, communicating over the React Native Bridge with native Android/iOS modules and over HTTP/HTTPS with the external `*.autocloud.in` backend.

### 6.1 Bootstrap, Core Infrastructure & Shared Components (**Verified**)

| Component Name | Type | File Path | Entry / Trigger | Inputs -> Outputs / State | Dependencies & Integrations | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Native Entry Registrar** | In-process JS entry | [index.js](./index.js) | Executed first by Metro / native bundle | Registers `'autoinn'` from `app.json` -> mounts `App` | `react-native` (`AppRegistry`), `App.js` | **Active** |
| **Root App Shell** | In-process React component | [App.js](./App.js) | Rendered by `AppRegistry` | Mounts `MenuProvider` + `AppRouter`; writes `AsyncStorage('token', 'a')` on mount | `react-native-popup-menu`, `AsyncStorage`, `AppRouter` | **Active (Buggy token write)** |
| **HTTP Client & Token Manager (`platformApi`)** | In-process JS networking module | [src/api/index.js](./src/api/index.js) | Top-level IIFE runs on import | Reads `domainName` & `token` -> exports `platformApi`, `setAccessToken`, `getAccessToken`, `baseUrl` | `axios`, `AsyncStorage`, `*.autocloud.in` | **Active (Infinite loop & swallowed error bugs)** |
| **Session Context (`ContextAPI`)** | In-process React Context store | [src/ContextAPI/index.js](./src/ContextAPI/index.js) | Provided by `AppRouter`, consumed via `useContext` | `{loginCredintials, setLoginCredintials}` (`employeeId`, `employeeName`, `profilePicture`, `branch`, `department`) | `react` (`createContext`) | **Active** |
| **Shared Header Bar** | In-process reusable UI component | [src/components/Header/index.js](./src/components/Header/index.js) | Rendered by `Dashboard`, `FollowUpListing`, `BookingRegister`, `Quotations` | Props `{navigation, title}` -> renders red `#f75b5b` bar + hamburger icon calling `navigation.toggleDrawer()` | `react-native-elements`, `react-native-vector-icons` (`FontAwesome`) | **Active** |

### 6.2 Navigation & Routing Modules (**Verified**)

| Component Name | Type | File Path | Entry / Trigger | Screens / Routes Managed | Dependencies & Integrations | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Root Stack Router (`AppRouter`)** | In-process Stack Navigator + Context Provider | [src/routes/AppRouter.js](./src/routes/AppRouter.js) | Rendered by `App.js` | `splashScreen` (initial), `Domain`, `Forgetpassword`, `ResetPassword`, `Login`, `HomeScreen` | `@react-navigation/native`, `@react-navigation/stack`, `ContextAPI` | **Active** |
| **Home Drawer Router (`HomeScreen`)** | In-process Drawer Navigator | [src/routes/HomeScreen/index.js](./src/routes/HomeScreen/index.js) | Navigated after login / auto-login | `Dashboard` (initial), `Follow up`, `Booking Register` (`Quotations` **commented out at line 40**) | `@react-navigation/drawer`, `ContextAPI`, `customDrawer` | **Active (Quotations disabled)** |
| **Custom Drawer Panel** | In-process Drawer content UI | [src/routes/HomeScreen/customDrawer.js](./src/routes/HomeScreen/customDrawer.js) | Passed to `Drawer.Navigator` `drawerContent` | Renders avatar, `Welcome {name}`, `DrawerItemList`, and `Signout` (clears `AsyncStorage` -> `Domain`) | `@react-navigation/drawer`, `AsyncStorage`, `react-native-elements` | **Active** |
| **Quotation & CRM Stack (`QuotationRoute`)** | In-process Stack Navigator | [src/routes/QuotationRoute/index.js](./src/routes/QuotationRoute/index.js) | Defined for Drawer `Quotations` | 12 screens: `Quotations`, `Customer Details Form`, `Lead Data Form`, `Pricing Form`, `Select Vehicle Form`, `Follow Up`, `Message`, `CreateSMS`, `ActivityInfo`, `Pdf`, `NewActivity`, `View Quotation` | `@react-navigation/stack` | **Unmounted** (`HomeScreen:40`) |
| **Booking Register Stack (`BookingRegisterRoute`)** | In-process Stack Navigator | [src/routes/BookingRegisterRoute/index.js](./src/routes/BookingRegisterRoute/index.js) | Mounted as Drawer `Booking Register` | 5 screens: `JobOrder` (initial), `VehicleDetailForm1`, `VehicleDetailForm2`, `ObservationForm`, `JobDetailsForm` | `@react-navigation/stack` | **Active (Stubs)** |

### 6.3 Domain, Authentication & Dashboard Screens (**Verified**)

| Component Name | Type | File Path | Entry / Trigger | Inputs -> Outputs / API Calls | Dependencies & Integrations | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Splash Screen (`splashScreen`)** | In-process screen module | [src/screens/Domain/splashScreen.js](./src/screens/Domain/splashScreen.js) | Initial route of `AppRouter` | Checks `AsyncStorage('domainName')` via `axios.get`, waits 1000ms, calls `GET /api/user/currentUser` -> routes to `Domain`, `Login`, or `HomeScreen` | `AsyncStorage`, `axios`, `platformApi`, `ContextAPI`, `assets/splash.png` | **Active** |
| **Domain Selection (`DomainSelection`)** | In-process screen module | [src/screens/Domain/DomainSelection.js](./src/screens/Domain/DomainSelection.js) | From `splashScreen` or `Signout` | Workspace slug -> `GET http://<slug>.autocloud.in/` -> validates 3-domain allowlist -> saves `domainName` -> `Login` | `AsyncStorage`, `axios`, `react-native-elements` | **Active** |
| **Login Screen (`Authentication`)** | In-process screen module | [src/screens/Authentication/index.js](./src/screens/Authentication/index.js) | From `splashScreen` or `Domain` | Phone + password -> `POST /api/user/login` -> `setAccessToken` -> `GET /api/user/currentUser` -> `HomeScreen`; also listens to `Linking` URLs | `platformApi`, `AsyncStorage`, `ContextAPI`, `Linking` | **Active (Expo `Linking.parse` & spinner bugs)** |
| **Forgot Password (`forgetPassword`)** | In-process screen module | [src/screens/Authentication/forgotPassword.js](./src/screens/Authentication/forgotPassword.js) | `Forgot Password` button on `Login` | Numeric `phone` -> `POST /api/user/sendForgotPassword` `{phone, mobileLink}` | `platformApi`, `Linking` (Expo `makeUrl` bug), `AsyncStorage` | **Active (Buggy `Linking.makeUrl`)** |
| **Reset Password (`resetPassword`)** | In-process screen module | [src/screens/Authentication/resetPassword.js](./src/screens/Authentication/resetPassword.js) | Deep link `Forgetpassword` route param | `token` -> `POST /api/user/checkForgotPassword` -> `id`; new password -> `POST /api/user/updatePassword` -> `Login` | `platformApi`, `Alert` | **Active (Depends on deep link)** |
| **Dashboard (`Dashboard`)** | In-process screen module | [src/screens/Dashboard/index.js](./src/screens/Dashboard/index.js) | Initial screen of `HomeScreen` Drawer | Displays `Quotations` card (`Booking Register` card commented out); intercepts Android hardware back button | `Header`, `BackHandler`, `useFocusEffect` | **Active (`Quotations` nav blocked)** |

### 6.4 Follow-Up Listing & Customer 360 / Communication Screens (**Verified**)

| Component Name | Type | File Path | Entry / Trigger | Inputs -> Outputs / API Calls | Dependencies & Integrations | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Follow-Up Listing (`FollowUpListing`)** | In-process screen module | [src/screens/Main-Content/FollowUpListing/index.js](./src/screens/Main-Content/FollowUpListing/index.js) | Drawer item `Follow up` | `branch.id` + `search` -> `POST /api/customer/unique/phone` -> renders customer follow-up cards; tap navigates to `Follow Up` | `platformApi`, `ContextAPI`, `Header`, `moment` | **Active (Row tap blocked while `QuotationRoute` unmounted)** |
| **Customer Follow-Up 360 (`FollowUp`)** | In-process screen module | [src/screens/Main-Content/Quotations/FollowUp/index.js](./src/screens/Main-Content/Quotations/FollowUp/index.js) | From `FollowUpListing` or `ViewQuotation` | `phone` -> `GET /api/customer/phone-no/:phone`, `POST /api/activity/customers`, `POST /api/customer/merge`, `GET /api/vehicle/:id`, `POST /api/activity/` | `platformApi`, `react-native-table-component`, `moment` | **Unmounted** (`QuotationRoute`) |
| **New Activity (`NewActivity`)** | In-process screen module | [src/screens/Main-Content/Quotations/FollowUp/NewActivity/index.js](./src/screens/Main-Content/Quotations/FollowUp/NewActivity/index.js) | File icon on `FollowUp` | `customerData.id`, `WALK IN`, `Hot`/`Warm`/`Cold`, date/time, remarks -> `POST /api/activity/create` | `platformApi`, `react-native-material-dropdown`, `DatePicker`, `moment` | **Unmounted** (`QuotationRoute`) |
| **Activity Info & Edit (`ActivityInfo`)** | In-process screen module | [src/screens/Main-Content/Quotations/FollowUp/ActivityView/index.js](./src/screens/Main-Content/Quotations/FollowUp/ActivityView/index.js) | `Modify` button on `FollowUp` activity card | Activity object -> displays details, SMS delivery status, PDF table; `SAVE` calls `PUT /api/activity/:id` | `platformApi`, `react-native-table-component`, `DatePicker`, `Dropdown`, `moment` | **Unmounted** (`QuotationRoute`) |
| **In-App PDF Viewer (`PdfView`)** | In-process screen module | [src/screens/Main-Content/Quotations/FollowUp/ActivityView/PdfView/index.js](./src/screens/Main-Content/Quotations/FollowUp/ActivityView/PdfView/index.js) | `View` button in `ActivityInfo` docs table | `route.params.uri` -> renders `PDFView` (`resourceType="base64"`, broken `FileReader` call on URL string) | `react-native-view-pdf` | **Unmounted (Buggy `FileReader`)** |
| **SMS History (`Messages`)** | In-process screen module | [src/screens/Main-Content/Quotations/FollowUp/Messages/index.js](./src/screens/Main-Content/Quotations/FollowUp/Messages/index.js) | Envelope icon on `FollowUp` | `customer` ID -> `GET /api/customer/smsHistory/:id` -> renders message list + `CREATE NEW SMS` button | `platformApi`, `moment` | **Unmounted** (`QuotationRoute`) |
| **Create SMS (`CreateSMS`)** | In-process screen module | [src/screens/Main-Content/Quotations/FollowUp/Messages/CreateSMS/index.js](./src/screens/Main-Content/Quotations/FollowUp/Messages/CreateSMS/index.js) | `CREATE NEW SMS` button in `Messages` | Selected phone, follow-up date/time, message (<=450 chars) -> `POST /api/sendsms/all` | `platformApi`, `Dropdown`, `DatePicker`, `moment` | **Unmounted** (`QuotationRoute`) |

### 6.5 Quotations & 4-Step Wizard Screens (**Verified**)

| Component Name | Type | File Path | Entry / Trigger | Inputs -> Outputs / API Calls | Dependencies & Integrations | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Quotations List (`Quotations`)** | In-process screen module | [src/screens/Main-Content/Quotations/index.js](./src/screens/Main-Content/Quotations/index.js) | `QuotationRoute` initial screen | `POST /api/quotation/get`, `POST api/quotation/pdfGenerate`, `POST api/sendSms/quotation`, `DELETE /api/quotation/:id`, `Linking.openURL` | `platformApi`, `ContextAPI`, `Header`, `Linking`, `Swipeout` (unused JSX) | **Unmounted** (`QuotationRoute`) |
| **View Quotation (`ViewQuotation`)** | In-process screen module | [src/screens/Main-Content/Quotations/ViewQuotation/index.js](./src/screens/Main-Content/Quotations/ViewQuotation/index.js) | Tap quotation row in `Quotations` | Renders customer info, multi-vehicle carousel + pricing table, PDF generation/open (`POST api/quotation/pdfGenerate`), SMS (`POST api/sendSms/quotation`), `Follow-up` link | `platformApi`, `Imageupload`, `Table`, `Linking`, `moment` | **Unmounted** (`QuotationRoute`) |
| **Wizard Step 1 (`CustomerDetailsForm`)** | In-process screen module | [src/screens/Main-Content/Quotations/AddQuotation/CustomerDetailsForm/index.js](./src/screens/Main-Content/Quotations/AddQuotation/CustomerDetailsForm/index.js) | `+` FAB in `Quotations` | Requests Android `CAMERA` perm, calls `GET api/customer/phone/:phone` & `GET /api/user/currentUser`, mutates `singleData` -> `Select Vehicle Form` | `platformApi`, `PermissionsAndroid` (`granted` bug), `DatePicker`, `Imageupload` | **Unmounted** (`QuotationRoute`) |
| **Image Uploader (`imageupload`)** | In-process UI component | [src/screens/Main-Content/Quotations/AddQuotation/CustomerDetailsForm/imageupload.js](./src/screens/Main-Content/Quotations/AddQuotation/CustomerDetailsForm/imageupload.js) | Rendered by `CustomerDetailsForm` & `ViewQuotation` | Launches `ImagePicker.launchCamera` or `launchImageLibrary` -> returns local image URI via `onImageTaken` | `react-native-image-picker`, `PermissionsAndroid`, `react-native-elements` | **Unmounted** (`QuotationRoute`) |
| **Wizard Step 2 (`SelectVehicleForm`)** | In-process screen module | [src/screens/Main-Content/Quotations/AddQuotation/SelectVehicleForm/index.js](./src/screens/Main-Content/Quotations/AddQuotation/SelectVehicleForm/index.js) | From `CustomerDetailsForm` | Calls `GET /api/manufacturer` & `GET /api/vehicleMaster/man/:id`, filters `AVAILABLE` + category, initializes `priceTable` -> `Pricing Form` | `platformApi`, `Dropdown`, `FlatList` | **Unmounted** (`QuotationRoute`) |
| **Wizard Step 3 (`PricingForm`)** | In-process screen module | [src/screens/Main-Content/Quotations/AddQuotation/PricingForm/index.js](./src/screens/Main-Content/Quotations/AddQuotation/PricingForm/index.js) | From `SelectVehicleForm` | Color image carousel, insurance checkboxes (`1+5`, `5+5`, `1+5 ZD`, `5+5 ZD`), computes `On-Road Price` -> `Lead Data Form` | `Table`, `CheckBox`, `Card` | **Unmounted** (`QuotationRoute`) |
| **Wizard Step 4 (`LeadDataForm`)** | In-process screen module | [src/screens/Main-Content/Quotations/AddQuotation/LeadDataForm/index.js](./src/screens/Main-Content/Quotations/AddQuotation/LeadDataForm/index.js) | From `PricingForm` | Collects `Branch`, `Enquiry Type`, `Lead Source`, `Schedule`, `Remarks` -> `POST /api/idGenerate/quotation` -> `POST /api/quotation` (`FormData`) -> `pdfGenerate` -> `sendSms` | `platformApi`, `ContextAPI`, `Dropdown`, `DatePicker`, `Linking`, `moment` | **Unmounted** (`QuotationRoute`) |

### 6.6 Booking Register Stub Screens (**Verified**)

| Component Name | Type | File Path | Entry / Trigger | Inputs -> Outputs / Behavior | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Booking Register List (`BookingRegister`)** | In-process screen stub | [src/screens/Main-Content/BookingRegister/index.js](./src/screens/Main-Content/BookingRegister/index.js) | Drawer item `Booking Register` | Empty `ScrollView` (API calls commented out) + `+` button navigating to `VehicleDetailForm1` | **Stub** |
| **Vehicle Details Form I** | In-process screen stub | [VehicleDetailForm1/index.js](./src/screens/Main-Content/BookingRegister/AddBookingRegister/VehicleDetailForm1/index.js) | From `BookingRegister` `+` button | Title + `Click Here To Proceed` button -> `VehicleDetailForm2` | **Stub** |
| **Vehicle Details Form II** | In-process screen stub | [VehicleDetailForm2/index.js](./src/screens/Main-Content/BookingRegister/AddBookingRegister/VehicleDetailForm2/index.js) | From `VehicleDetailForm1` | Title + `Click Here To Proceed` button -> `ObservationForm` | **Stub** |
| **Observation Form** | In-process screen stub | [ObservationForm/index.js](./src/screens/Main-Content/BookingRegister/AddBookingRegister/ObservationForm/index.js) | From `VehicleDetailForm2` | Title + `Click Here To Proceed` button -> `JobDetailsForm` | **Stub** |
| **Job Details Form** | In-process screen stub | [JobDetailsForm/index.js](./src/screens/Main-Content/BookingRegister/AddBookingRegister/JobDetailsForm/index.js) | From `ObservationForm` | Title + `Submit` button -> navigates back to `JobOrder` (no data saved) | **Stub** |

### 6.7 Native Hosts, Debug Bridges, Tests & External Services (**Verified**)

| Component Name | Accurate Type | Key Paths | Role & Deployment Boundary | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Android Native App Host** | Native Application Shell (APK) | [MainApplication.java](./android/app/src/main/java/com/autoinn/MainApplication.java), [MainActivity.java](./android/app/src/main/java/com/autoinn/MainActivity.java), [AndroidManifest.xml](./android/app/src/main/AndroidManifest.xml), [android/app/build.gradle](./android/app/build.gradle) | Initializes `SoLoader`, React Native packages (`PackageList`), and Flipper (debug only); launches `"autoinn"` JS root (`com.autoinn`) | **Verified** |
| **Android Debug Flipper Bridge** | Debug-only native plugin | [ReactNativeFlipper.java](./android/app/src/debug/java/com/autoinn/ReactNativeFlipper.java), [src/debug/AndroidManifest.xml](./android/app/src/debug/AndroidManifest.xml) | Attaches Network, Layout, Databases, SharedPreferences, CrashReporter, and Fresco plugins in `BuildConfig.DEBUG` only; sets `usesCleartextTraffic="true"` | **Verified (Debug only)** |
| **iOS Native App Host** | Native Application Shell (IPA) | [AppDelegate.m](./ios/autoinn/AppDelegate.m), [AppDelegate.h](./ios/autoinn/AppDelegate.h), [main.m](./ios/autoinn/main.m), [Info.plist](./ios/autoinn/Info.plist), [ios/Podfile](./ios/Podfile) | Creates `RCTBridge` and `RCTRootView` for `"autoinn"`; switches between Metro (`DEBUG`) and `main.jsbundle` (`Release`); initializes Flipper under `FB_SONARKIT_ENABLED` | **Verified** |
| **iOS tvOS Template Target** | Unused template native target | [ios/autoinn-tvOS/Info.plist](./ios/autoinn-tvOS/Info.plist), [ios/Podfile](./ios/Podfile#L30-L36) | Default React Native CLI template target (`org.reactjs.native.example.autoinn-tvOS`); no tvOS-specific JS code | **Supporting / Template artifact** |
| **Automated Test Suites** | Test components (JS & XCTest) | [__tests__/App-test.js](./__tests__/App-test.js), [ios/autoinnTests/autoinnTests.m](./ios/autoinnTests/autoinnTests.m) | JS smoke render test + outdated iOS XCTest checking `"Welcome to React"` | **Verified (Not executed)** |
| **Static Assets & Icon Fonts** | Supporting bundle resources | [assets/](./assets), [android/app/src/main/assets/fonts/](./android/app/src/main/assets/fonts) | 5 PNG images (`splash.png`, `1bikeSub.png`, `icon.png`, `logo.png`, `user.png`) and 16 `react-native-vector-icons` `.ttf` fonts | **Verified** |
| **Autocloud Backend (`*.autocloud.in`)** | **External deployable service** (outside repo) | Referenced in [DomainSelection.js](./src/screens/Domain/DomainSelection.js#L35-L43), [src/api/index.js](./src/api/index.js#L16-L25) | Multi-tenant REST server handling auth, customers, vehicles, quotations, activities, PDF generation, and SMS dispatch | **Verified external dependency; internals Needs confirmation** |

### 6.8 Component Relationship Table (**Verified**)

| Caller / Source Component | Calls / Navigates / Uses | Target Component / Service | Mechanism / Protocol |
| :--- | :--- | :--- | :--- |
| Native Host (`MainActivity` / `AppDelegate`) | Mounts root component | [index.js](./index.js) -> [App.js](./App.js) | React Native Bridge (`AppRegistry`) |
| `App.js` -> `AppRouter` | Provides session state & root routes | `ContextAPI` + `splashScreen` / `Domain` / `Login` / `HomeScreen` | React Context + `@react-navigation/stack` |
| `splashScreen` & `DomainSelection` | Persists tenant URL & tests reachability | `AsyncStorage` + `*.autocloud.in` | Native bridge + HTTP `GET` (`axios`) |
| `Authentication`, `FollowUpListing`, `QuotationRoute` screens | Executes API requests | [src/api/index.js](./src/api/index.js) (`platformApi`) | Direct JS import -> HTTP/HTTPS (`axios` + `x-access-token`) |
| `HomeScreen` Drawer | Hosts top-level menus & Sign-Out | `Dashboard`, `FollowUpListing`, `BookingRegisterRoute`, `customDrawer` | `@react-navigation/drawer` |
| `Dashboard` & `FollowUpListing` | Attempts to open Quotations / Follow-Up 360 | `QuotationRoute` (`Quotations` / `Follow Up`) | `navigation.navigate(...)` (**Currently blocked — unmounted**) |
| `CustomerDetailsForm` & `ViewQuotation` | Captures / displays customer photo | `imageupload.js` -> `react-native-image-picker` | React props callback + native camera/gallery bridge |
| `Quotations`, `ViewQuotation`, `LeadDataForm` | Opens PDFs or triggers device phone dialer | OS Browser / OS Dialer | `Linking.openURL('https://...')` / `Linking.openURL('tel:...')` |
| `BookingRegister` | Steps through 4 stub forms | `VehicleDetailForm1` -> `VehicleDetailForm2` -> `ObservationForm` -> `JobDetailsForm` | `@react-navigation/stack` |

---

## 7. Architecture and Complete System Diagrams

> **Reading Guide**: Every diagram below uses plain Mermaid syntax so it renders cleanly in GitHub, VS Code, and Markdown viewers, followed immediately by **point-wise explanations** and supporting file citations.

### 7.0 Complete App Screen Flow & User Navigation Flowchart (**Verified**)

This top-level flowchart shows every screen in the app and how a user moves from app launch to each feature.

```mermaid
flowchart TD
    Launch(["App Launch: index.js -> App.js"]) --> Splash["Splash Screen"]
    Splash -->|"No saved domain or unreachable"| Domain["Domain Selection: *.autocloud.in"]
    Domain -->|"Valid allowlisted domain saved"| Login["Login Screen"]
    Splash -->|"Domain valid, token missing or invalid"| Login
    Splash -->|"Domain valid and currentUser succeeds"| Drawer["Home Drawer Navigator"]

    Login -->|"Tap Forgot Password"| Forgot["Forgot Password Screen"]
    Forgot -->|"Deep link with token"| Reset["Reset Password Screen"]
    Reset -->|"Password updated"| Login
    Login -->|"Login success"| Drawer

    Drawer -->|"Menu item 1"| Dash["Dashboard Screen"]
    Drawer -->|"Menu item 2"| FollowList["Follow Up Listing Screen"]
    Drawer -->|"Menu item 3"| BookList["Booking Register List - Stub"]
    Drawer -->|"Signout"| Domain

    BookList -->|"Tap Plus button"| V1["Vehicle Detail Form 1 - Stub"]
    V1 --> V2["Vehicle Detail Form 2 - Stub"]
    V2 --> Obs["Observation Form - Stub"]
    Obs --> Job["Job Details Form - Stub"]
    Job -->|"Submit"| BookList

    Drawer -.->|"COMMENTED OUT in HomeScreen:40"| QuotRoute["QuotationRoute Stack - Unmounted"]
    Dash -.->|"Blocked while unmounted"| QuotRoute
    FollowList -.->|"Blocked while unmounted"| QuotRoute

    QuotRoute --> QuotList["Quotations List"]
    QuotList -->|"Tap row"| ViewQuot["View Quotation"]
    QuotList -->|"Tap Plus button"| CustForm["1. Customer Details Form"]
    CustForm --> VehForm["2. Select Vehicle Form"]
    VehForm --> PriceForm["3. Pricing Form"]
    PriceForm --> LeadForm["4. Lead Data Form"]
    LeadForm -->|"Submit + PDF + SMS"| QuotList

    QuotRoute --> Follow360["Customer Follow-Up 360"]
    Follow360 -->|"File icon"| NewAct["New Walk-In Activity"]
    Follow360 -->|"Envelope icon"| MsgList["SMS History"]
    MsgList -->|"Create New SMS"| CreateSMS["Create SMS Screen"]
    Follow360 -->|"Modify"| ActInfo["Activity Info & Edit"]
    ActInfo -->|"View PDF"| PdfView["In-App PDF View"]
```

- **How to read this flowchart**:
  - **Solid arrows (`-->`)**: Active, wired navigation paths in [AppRouter.js](./src/routes/AppRouter.js), [HomeScreen/index.js](./src/routes/HomeScreen/index.js), and [BookingRegisterRoute/index.js](./src/routes/BookingRegisterRoute/index.js).
  - **Dashed arrows (`-.->`)**: Paths to `QuotationRoute` ([QuotationRoute/index.js](./src/routes/QuotationRoute/index.js)) that exist in code but are **unreachable at runtime** because `<Drawer.Screen name="Quotations" ... />` is commented out in [HomeScreen/index.js:40](./src/routes/HomeScreen/index.js#L40).
  - **Stub label**: All 5 Booking Register screens currently navigate without saving or calling APIs ([BookingRegister/index.js](./src/screens/Main-Content/BookingRegister/index.js)).

---

### 7.1 System Context Diagram (**Verified** / **Inferred**)

```mermaid
flowchart LR
    User["Dealership Sales Executive"]
    App["AutoInn Mobile App - React Native 0.63.4"]
    Storage["Device AsyncStorage - domainName and token"]
    DeviceHW["Device Camera, Gallery, Dialer, Browser"]
    Backend["Autocloud Backend API - workspace.autocloud.in"]
    PDFHost["Remote PDF Storage - Inferred External"]
    SMSGW["Downstream SMS Gateway - Inferred External"]

    User -->|"Touches UI and enters form data"| App
    App <-->|"Reads and writes local keys"| Storage
    App -->|"Opens Camera, Gallery, tel, or PDF URL"| DeviceHW
    App <-->|"HTTP/HTTPS JSON and FormData with x-access-token"| Backend
    Backend -->|"Generates and stores PDFs"| PDFHost
    Backend -->|"Sends quotation and follow-up SMS"| SMSGW
    DeviceHW -->|"Downloads or opens PDF URL"| PDFHost
```

- **Key Connections Explained**:
  - **User -> App**: Sales executive enters tenant domain, credentials, customer info, and vehicle choices.
  - **App <-> AsyncStorage**: Saves `domainName` and `token` locally via `@react-native-community/async-storage` ([src/api/index.js](./src/api/index.js#L4-L16)).
  - **App -> Device Hardware/OS**: Launches camera/gallery ([imageupload.js](./src/screens/Main-Content/Quotations/AddQuotation/CustomerDetailsForm/imageupload.js#L42,L75)), opens phone dialer (`tel:` / `telprompt:`), and opens PDF links via `Linking.openURL` ([Quotations/index.js](./src/screens/Main-Content/Quotations/index.js#L289,L375)).
  - **App <-> Backend**: All REST calls go through `axios` (`platformApi`) to `<workspace>.autocloud.in` ([DomainSelection.js](./src/screens/Domain/DomainSelection.js#L35-L45)).
  - **Inferred External Nodes**: `PDFHost` and `SMSGW` are inferred from backend responses (`pdfWithBrochure.data.Location`) and SMS endpoints (`/api/sendSms/quotation`, `/api/sendsms/all`).

---

### 7.2 Complete Component & Module Architecture Diagram (**Verified**)

```mermaid
flowchart TD
    Native["Native Host: MainActivity.java and AppDelegate.m"] --> Entry["JS Entry: index.js and App.js"]
    Entry --> Router["AppRouter.js: Root Stack and ContextAPI Provider"]
    Router --> Context["ContextAPI: loginCredintials state"]

    Router --> Splash["splashScreen.js"]
    Router --> Domain["DomainSelection.js"]
    Router --> Login["Authentication/index.js"]
    Router --> Forgot["forgotPassword.js"]
    Router --> Reset["resetPassword.js"]
    Router --> Home["HomeScreen/index.js: Drawer Navigator"]

    Home --> DrawerUI["customDrawer.js"]
    Home --> Dash["Dashboard/index.js"]
    Home --> FollowList["FollowUpListing/index.js"]
    Home --> BookRoute["BookingRegisterRoute: 5 Stub Screens"]
    Home -.->|"Commented out at line 40"| QuotRoute["QuotationRoute: 12 Unmounted Screens"]

    Dash --> Header["components/Header/index.js"]
    FollowList --> Header
    BookRoute --> Header

    Splash --> Api["src/api/index.js: platformApi axios client"]
    Domain --> Api
    Login --> Api
    Forgot --> Api
    Reset --> Api
    FollowList --> Api
    QuotRoute --> Api
    Api <--> Async["AsyncStorage: domainName and token"]
```

- **Key Architecture Points**:
  - **Single Root Provider**: [AppRouter.js](./src/routes/AppRouter.js#L14-L16) holds `loginCredintials` in `React.useState({})` and shares it via `ContextAPI.Provider`.
  - **Shared UI**: `Dashboard`, `FollowUpListing`, and `BookingRegister` all reuse [src/components/Header/index.js](./src/components/Header/index.js) to open the Drawer.
  - **Central Networking**: All active and unmounted API screens import `platformApi` from [src/api/index.js](./src/api/index.js).

---

### 7.3 Deployment & Process Boundary Diagram (**Verified**)

```mermaid
flowchart LR
    subgraph Device["Mobile Device: Android APK or iOS IPA"]
        NativeLayer["Native Layer: Java or Obj-C + JSC Engine"]
        JSBundle["JS Bundle: index.js and src modules"]
        LocalKV["Device Storage: AsyncStorage"]
        Flipper["Flipper Debug Plugins: Debug builds only"]
        NativeLayer <-->|"React Native Bridge"| JSBundle
        JSBundle <-->|"AsyncStorage Bridge"| LocalKV
        NativeLayer -.->|"Enabled when DEBUG"| Flipper
    end

    subgraph DevHost["Developer Machine - Local Dev Only"]
        Metro["Metro Bundler on port 8081"]
        FlipperDesktop["Flipper Desktop App"]
    end

    subgraph Remote["Remote Dealership Server - External"]
        Autocloud["*.autocloud.in REST Backend"]
    end

    Metro -.->|"Serves JS bundle in Debug"| NativeLayer
    Flipper -.->|"Inspects network and layout"| FlipperDesktop
    JSBundle -->|"HTTP or HTTPS via axios"| Autocloud
```

- **Key Boundary Points**:
  - **What runs on the device**: Native Android/iOS host + JavaScriptCore (`JSC`, since Hermes is `false` in [android/app/build.gradle:81](./android/app/build.gradle#L81)) + JS bundle (`index.android.bundle` / `main.jsbundle` in Release).
  - **What runs only in Debug**: Metro Bundler (`:8081`) and Flipper plugins ([ReactNativeFlipper.java](./android/app/src/debug/java/com/autoinn/ReactNativeFlipper.java), [AppDelegate.m](./ios/autoinn/AppDelegate.m#L7-L32)).
  - **What runs remotely**: The entire `*.autocloud.in` backend (outside this repository).

---

### 7.4 End-to-End Sequence Diagrams (**Verified**)

#### Sequence A: App Startup, Domain Validation, and Login
```mermaid
sequenceDiagram
    participant U as User
    participant App as App.js
    participant Splash as splashScreen.js
    participant AS as AsyncStorage
    participant API as platformApi
    participant Auth as Authentication
    participant Srv as Autocloud Server

    App->>AS: setItem token = 'a' (Bug overwrites real token)
    App->>Splash: Open initialRouteName splashScreen
    Splash->>AS: getItem domainName
    AS-->>Splash: Return domainName or null
    alt domainName missing or unreachable
        Splash->>U: Navigate to DomainSelection
        U->>API: Enter slug and tap Continue
        API->>Srv: GET http://slug.autocloud.in/
        Srv-->>API: 200 OK and domain in 3-item allowlist
        API->>AS: setItem domainName
        API->>Auth: Navigate to Login
    else domainName valid
        Note over Splash: Wait 1000ms timeout
        Splash->>API: GET /api/user/currentUser with x-access-token
        API->>Srv: Forward GET /api/user/currentUser
        alt Valid user session
            Srv-->>API: Status 200 with user profile
            Splash->>U: Save ContextAPI and open HomeScreen
        else Invalid or 'a' token
            Srv-->>API: Non-200 or error
            Splash->>Auth: Navigate to Login
        end
    end
    U->>Auth: Enter phone and password, tap Sign-In
    Auth->>Srv: POST /api/user/login
    Srv-->>Auth: Return token and user object
    Auth->>AS: setItem token
    Auth->>Srv: GET /api/user/currentUser
    Srv-->>Auth: Return profile, department, branch
    Auth->>U: Save ContextAPI and open HomeScreen
```

- **Step-by-Step Summary**:
  - **Files**: [App.js](./App.js#L11), [splashScreen.js](./src/screens/Domain/splashScreen.js#L11-L79), [DomainSelection.js](./src/screens/Domain/DomainSelection.js#L34-L58), [Authentication/index.js](./src/screens/Authentication/index.js#L84-L124).
  - **Key Takeaway**: Because `App.js:11` overwrites `'token'` with `'a'` on startup, auto-login on `splashScreen` sends `'a'` and falls back to `Login` unless that effect is removed.

#### Sequence B: 4-Step Quotation Creation, PDF Generation, and SMS Dispatch (Currently Unmounted)
```mermaid
sequenceDiagram
    participant U as User
    participant S1 as 1. CustomerDetailsForm
    participant S2 as 2. SelectVehicleForm
    participant S3 as 3. PricingForm
    participant S4 as 4. LeadDataForm
    participant Srv as Autocloud Server
    participant OS as Device Browser

    U->>S1: Enter 10-digit phone or tap search
    S1->>Srv: GET api/customer/phone/:phone
    Srv-->>S1: Return existing customer or empty
    U->>S1: Pick photo, fill details, tap CONTINUE
    S1->>Srv: GET /api/user/currentUser for executive ID
    S1->>S2: Navigate with mutable singleData

    S2->>Srv: GET /api/manufacturer and /api/vehicleMaster/man/:id
    Srv-->>S2: Return available models and prices
    U->>S2: Select 1+ vehicles and tap CONTINUE
    S2->>S3: Build priceTable and navigate

    U->>S3: Check insurance tiers
    Note over S3: Recalculate On-Road Price rows locally
    U->>S3: Tap CONTINUE
    S3->>S4: Save vehicle insuranceType and navigate

    U->>S4: Fill Branch, Enquiry Type, Lead Source, Remarks and SUBMIT
    S4->>Srv: POST /api/idGenerate/quotation
    Srv-->>S4: Return QuotationId and customerId
    S4->>Srv: POST /api/quotation with FormData photo and finalData
    Srv-->>S4: Return created quotation ID
    S4->>Srv: POST api/quotation/pdfGenerate
    Srv-->>S4: Return brochure and non-brochure PDF URLs
    U->>S4: Choose Send Via SMS or Print PDF
    alt Send Via SMS
        S4->>Srv: POST api/sendSms/quotation
        Srv-->>S4: Show success alert
    else Print PDF
        S4->>OS: Linking.openURL with PDF Location
    end
```

- **Step-by-Step Summary**:
  - **Files**: [CustomerDetailsForm](./src/screens/Main-Content/Quotations/AddQuotation/CustomerDetailsForm/index.js), [SelectVehicleForm](./src/screens/Main-Content/Quotations/AddQuotation/SelectVehicleForm/index.js), [PricingForm](./src/screens/Main-Content/Quotations/AddQuotation/PricingForm/index.js), [LeadDataForm](./src/screens/Main-Content/Quotations/AddQuotation/LeadDataForm/index.js).
  - **Key Takeaway**: Four sequential screens share one mutable `singleData` object via navigation params before `LeadDataForm` executes a 3-to-4-step backend API chain (`idGenerate` -> `quotation` -> `pdfGenerate` -> optional `sendSms`).

---

### 7.5 Data-Flow Diagram (**Verified**)

```mermaid
flowchart LR
    Input["1. User Inputs: Phone, Name, Photo, Vehicles, Insurance, Remarks"]
    Mut["2. Mutable Route Params: route.params.params.singleData"]
    Ctx["3. ContextAPI: branch and employeeId"]
    Ser["4. FormData Builder: Strip UI keys + JSON finalData + photo"]
    Net["5. Axios Client: Injects x-access-token header"]
    Srv["6. Autocloud Backend: Stores quotation and builds PDFs"]
    Out["7. Outputs: PDF URLs, SMS alert, List refresh"]

    Input --> Mut
    Ctx -->|"Adds executive and branch"| Mut
    Mut --> Ser
    Ser --> Net
    Net -->|"POST /api/quotation"| Srv
    Srv -->|"Returns Locations and status"| Out
```

- **Data Transformations Explained**:
  - **Input -> Route Params**: Each form screen writes fields directly onto `dataProps.singleData` ([CustomerDetailsForm:180-228](./src/screens/Main-Content/Quotations/AddQuotation/CustomerDetailsForm/index.js#L180-L228)).
  - **Cleanup -> Serialization**: Before POSTing, `LeadDataForm` sets UI-only fields (`image`, `insuranceSelected`, `priceTable`, `selectedModels`, `checkedColor`, `vehicleColor`) to `undefined` and stringifies the rest into `finalData` ([LeadDataForm:291-320](./src/screens/Main-Content/Quotations/AddQuotation/LeadDataForm/index.js#L291-L320)).

---

### 7.6 Activity & SMS Status Mapping (**Verified**)

Observed in [FollowUp/index.js](./src/screens/Main-Content/Quotations/FollowUp/index.js#L256-L300):

```mermaid
stateDiagram-v2
    state "Booking Verification Status" as Booking {
        [*] --> PENDING: Default from backend
        PENDING --> ACCEPTED: Supervisor approves
        PENDING --> REJECTED: Supervisor rejects
    }
    state "SMS Delivery Status" as SMS {
        [*] --> NotDelivered: Sent to gateway
        NotDelivered --> DELIVRD: Gateway delivery receipt
    }
```

- **Status Mapping Rules in UI**:
  - **Booking Status** ([FollowUp/index.js:281-291](./src/screens/Main-Content/Quotations/FollowUp/index.js#L281-L291)): `PENDING` -> `"Verf. Pending"` (orange `#F7A43E`); `ACCEPTED` -> `"Verf. Approved"` (green `#59CD84`); any other value -> `"Verf. Rejected"` (red `#ED4A50`).
  - **SMS Status** ([FollowUp/index.js:292-295](./src/screens/Main-Content/Quotations/FollowUp/index.js#L292-L295)): `DELIVRD` -> `"Delivered"` (green); otherwise `"Not Delivered"` (red).
  - **Enquiry Temperature** (static enum values, not a transition): `Cold` (blue `#9DCDE1`), `Warm` (orange `#F7A43E`), `Hot` or default (red `#ED4A50`).

---

## 8. Detailed Component and Workflow Walkthroughs

### 8.1 `src/api/index.js` — Networking Layer & Initialization (**Verified**)
- **Location**: [src/api/index.js](./src/api/index.js#L1-L53)
- **Exports**: `platformApi` (Axios instance), `setAccessToken`, `getAccessToken`, `baseUrl`.
- **How Initialization Works**:
  1. An immediately invoked async function (`getvalue()`, lines 12–50) runs once when the module is first imported.
  2. If `baseUrl` is falsy, it reads `AsyncStorage.getItem('domainName')`, stores it in `baseUrl`, and creates `platformApi = axios.create(...)`.
  3. **Request Interceptor** (lines 26–33): Reads `'token'` via `getAccessToken()` before every request and sets `config.headers['x-access-token'] = token`.
  4. **Response Interceptor** (lines 34–37): Returns `config` on success, and `(error) => {}` on failure.
- **3 Critical Bugs in This File**:
  - **Bug 1 — Unbounded Recursion / Stack Overflow**: Both `if (!baseUrl)` (line 43) and `else` (line 45) call `getvalue()` again with no delay or exit condition. Once `baseUrl` becomes truthy, the `else` branch calls `getvalue()` synchronously without `await`, risking `RangeError: Maximum call stack size exceeded`.
  - **Bug 2 — Swallowed HTTP Errors**: Because `(error) => {}` returns `undefined` instead of `Promise.reject(error)`, failed API calls resolve into `.then()` with `result === undefined`, causing `TypeError: Cannot read property 'data' of undefined` across screens (e.g., [FollowUpListing/index.js:162](./src/screens/Main-Content/FollowUpListing/index.js#L162), [LeadDataForm/index.js:154](./src/screens/Main-Content/Quotations/AddQuotation/LeadDataForm/index.js#L154)).
  - **Bug 3 — Startup Race & Stale Domain**: `platformApi` is `undefined` until `AsyncStorage` resolves (`splashScreen.js:75-78` works around this with a 1000ms `setTimeout`), and switching domains in `DomainSelection` does not re-initialize `platformApi` in the same session.

### 8.2 `AppRouter.js`, `HomeScreen/index.js`, and `QuotationRoute/index.js` — Navigation Tree (**Verified**)
- **Root Stack (`AppRouter.js`)**:
  - Owns `{loginCredintials, setLoginCredintials}` inside `ContextAPI.Provider` ([lines 14–16](./src/routes/AppRouter.js#L14-L16)).
  - Registers 6 screens: `splashScreen` (initial), `Domain`, `Forgetpassword`, `ResetPassword`, `Login`, `HomeScreen`.
- **Drawer (`HomeScreen/index.js`)**:
  - Mounts `Dashboard` (initial), `Follow up`, and `Booking Register`.
  - **Disabled Route**: `<Drawer.Screen name="Quotations" component={QuotationRoute} />` is commented out at [line 40](./src/routes/HomeScreen/index.js#L40).
  - **Impact**: `navigation.navigate('Quotations')` in [Dashboard/index.js:51](./src/screens/Dashboard/index.js#L51) and `navigation.navigate('Follow Up', ...)` in [FollowUpListing/index.js:226](./src/screens/Main-Content/FollowUpListing/index.js#L226) point to unregistered route names.

### 8.3 Quotation Creation Wizard (`CustomerDetailsForm` -> `SelectVehicleForm` -> `PricingForm` -> `LeadDataForm`) (**Verified**)
- **State Passing Pattern**:
  - `Quotations/index.js:143-149` passes a mutable object `dataProps = {dataSource, singleData: {view: false}, setDataSource}` through `route.params.params`.
  - Each step mutates `dataProps.singleData` directly and forwards `dataProps` to the next screen.
  - Read-only `dataProps.singleData.view` branches still exist inside the wizard screens alongside the dedicated `ViewQuotation` screen.
- **Step 1 — Customer Deduplication** ([CustomerDetailsForm/index.js:203-225](./src/screens/Main-Content/Quotations/AddQuotation/CustomerDetailsForm/index.js#L203-L225)):
  - If phone lookup matched an existing customer (`customer.contacts[0].phone === phone`): sets `singleData.customer = customer.id` and `singleData.phone = null`.
  - Otherwise: sets `singleData.phone = phone`, `singleData.customer = null`, `name`, `locality`, and `gender`.
- **Step 2 & 3 — Pricing Calculation** ([PricingForm/index.js:119-180](./src/screens/Main-Content/Quotations/AddQuotation/PricingForm/index.js#L119-L180)):
  - Base `onRoad` = `showroomPrice + roadTax + registrationFee + warrantyPrice + handlingCharges`.
  - Each checked insurance tier (`1+5`, `5+5`, `1+5 ZD`, `5+5 ZD`) adds `{type, amount, onRoad: onRoad + amount}` to `vehicle[index].insuranceType`.
- **Step 4 — Multipart Submission & Side Effects** ([LeadDataForm/index.js:277-348](./src/screens/Main-Content/Quotations/AddQuotation/LeadDataForm/index.js#L277-L348)):
  - Strips temporary UI keys (`image`, `insuranceSelected`, `priceTable`, `selectedModels`, `checkedColor`, `vehicleColor`).
  - Calls `POST /api/idGenerate/quotation` -> gets `QuotationId` (and `customerId` if new customer).
  - Sends `FormData` (`photo` file + `finalData` JSON string) to `POST /api/quotation`.
  - Triggers `POST api/quotation/pdfGenerate` and prompts user to `Cancel`, `Send Via SMS`, or `Print PDF`.

### 8.4 Follow-Up 360 & Communication (`FollowUp`, `NewActivity`, `ActivityView`, `Messages`, `CreateSMS`) (**Verified**)
- **On Mount (`FollowUp/index.js`)** triggers 3 API calls:
  1. `GET /api/customer/phone-no/:phone` -> loads `customers` array (carousel arrows switch profiles).
  2. `POST /api/activity/customers` (`{limit: 20, offset: 0, ids}`) -> loads timeline cards.
  3. `POST /api/customer/merge` (`{limit: 20, offset: 0, ids}`) -> loads `purchasedVehicle` and `quotation` arrays.
- **On Details Tab / Vehicle Switch**: Fetches `GET /api/vehicle/:id` ([FollowUp/index.js:215-230](./src/screens/Main-Content/Quotations/FollowUp/index.js#L215-L230)).
- **On Pull-to-Refresh**: Calls `POST /api/activity/` (`{limit: 20, offset: 0, id: customer}`) ([lines 236–254](./src/screens/Main-Content/Quotations/FollowUp/index.js#L236-L254)).

---

## 9. API and Interface Reference

> [!NOTE]
> No OpenAPI/Swagger, GraphQL, or protobuf schemas exist in this repository. All HTTP endpoints below are **Verified** from client call sites in `src/`. All requests via `platformApi` send base URL `AsyncStorage('domainName')` and header `x-access-token: <token>` (when truthy), with `content-Type: application/json` unless overridden. Server-side validation, status codes beyond `data.code === 200` / `response.code === 200`, and exact error payloads are **Needs confirmation** (backend not in repo).

### 9.1 HTTP Endpoints Consumed by Client (**Verified**)

| Method & Path | Purpose | Implementation File & Line | Request Payload / Params | Expected Response Shape (from Client Code) |
| :--- | :--- | :--- | :--- | :--- |
| `GET <domainName>` | Check saved workspace reachability | [splashScreen.js](./src/screens/Domain/splashScreen.js#L15-L18), [DomainSelection.js](./src/screens/Domain/DomainSelection.js#L17-L20) | Full URL `http://<slug>.autocloud.in/` | `result.status == 200` |
| `POST /api/user/login` | Authenticate user with phone & password | [Authentication/index.js](./src/screens/Authentication/index.js#L86-L92) | `{phone, password}` | `data.code===200`, `response.code===200`, `response.data.{token, user.department}` |
| `GET /api/user/currentUser` | Fetch logged-in user profile, branch, department | [splashScreen.js](./src/screens/Domain/splashScreen.js#L37), [Authentication](./src/screens/Authentication/index.js#L59,L94), [CustomerDetailsForm](./src/screens/Main-Content/Quotations/AddQuotation/CustomerDetailsForm/index.js#L193) | Header `x-access-token` | `response.data.{id, profile, profile.department, profilePicture, user}` |
| `POST /api/user/sendForgotPassword` | Trigger password reset SMS with deep link | [forgotPassword.js](./src/screens/Authentication/forgotPassword.js#L18) | `{phone, mobileLink}` | `data.code === 200` |
| `POST /api/user/checkForgotPassword` | Verify password reset token | [resetPassword.js](./src/screens/Authentication/resetPassword.js#L13) | `{token}` | `response.data.id` |
| `POST /api/user/updatePassword` | Update user password | [resetPassword.js](./src/screens/Authentication/resetPassword.js#L42) | `{password, id}` | `data.code === 200`, `response.code === 200` |
| `POST /api/customer/unique/phone` | List/search unique customer follow-ups | [FollowUpListing/index.js](./src/screens/Main-Content/FollowUpListing/index.js#L158) | `{page, size, branch, searchString, filter: {}}` | `response.data.customers[]` (`quotationId`, `name`, `phone`, `scheduleDate`, `scheduleTime`) |
| `GET api/customer/phone/:phone` | Lookup customer by phone during quotation creation | [CustomerDetailsForm](./src/screens/Main-Content/Quotations/AddQuotation/CustomerDetailsForm/index.js#L242) | Path param `phone` | `response.data[0]` (`id`, `name`, `gender`, `address.locality`, `contacts`) |
| `GET /api/customer/phone-no/:phone` | Fetch all customer records matching phone | [FollowUp/index.js](./src/screens/Main-Content/Quotations/FollowUp/index.js#L145) | Path param `phone` | `response.data.customers[]` |
| `POST /api/customer/merge` | Fetch merged purchased vehicles & quotations | [FollowUp/index.js](./src/screens/Main-Content/Quotations/FollowUp/index.js#L174) | `{limit: 20, offset: 0, ids: customersId}` | `response.data.{purchasedVehicle[], quotation[]}` |
| `GET /api/customer/smsHistory/:id` | Fetch SMS log for customer | [Messages/index.js](./src/screens/Main-Content/Quotations/FollowUp/Messages/index.js#L82,L98) | Path param `customerId` | `response.data[]` (`id`, `smsDeliveredTime`, `smsText`) |
| `POST /api/quotation/get` | List/search quotations for branch | [Quotations/index.js](./src/screens/Main-Content/Quotations/index.js#L169) | `{reverse: true, page, size, branch, searchString, filter: {}}` | `response.data.Quotation[]` |
| `POST /api/idGenerate/quotation` | Generate next quotation/customer IDs | [LeadDataForm/index.js](./src/screens/Main-Content/Quotations/AddQuotation/LeadDataForm/index.js#L299) | Empty body | `response.data.{QuotationId, customerId}` |
| `POST /api/quotation` | Create new quotation with optional photo | [LeadDataForm/index.js](./src/screens/Main-Content/Quotations/AddQuotation/LeadDataForm/index.js#L323) | `multipart/form-data`: `photo` (file), `finalData` (JSON string) | `response.data` (created quotation with `id`, `quotationId`, etc.) |
| `POST api/quotation/pdfGenerate` | Generate quotation PDFs (with/without brochure) | [Quotations](./src/screens/Main-Content/Quotations/index.js#L252), [ViewQuotation](./src/screens/Main-Content/Quotations/ViewQuotation/index.js#L270), [LeadDataForm](./src/screens/Main-Content/Quotations/AddQuotation/LeadDataForm/index.js#L171) | `{id}` | `response.pdfWithBrochure.data.Location`, `response.pdfWithoutBrochure.data.Location` |
| `DELETE /api/quotation/:id` | Delete a quotation | [Quotations](./src/screens/Main-Content/Quotations/index.js#L409), [LeadDataForm](./src/screens/Main-Content/Quotations/AddQuotation/LeadDataForm/index.js#L351) | Path param `id` | `data.code === 200`, `response.code === 200` |
| `GET /api/manufacturer` | List vehicle manufacturers | [SelectVehicleForm](./src/screens/Main-Content/Quotations/AddQuotation/SelectVehicleForm/index.js#L54) | None | `response.data[]` (`id`, `name`) |
| `GET /api/vehicleMaster/man/:id` | List vehicle models for manufacturer | [SelectVehicleForm](./src/screens/Main-Content/Quotations/AddQuotation/SelectVehicleForm/index.js#L166) | Path param `manufacturerId` | `response.data[]` (`vehicleStatus`, `category`, `price[]`, `image[]`, `modelCode`, `modelName`) |
| `GET /api/vehicle/:id` | Get purchased vehicle details | [FollowUp/index.js](./src/screens/Main-Content/Quotations/FollowUp/index.js#L218) | Path param `purchasedVehicleId` | `response.data` (`color`, `vehicle`, `registerNo`, `dateOfSale`) |
| `POST /api/activity/customers` | Fetch activities for multiple customer IDs | [FollowUp/index.js](./src/screens/Main-Content/Quotations/FollowUp/index.js#L156) | `{limit: 20, offset: 0, ids: customersId}` | `response.data[]` |
| `POST /api/activity/` | Refresh activities for single customer | [FollowUp/index.js](./src/screens/Main-Content/Quotations/FollowUp/index.js#L239) | `{limit: 20, offset: 0, id: customerId}` | `response.data[]` |
| `POST /api/activity/create` | Create walk-in activity | [NewActivity/index.js](./src/screens/Main-Content/Quotations/FollowUp/NewActivity/index.js#L88) | `{customerId, remarks, followUpDate, followUpTime, interactionType, enquiryType}` | `data.code === 200`, `response.code === 200` |
| `PUT /api/activity/:id` | Update existing activity | [ActivityView/index.js](./src/screens/Main-Content/Quotations/FollowUp/ActivityView/index.js#L216) | Mutated `data` object with `scheduleDate`, `scheduleTime`, `enquiryType`, `remarks` | `data.code === 200`, `response.code === 200` |
| `POST api/sendSms/quotation` | Send quotation PDF links via SMS | [Quotations](./src/screens/Main-Content/Quotations/index.js#L239), [ViewQuotation](./src/screens/Main-Content/Quotations/ViewQuotation/index.js#L252), [LeadDataForm](./src/screens/Main-Content/Quotations/AddQuotation/LeadDataForm/index.js#L153) | `{cname, qtno, vname[], slex, linkWithoutBrochure, link, phone, dlr}` | `data.code === 200` |
| `POST /api/sendsms/all` | Send custom follow-up SMS | [CreateSMS/index.js](./src/screens/Main-Content/Quotations/FollowUp/Messages/CreateSMS/index.js#L101) | `{smsData: {phoneNo, customerId, template, followUpDate, followUpTime}}` | `data.code === 200`, `response.code === 200` |

*Commented-out endpoints in `BookingRegister/index.js`*: `GET /api/quotation`, `POST /api/quotation/search` (lines 87, 137).

### 9.2 Deep Links, Device URLs, and Navigation Screens (**Verified**)
- **Deep Links**: [Authentication/index.js:26-45](./src/screens/Authentication/index.js#L26-L45) registers `Linking.addEventListener('url', ...)` and checks `Linking.getInitialURL()`, expecting `path === 'Forgetpassword'` with `queryParams.token`. However, no custom URL scheme (`CFBundleURLTypes` in `Info.plist` or `intent-filter` in `AndroidManifest.xml`) is configured in the native projects, and `Linking.parse` is an invalid Expo API call.
- **Outbound Device URLs**: `Linking.openURL(Location)` for generated PDFs, and `Linking.openURL('tel:' + phoneNumber)` (Android) / `Linking.openURL('telprompt:' + phoneNumber)` (iOS) in [Quotations/index.js:370-375](./src/screens/Main-Content/Quotations/index.js#L370-L375).

---

## 10. Data Model, Storage, and Lifecycle

> [!NOTE]
> There is **no database or ORM** in this repository. All domain entities below are **Inferred from client UI rendering and API payloads** in `src/`.

### Local Persistence (**Verified**)
1. **`AsyncStorage` Keys**:
   - `domainName`: String URL (e.g., `http://test.autocloud.in/`), written by `DomainSelection.js`, read by `src/api/index.js`, `splashScreen.js`, `DomainSelection.js`, and deleted by `customDrawer.js` on Signout.
   - `token`: Auth token string, written by `App.js` (`'a'`) and `setAccessToken` in `Authentication/index.js`, read by `src/api/index.js` (`x-access-token` header), `splashScreen.js`, `Authentication/index.js`, `forgotPassword.js`, and deleted by `customDrawer.js` on Signout.
2. **In-Memory React State**:
   - `ContextAPI` (`loginCredintials`): Populated on login/splash from `/api/user/currentUser`, holding `employeeId`, `employeeName`, `profilePicture`, `department`, and `branch` (note: `Quotations` and `FollowUpListing` access `loginCredintials.branch.id` as an object, while `LeadDataForm` calls `loginCredintials.branch.map(...)` as an array — an unresolved shape mismatch).

### Domain Entity Relationship Diagram (**Inferred from API Payloads**)

```mermaid
erDiagram
    USER ||--o{ QUOTATION : "creates (executive)"
    BRANCH ||--o{ QUOTATION : "belongs to"
    CUSTOMER ||--o{ QUOTATION : "receives"
    CUSTOMER ||--o{ ACTIVITY : "has timeline"
    CUSTOMER ||--o{ SMS_LOG : "receives"
    CUSTOMER ||--o{ PURCHASED_VEHICLE : "owns"
    MANUFACTURER ||--o{ VEHICLE_MASTER : "produces"
    VEHICLE_MASTER ||--o{ QUOTATION_VEHICLE : "quoted in"
    QUOTATION ||--|{ QUOTATION_VEHICLE : "contains"
    QUOTATION ||--o| ACTIVITY : "linked to"
    BOOKING ||--o| ACTIVITY : "linked to"
    SMS_LOG ||--o| ACTIVITY : "linked to"
```

### Core Entity Fields Observed in Code (**Verified** from Property Access)
- **Customer**: `id`, `customerId`, `name`, `customerType`, `gender` (`Male`/`Female`), `dateOfBirth`, `contacts[{phone}]`, `address.locality`.
- **Quotation**: `id`, `quotationId`, `customer` (or `proCustomer`), `quotationPhone`, `branch{id, name}`, `executive{id, phone, profile.employeeName}`, `vehicle[{vehicleDetail, price, insuranceType[{type, amount, onRoad}], color}]`, `enquiryType` (`Hot`/`Warm`/`Cold`), `leadSource`, `testDriveTaken` (boolean), `expectedDateOfPurchase`, `scheduleDate`, `scheduleTime`, `remarks`, `image`, `pdfWithBrochure`, `pdfWithOutBrochure`, `sms[]`.
- **VehicleMaster**: `id`, `modelCode`, `modelName`, `category` (`SCOOTER`/`MOTORCYCLE`), `vehicleStatus` (`AVAILABLE`), `manufacturer{id, name}`, `image[{id, url, color}]`, `price[{showroomPrice, roadTax, warrantyPrice, registrationFee, handlingCharges, insurance1plus5, insurance5plus5, insurance1plus5ZD, insurance5plus5ZD}]`.
- **Activity**: `id`, `activityId`, `createdAt`, `scheduleDateAndTime`, `interactionType`, `enquiryType`, `remarks`, `quotation`, `booking` (`bookingId`, `bookingStatus`: `PENDING`/`ACCEPTED`/other, `authentication.{digital, beforeVerification, afterVerification}`, `vehicle`, `color`), `sms` (`phone`, `smsStatus`: `DELIVRD`/other, `smsDeliveredTime`, `smsText`), `callId`.

---

## 11. Configuration and Environment Reference

### Application & Build Configuration (**Verified**)
There are **no `.env` files or `process.env` reads** in JavaScript source code. Configuration lives in native build files and hardcoded JS constants:

| Setting / Constant | Purpose | Default / Current Value | Placeholder / Prod Requirement | Where Read / Defined |
| :--- | :--- | :--- | :--- | :--- |
| Allowed Workspaces | Tenant domain allowlist | `test.autocloud.in`, `pacer.autocloud.in`, `nandiyamaha.autocloud.in` | Externalize to API or config | [DomainSelection.js](./src/screens/Domain/DomainSelection.js#L41-L43) |
| Workspace Scheme | Protocol prepended to tenant domain | `http://` | `https://` recommended | [DomainSelection.js](./src/screens/Domain/DomainSelection.js#L37,L45) |
| `AsyncStorage` `'domainName'` | Persisted tenant base URL | `null` (until selected) | `https://<tenant>.autocloud.in/` | [src/api/index.js](./src/api/index.js#L16) |
| `AsyncStorage` `'token'` | Auth token (`x-access-token`) | Overwritten to `'a'` in `App.js:11` | `<JWT_OR_ACCESS_TOKEN>` | [App.js](./App.js#L11), [src/api/index.js](./src/api/index.js#L5) |
| `RCT_METRO_PORT` | Metro packager port for Xcode build scripts | `8081` | `8081` | [project.pbxproj](./ios/autoinn.xcodeproj/project.pbxproj#L436,L455) |
| Android `applicationId` / SDKs | Android package & SDK targets | `com.autoinn`, min `16`, compile/target `29` | `<your.org.autoinn>` | [android/build.gradle](./android/build.gradle#L4-L9), [android/app/build.gradle](./android/app/build.gradle#L131-L137) |
| Android `enableHermes` / `enableProguardInReleaseBuilds` | JS engine & Java shrinking | `false` / `false` | `true` for prod optimization | [android/app/build.gradle](./android/app/build.gradle#L81,L99) |
| Android `FLIPPER_VERSION` | Flipper debug SDK version | `0.54.0` | N/A (debug only) | [gradle.properties](./android/gradle.properties#L28) |
| iOS `PRODUCT_BUNDLE_IDENTIFIER` | Xcode bundle identifier | `org.reactjs.native.example.$(PRODUCT_NAME:rfc1034identifier)` | `<com.yourorg.autoinn>` | [project.pbxproj](./ios/autoinn.xcodeproj/project.pbxproj#L527) |
| iOS `NSAppTransportSecurity` | Allows arbitrary HTTP loads | `NSAllowsArbitraryLoads: true` | Restrict to HTTPS domains in prod | [Info.plist](./ios/autoinn/Info.plist#L27-L39) |
| Android Debug Cleartext | Allows HTTP in debug builds only | `android:usesCleartextTraffic="true"` | Missing in `main/AndroidManifest.xml` | [src/debug/AndroidManifest.xml](./android/app/src/debug/AndroidManifest.xml#L8) |

### Environment & Platform Comparison (**Verified**)

| Aspect | Debug (Local Dev) | Release Build | Android vs. iOS Differences |
| :--- | :--- | :--- | :--- |
| **JS Bundle** | Served live from Metro (`localhost:8081`) | Bundled into APK (`bundleInRelease: true`) / `main.jsbundle` in iOS | `AppDelegate.m:51-55` switches via `#if DEBUG` |
| **Flipper** | Enabled (`MainApplication.java` + `AppDelegate.m`) | Stripped (`debugImplementation` / `FB_SONARKIT_ENABLED`) | Android uses `ReactNativeFlipper.java`; iOS uses `Podfile` `use_flipper!` |
| **HTTP Cleartext** | Allowed on both (Android debug manifest + iOS ATS) | **Blocked on Android API 28+**; allowed on iOS (`NSAllowsArbitraryLoads`) | Android `main/AndroidManifest.xml` lacks `usesCleartextTraffic` |
| **Phone Dialer** | `tel:<number>` (Android) vs `telprompt:<number>` (iOS) | Same | Explicit `Platform.OS === 'android'` check ([Quotations/index.js:370-374](./src/screens/Main-Content/Quotations/index.js#L370-L374)) |
| **Camera Permissions** | Android uses `PermissionsAndroid` (`CustomerDetailsForm`, `imageupload.js`) | Same | `PermissionsAndroid` is Android-only; iOS `Info.plist` lacks `NSCameraUsageDescription` & `NSPhotoLibraryUsageDescription` |

---

## 12. Third-Party Integrations and Data Sent

### 12.1 Analytics, Crash Reporting, Monitoring, and Attribution Audit (**Verified**)
Inspected areas: [package.json](./package.json), [package-lock.json](./package-lock.json), all files under [src/](./src), [android/](./android), and [ios/](./ios).

| Category / Tool | Classification | Evidence & Notes |
| :--- | :--- | :--- |
| **Adobe Analytics** | **Not found in inspected repository areas** | Zero references in `package.json`, `src/`, `android/`, or `ios/`. |
| **Firebase Analytics / Google Analytics / Amplitude / Mixpanel / Segment** | **Not found in inspected repository areas** | Zero references in `package.json`, `src/`, `android/`, or `ios/`. |
| **Firebase Crashlytics / Sentry / Bugsnag** | **Not found in inspected repository areas** | Zero production crash SDKs. (Only debug-only `CrashReporterPlugin` inside [ReactNativeFlipper.java](./android/app/src/debug/java/com/autoinn/ReactNativeFlipper.java#L13,L36) for local Flipper debugging.) |
| **Datadog / New Relic / OpenTelemetry** | **Not found in inspected repository areas** | Zero references. Debug logging uses `console.log` and Flipper network/inspector plugins. |
| **AppsFlyer / Adjust / Branch** | **Not found in inspected repository areas** | Zero references. |
| **Expo SDKs (`expo-secure-store`, `expo-image-picker`, `expo-permissions`, `expo-linking`)** | **Comments / Invalid leftover calls only** | Commented imports in [customDrawer.js:11](./src/routes/HomeScreen/customDrawer.js#L11), [Authentication/index.js:4](./src/screens/Authentication/index.js#L4), [imageupload.js:14,16](./src/screens/Main-Content/Quotations/AddQuotation/CustomerDetailsForm/imageupload.js#L14); invalid calls to `Linking.parse` / `Linking.makeUrl` remain in `Authentication/index.js:28` and `forgotPassword.js:16`. |

### 12.2 External Services & Cloud Integrations Used via Backend (**Verified** / **Inferred**)

1. **Autocloud Multi-Tenant Backend (`*.autocloud.in`)** — **Actively used (Required)**
   - **What it is**: The external dealership management backend platform hosting customer, vehicle, quotation, activity, and user APIs for each tenant subdomain (`test`, `pacer`, `nandiyamaha`).
   - **How this project uses it**: Every authenticated screen calls `platformApi` (`axios`) with `x-access-token`. Transmits credentials (`phone`, `password`), customer PII (`name`, `phone`, `gender`, `locality`, customer `photo` image upload), vehicle selections, and SMS payloads.
   - **Failure / Timeout / Offline behavior**: No Axios timeout configured (uses Axios default `0`/no timeout); response error interceptor in [src/api/index.js:36](./src/api/index.js#L36) silently swallows errors; no retry queue or offline persistence.

2. **Backend SMS Dispatch & PDF Generation/Hosting** — **Actively used (in Quotation & Follow-Up flows; Inferred external providers)**
   - **What it is**: Server-side endpoints that generate quotation PDFs (hosted at a returned `Location` URL, normalized with `https://` in [Quotations/index.js:260-272](./src/screens/Main-Content/Quotations/index.js#L260-L272)) and dispatch SMS messages via an external SMS gateway.
   - **How this project uses it**: `POST api/quotation/pdfGenerate` sends `{id}`; `POST api/sendSms/quotation` sends `{cname, qtno, vname, slex, linkWithoutBrochure, link, phone, dlr}`; `POST /api/sendsms/all` sends `{smsData: {phoneNo, customerId, template, followUpDate, followUpTime}}`.
   - **Consent & Privacy**: No explicit SMS opt-in or camera privacy consent dialog is implemented beyond Android's OS `CAMERA` permission prompt.

---

## 13. Security and Privacy

### Implemented Safeguards (**Verified**)
- Token-based authentication header (`x-access-token`) attached via Axios request interceptor ([src/api/index.js:26-33](./src/api/index.js#L26-L33)).
- Password inputs use `secureTextEntry` ([Authentication/index.js:160](./src/screens/Authentication/index.js#L160), [resetPassword.js:71,96](./src/screens/Authentication/resetPassword.js#L71)).
- Android `android:allowBackup="false"` in [AndroidManifest.xml:11](./android/app/src/main/AndroidManifest.xml#L11) prevents ADB backup of app storage.
- `DomainSelection.js:41-43` restricts workspaces to 3 explicit domains (`test`, `pacer`, `nandiyamaha` `.autocloud.in`).

### Gaps, Vulnerabilities, and Unverified Areas (**Verified**)
1. **Cleartext HTTP Traffic**: `DomainSelection.js:37,45` connects over `http://` (unencrypted), exposing `phone`, `password`, `x-access-token`, and customer PII on the network. iOS [Info.plist:29-30](./ios/autoinn/Info.plist#L29-L30) disables App Transport Security globally (`NSAllowsArbitraryLoads: true`).
2. **Unencrypted Token Storage**: Auth tokens are stored in plain `AsyncStorage` rather than Keychain/Keystore (`expo-secure-store` is commented out).
3. **Hardcoded Token Overwrite Bug**: `App.js:11` sets `'token'` to `'a'` on every launch.
4. **Release Signing Misconfiguration**: [android/app/build.gradle:161](./android/app/build.gradle#L161) configures `release` build type with `signingConfig signingConfigs.debug` using the public `android/app/debug.keystore` (`storePassword 'android'`). **Needs confirmation** whether production releases use a separate CI/local keystore.
5. **Debug Permissions Leak / Missing iOS Usage Descriptions**: `Info.plist:40-41` has an empty `<key>NSLocationWhenInUseUsageDescription</key>` and omits `NSCameraUsageDescription` / `NSPhotoLibraryUsageDescription` required by `react-native-image-picker` on iOS (which can crash on iOS camera/gallery access).
6. **No Client-Side Token Expiry Handling or Session Cleanup**: `Signout` removes `AsyncStorage` keys but leaves `loginCredintials` in `ContextAPI`.

---

## 14. Testing and Quality

> [!IMPORTANT]
> **Inspected vs. Executed**: All test files and lint configs were **inspected**, **none were executed** (`node_modules/` and `ios/Pods/` are not present).

### Test Inventory (**Verified**)
1. **Jest Smoke Test**: [__tests__/App-test.js](./__tests__/App-test.js)
   - Uses `react-test-renderer` (`16.13.1`) and Jest (`^25.1.0`, preset `react-native`).
   - Single test: `it('renders correctly', () => { renderer.create(<App />); })`.
   - **Coverage Gap**: Zero unit tests for `src/api/index.js`, forms, pricing math, validation, or navigation; no mocks for native modules (`AsyncStorage`, `react-native-gesture-handler`, `react-native-image-picker`, `react-native-view-pdf`).
2. **iOS Native XCTest**: [ios/autoinnTests/autoinnTests.m](./ios/autoinnTests/autoinnTests.m)
   - Default React Native template test `testRendersWelcomeScreen` looking for accessibility label `"Welcome to React"` — **will fail against the actual app** because AutoInn renders `splashScreen` / `AUTOCLOUD`, not the RN welcome screen.
3. **tvOS Test Target**: `autoinn-tvOSTests` exists in `ios/` as an unused RN template artifact.

### Linting, Formatting, and Static Analysis (**Verified**)
- **ESLint**: [.eslintrc.js](./.eslintrc.js) extends `@react-native-community`. (Code inspection shows inconsistent formatting in newer files like `FollowUpListing/index.js` and `BookingRegister/index.js` which use double quotes and omit semicolons, diverging from `.prettierrc.js` `singleQuote: true`).
- **Prettier**: [.prettierrc.js](./.prettierrc.js) (`bracketSpacing: false`, `jsxBracketSameLine: true`, `singleQuote: true`, `trailingComma: 'all'`).
- **Flow**: [.flowconfig](./.flowconfig) (`^0.122.0`) is present from the RN template, but no files in `src/` include `// @flow` or Flow types, and `flow-bin` is not in `package.json`.
- **CI Checks**: **Not found** in repository (no `.github/`, `.gitlab-ci.yml`, `Jenkinsfile`, `fastlane/`, etc.).

---

## 15. Build, Release, Deployment, and Operations

- **Android Build & Packaging** ([android/build.gradle](./android/build.gradle), [android/app/build.gradle](./android/app/build.gradle)):
  - Uses **Gradle 6.2** and Android Gradle Plugin **3.5.3**.
  - `react.gradle` bundles JS into `index.android.bundle` for Release (`bundleInRelease: true` default).
  - **Hermes**, **ProGuard**, and **ABI splits** are all `false`.
  - **Warning**: `release` build type currently signs using `signingConfigs.debug` ([line 161](./android/app/build.gradle#L161)).
- **iOS Build & Packaging** ([ios/Podfile](./ios/Podfile), [autoinn.xcscheme](./ios/autoinn.xcodeproj/xcshareddata/xcschemes/autoinn.xcscheme)):
  - Xcode `autoinn` scheme + CocoaPods (`use_flipper!`).
  - Release archives bundle `main.jsbundle`; bundle ID is still template `org.reactjs.native.example.$(PRODUCT_NAME:rfc1034identifier)`.
- **Deployment / CI/CD / Infra / Monitoring**: **Not found in repository** (no `.github/`, Fastlane, Docker, or CodePush).
- **Logging & Diagnostics**: `console.log` calls across `src/` plus Flipper plugins (`Network`, `CrashReporter`, `Layout`, `SharedPreferences`, `Databases`, `Fresco`) in Debug builds only.

---

## 16. Performance, Reliability, and Scaling

No benchmarks exist in the repository; the following are **code-based observations** (**Verified**):

1. **Critical CPU/Memory Hazard in `src/api/index.js`**: The infinite recursion in `getvalue()` ([lines 13–49](./src/api/index.js#L13-L49)) continuously polls `AsyncStorage` until `baseUrl` is set, and then recurses without awaiting on `else { getvalue(); }`.
2. **Pagination Bug & Non-Virtualized Lists**:
   - `Quotations/index.js:134` and `FollowUpListing/index.js:127` fetch `size: 50` items using a `<ScrollView>` + `.map(...)` rather than `<FlatList>`, rendering all items eagerly without windowing/virtualization and without an `onEndReached` pagination trigger (only `tempPage = 2` on pull-to-refresh!).
3. **Unnecessary Re-Fetches & Render-Time Side Effects**:
   - `Quotations/index.js` and `FollowUpListing/index.js` have two `useEffect` hooks calling `setPrimaryData()` on initial mount (`useEffect(..., [])` AND `useEffect(..., [page, search])`), triggering **duplicate API requests** on screen mount!
   - `Authentication/index.js:38-45` registers `Linking.addEventListener` inside an inline IIFE during every component render rather than inside `useEffect`, leaking listeners on re-renders.
4. **No Request Cancellation, Timeouts, or Retries**: No `AbortController` / `axios.CancelToken`, no timeout configuration, and no offline queue.

---

## 17. Troubleshooting

> Commands below marked **Inferred** have not been executed in this environment.

| Symptom | Likely Cause | Diagnostics | Resolution (Label) |
| :--- | :--- | :--- | :--- |
| **App logs out / fails `currentUser` on every restart** | [App.js:11](./App.js#L11) hardcodes `AsyncStorage.setItem('token', 'a')` on mount | Inspect `App.js` lines 8–19 or Flipper `SharedPreferences` | **Verified cause**: Remove the test `useEffect` in `App.js` that writes `'a'` to `'token'`. |
| **Tapping `Quotations` card on Dashboard or item in `Follow up` does nothing** | `<Drawer.Screen name="Quotations" component={QuotationRoute} />` is commented out at [HomeScreen/index.js:40](./src/routes/HomeScreen/index.js#L40) | Check `HomeScreen/index.js` line 40 | **Verified cause**: Uncomment `<Drawer.Screen name="Quotations" component={QuotationRoute} />` (or register `Follow Up` in an active navigator). |
| **App freezes or throws stack overflow after domain is selected** | Unbounded recursive `getvalue()` loop in [src/api/index.js:13-49](./src/api/index.js#L13-L49) | Inspect `src/api/index.js` lines 12–50 and Metro console logs | **Verified cause**: Replace the recursive IIFE with an explicit async initializer + `axios.interceptors.request` reading `AsyncStorage` or cached token/domain. |
| **API calls silently fail / throw `Cannot read property 'data' of undefined`** | Error interceptor `(error) => {}` swallows errors in [src/api/index.js:36](./src/api/index.js#L36) | Check `src/api/index.js:34-37` and Flipper Network plugin | **Verified cause**: Return `Promise.reject(error)` in the Axios response error interceptor and add `.catch()` handlers. |
| **Login spinner spins forever on wrong password** | `setLoading(false)` is missing in the `else` branch of `loginAction` ([Authentication/index.js:117-121](./src/screens/Authentication/index.js#L117-L121)) | Check `Authentication/index.js` lines 85–123 | **Verified cause**: Call `setLoading(false)` on non-200 responses and in `.catch()`. |
| **Workspace rejected on `DomainSelection` even if valid** | Domain allowlist hardcoded to `test`, `pacer`, `nandiyamaha` over `http://` ([DomainSelection.js:37-44](./src/screens/Domain/DomainSelection.js#L37-L44)) | Check input slug and `DomainSelection.js:35-45` | **Verified cause**: Update allowlist or validate purely via backend health endpoint; in Android Release builds, ensure HTTPS or `usesCleartextTraffic`. |
| **Crash when opening `CustomerDetailsForm`** | `PermissionsAndroid.request` result stored in `grand`, but line 130 checks undeclared `granted` ([CustomerDetailsForm/index.js:118-130](./src/screens/Main-Content/Quotations/AddQuotation/CustomerDetailsForm/index.js#L118-L130)) | Inspect RedBox error `ReferenceError: Can't find variable: granted` | **Verified cause**: Rename `grand` to `granted` and guard with `Platform.OS === 'android'`. |
| **Forgot Password / Deep Link Reset crashes** | `Linking.parse` / `Linking.makeUrl` are Expo methods not available on RN `Linking` ([Authentication/index.js:28](./src/screens/Authentication/index.js#L28), [forgotPassword.js:16](./src/screens/Authentication/forgotPassword.js#L16)) | Inspect crash stack on `Forgetpassword` button press or URL open | **Verified cause**: Replace with standard RN `Linking` URL parsing and add native URL schemes. |
| **In-app `PdfView` fails to load PDF** | `FileReader.readAsDataURL(props.route.params.uri)` receives a URL string instead of a `Blob`/`File` ([PdfView/index.js:36-46](./src/screens/Main-Content/Quotations/FollowUp/ActivityView/PdfView/index.js#L36-L46)) | Check `PdfView/index.js` | **Verified cause**: Pass `resource={props.route.params.uri}` with `resourceType="url"` to `<PDFView>`. |

---

## 18. Limitations, Risks, and Open Questions

### Confirmed Limitations & Incomplete Work (**Verified**)
- **Booking Register is a non-functional stub**: All 4 wizard forms and the listing screen have no API integration or form fields ([BookingRegister/index.js](./src/screens/Main-Content/BookingRegister/index.js)).
- **Quotation Module is disconnected from Navigation**: `QuotationRoute` is commented out in [HomeScreen/index.js:40](./src/routes/HomeScreen/index.js#L40).
- **Incomplete Controls**: Phone icon in [FollowUp/index.js:389-394](./src/screens/Main-Content/Quotations/FollowUp/index.js#L389-L394) and `"Link Quotation"` text (line 678) have no click handlers; `Swipeout` in `Quotations/index.js` is defined but not rendered.
- **No Automated Test Coverage**: Only a template `App-test.js` and outdated `autoinnTests.m` exist.

### Code-Inferred Risks (**Inferred from Code**)
- **`branch` Data Shape Mismatch**: `Quotations/index.js:164` and `FollowUpListing/index.js:153` read `loginCredintials.branch.id` (object), whereas `LeadDataForm/index.js:99` calls `loginCredintials.branch.map(...)` (array). One of these will throw a `TypeError` depending on what `/api/user/currentUser` actually returns.
- **Unresolved `Platform` / `Permissions` Gaps on iOS**: `PermissionsAndroid` is called unconditionally on mount in `CustomerDetailsForm`, and `Info.plist` lacks camera/photo usage descriptions.
- **Single-Commit Prototype State**: `react-native-material-dropdown` depends on an unpinned `git+https://` repo, and dependencies from 2020 (`react-native@0.63.4`, `axios@0.21.0`) may fail to build on modern Xcode/Android Studio without upgrades.

### Open Questions Requiring Author Confirmation (**Needs confirmation**)
1. What is the actual shape of `response.data.profile.department` / `branch` returned by `GET /api/user/currentUser` (object vs. array)?
2. Why was `QuotationRoute` commented out in `HomeScreen/index.js` — was the app being narrowed to Follow-Up/Booking Register, or was it temporarily disabled during Booking Register work?
3. What is the backend stack behind `*.autocloud.in` (e.g., Node/Express/MongoDB or SQL), and which SMS/cloud storage providers does it wrap?
4. Was `App.js:11` (`AsyncStorage.setItem('token', 'a')`) left over from local testing?

---

## 19. Interview Preparation and Revision Guide

### 19.1 Project Explanation Narratives (Point-Wise for Easy Learning)

> [!NOTE]
> Repository facts are filled in below. Personal contribution, design rationale, challenges faced, and business metrics **cannot** be inferred from code and are marked with `[FILL IN: ...]` prompts.

- **30-Second Introduction**:
  - **What it is**: AutoInn (`AUTOCLOUD` in the UI) is a **React Native 0.63** mobile CRM app for **two-wheeler automotive dealerships** (Android & iOS).
  - **How it works**: Connects to a multi-tenant backend (`*.autocloud.in`) using tenant domain selection + phone/password auth.
  - **Core value**: Lets sales executives track follow-ups, build multi-vehicle on-road quotations with insurance options, generate PDFs, and send quotation/follow-up SMS directly from the showroom floor.

- **2-Minute Project Walkthrough**:
  1. **App Shell & Startup**: Single React Native JS codebase with native Android/iOS shells; `AppRouter` provides `ContextAPI` (user profile & branch) and starts at `splashScreen`.
  2. **Tenant & Auth**: `splashScreen` checks `AsyncStorage` for `domainName` (validated on `DomainSelection` against `.autocloud.in`) and verifies the session via `GET /api/user/currentUser`.
  3. **Main Navigation**: `HomeScreen` Drawer hosts `Dashboard`, `Follow up`, `Booking Register` (UI stub), and `QuotationRoute` (12 screens, currently commented out at `HomeScreen:40`).
  4. **Quotation Wizard**: 4 steps — `CustomerDetailsForm` (phone lookup + photo) -> `SelectVehicleForm` (manufacturer/category filter) -> `PricingForm` (4 insurance tiers -> On-Road price) -> `LeadDataForm` (multipart `FormData` upload -> server PDF -> SMS/print).
  5. **Customer Follow-Up 360**: `FollowUp` combines customer profiles, purchased vehicles, quotation history, walk-in activity logging, and SMS history.
  6. **Your Role**: `[FILL IN: My specific role was ... and the modules I personally built/owned were ...]`

- **5-Minute Technical Walkthrough (Talking Order)**:
  1. **Bootstrap**: Native entry (`index.js`, `App.js` with `MenuProvider`).
  2. **Networking**: `src/api/index.js` (`axios` `platformApi` instance + `x-access-token` request interceptor + `AsyncStorage`).
  3. **Routing**: `AppRouter` Root Stack -> `HomeScreen` Drawer -> nested `QuotationRoute` / `BookingRegisterRoute` Stacks.
  4. **Form State & Uploads**: Mutable `route.params.params.singleData` pattern across the 4-step wizard + `FormData` upload in `LeadDataForm`.
  5. **CRM Aggregation**: `FollowUp/index.js` orchestrates `/phone-no/:phone` -> `/activity/customers` + `/customer/merge`.
  6. **Technical Debt & Fixes**: Removing `App.js:11` `'token'='a'` bug, fixing `src/api/index.js` polling loop & swallowed error interceptor, re-mounting `QuotationRoute`, enabling HTTPS, and adding Jest tests.
  7. **Your Decisions**: `[FILL IN: Tradeoffs I encountered / debugging story / measurable outcome ...]`

- **Problem -> Approach -> Architecture -> Outcome**:
  - **Problem**: Dealership sales staff needed mobile access to customer leads, on-road pricing, quotation PDFs, and follow-up logs tied to their dealership tenant.
  - **Approach**: Built a cross-platform React Native client using React Navigation v5 (Stack + Drawer), Axios, `AsyncStorage`, and `react-native-elements`.
  - **Architecture**: Single-process RN client (`AppRouter` -> `ContextAPI` -> `platformApi`) communicating over REST with external `*.autocloud.in` tenant servers.
  - **Outcome**: `[FILL IN: Current release status, pilot dealership usage, or learnings from building/maintaining this codebase]`

### 19.2 Architecture Discussion (Talking Points)
- **System Boundaries**: Strictly a mobile client; PDF rendering/generation, SMS delivery, and multi-tenant isolation live on the `*.autocloud.in` backend.
- **Verified Tradeoffs**:
  - *Route-param mutation vs. centralized state*: Passing `singleData` through React Navigation `route.params` avoided Redux boilerplate for a 4-step wizard, at the cost of mutating objects in place and tightly coupling screens.
  - *REST `FormData` + server-side PDF generation vs. client-side PDF generation*: Keeps branding, brochure merging, and S3/storage URLs centralized on the server, while exposing the client to network latency (mitigated with a `"Generating PDF..."` overlay).
  - *`ScrollView` + `.map()` vs. `FlatList`*: Simpler to write for small pages (`size: 50`), but loses view recycling and infinite-scroll pagination (`onEndReached`) for large dealership datasets.
- **Failure Points & Fixes to Discuss in Interviews**:
  1. `src/api/index.js` recursive `getvalue()` + swallowed error interceptor (`(error) => {}`).
  2. `App.js` overwriting `'token'` with `'a'`.
  3. Unawaited `AsyncStorage.getItem('token')` in `splashScreen.js`, `Authentication/index.js`, and `forgotPassword.js`.
  4. `http://` cleartext transport & `NSAllowsArbitraryLoads: true`.

### 19.3 Project-Specific Interview Questions & Answer Outlines

1. **What problem does AutoInn solve?**
   - *Outline*: Mobile field-sales & CRM companion for two-wheeler dealerships (`AUTOCLOUD`), enabling tenant login, customer lookup, multi-vehicle quotation pricing with insurance tiers, PDF/SMS sharing, and follow-up activity tracking.
2. **How does the multi-tenant domain & authentication flow work?**
   - *Outline*: `splashScreen.js` checks `AsyncStorage('domainName')` -> if absent/unreachable, `DomainSelection.js` validates `<slug>.autocloud.in` against an allowlist (`test`, `pacer`, `nandiyamaha`) -> `Authentication/index.js` posts to `/api/user/login`, saves token via `setAccessToken`, calls `/api/user/currentUser`, and stores profile/branch in `ContextAPI`.
3. **Which file paths would you inspect to debug quotation creation or SMS sharing?**
   - *Outline*: Navigation in `src/routes/HomeScreen/index.js` & `src/routes/QuotationRoute/index.js`; wizard steps in `src/screens/Main-Content/Quotations/AddQuotation/{CustomerDetailsForm,SelectVehicleForm,PricingForm,LeadDataForm}/index.js`; list/actions in `src/screens/Main-Content/Quotations/index.js`; API wrapper in `src/api/index.js`.
4. **How are APIs secured and where does local data live?**
   - *Outline*: `platformApi` injects `x-access-token` from `AsyncStorage` via an Axios request interceptor (`src/api/index.js:26-33`). Only `domainName` and `token` persist locally in unencrypted `AsyncStorage`; user/branch metadata lives in React `ContextAPI` in memory. Highlight the `http://` cleartext gap and `App.js:11` token bug.
5. **Does the project use Adobe Analytics, Firebase Crashlytics, or other telemetry? What is the code evidence?**
   - *Outline*: **No.** Neither Adobe Analytics, Firebase Analytics/Crashlytics, Sentry, nor any production telemetry SDK is in `package.json`, `src/`, `android/`, or `ios/`. Only Facebook Flipper (`CrashReporterPlugin`, `NetworkFlipperPlugin`, etc.) is wired for **debug builds** (`ReactNativeFlipper.java` / `AppDelegate.m`).
6. **How are failures, retries, and offline behavior handled?**
   - *Outline*: Currently minimal/broken: no offline cache or retry queue; `src/api/index.js:36` swallows Axios response errors (`(error) => {}`), causing downstream `.then()` blocks to receive `undefined` or miss error alerts. Explain how you'd fix it (`Promise.reject(error)`, NetInfo offline banner, timeouts, and retry for idempotent GETs).
7. **How would you test, debug, and harden this app for production?**
   - *Outline*: Fix `App.js` & `src/api/index.js`; uncomment/mount `QuotationRoute` or align navigation; switch `DomainSelection` to HTTPS and remove `NSAllowsArbitraryLoads`; configure a real Android release keystore; add Jest + React Native Testing Library tests with mocked `AsyncStorage`/Axios; add Crashlytics/Sentry for release crash visibility.

**Personal Experience Fill-In Templates**:
- *Hardest bug I solved*: `[FILL IN: Describe bug, root cause, diagnostic tool (e.g., Flipper Network/React DevTools), and fix]`
- *Key design decision I made*: `[FILL IN: Why X was chosen over Y, tradeoffs, and what I'd change today]`
- *Impact / Metrics*: `[FILL IN: e.g., Number of dealership branches/users, time saved per quotation, or test/build improvements]`

### 19.4 "What to Inspect When Changing X" Quick Guide (**Verified**)

| Task | Files to Inspect First |
| :--- | :--- |
| **Change a navigation route / add a Drawer item** | [AppRouter.js](./src/routes/AppRouter.js), [HomeScreen/index.js](./src/routes/HomeScreen/index.js), [QuotationRoute/index.js](./src/routes/QuotationRoute/index.js), [BookingRegisterRoute/index.js](./src/routes/BookingRegisterRoute/index.js) |
| **Change API base URL, headers, or error handling** | [src/api/index.js](./src/api/index.js), [DomainSelection.js](./src/screens/Domain/DomainSelection.js), [splashScreen.js](./src/screens/Domain/splashScreen.js) |
| **Change Quotation wizard fields or pricing math** | [CustomerDetailsForm](./src/screens/Main-Content/Quotations/AddQuotation/CustomerDetailsForm/index.js), [SelectVehicleForm](./src/screens/Main-Content/Quotations/AddQuotation/SelectVehicleForm/index.js), [PricingForm](./src/screens/Main-Content/Quotations/AddQuotation/PricingForm/index.js), [LeadDataForm](./src/screens/Main-Content/Quotations/AddQuotation/LeadDataForm/index.js), [ViewQuotation](./src/screens/Main-Content/Quotations/ViewQuotation/index.js) |
| **Change Follow-Up timeline or SMS templates** | [FollowUpListing/index.js](./src/screens/Main-Content/FollowUpListing/index.js), [FollowUp/index.js](./src/screens/Main-Content/Quotations/FollowUp/index.js), [NewActivity](./src/screens/Main-Content/Quotations/FollowUp/NewActivity/index.js), [Messages](./src/screens/Main-Content/Quotations/FollowUp/Messages/index.js), [CreateSMS](./src/screens/Main-Content/Quotations/FollowUp/Messages/CreateSMS/index.js) |
| **Implement Booking Register** | [BookingRegister/index.js](./src/screens/Main-Content/BookingRegister/index.js), `AddBookingRegister/*` |
| **Change native permissions, icons, or release signing** | [AndroidManifest.xml](./android/app/src/main/AndroidManifest.xml), [android/app/build.gradle](./android/app/build.gradle), [ios/autoinn/Info.plist](./ios/autoinn/Info.plist), [ios/Podfile](./ios/Podfile) |

### 19.5 Revision Sheet & Pre-Interview Checklist
- **Workflow-to-File-Path Index**:
  - *Startup & Auth*: `App.js` -> `AppRouter.js` -> `splashScreen.js` -> `DomainSelection.js` -> `Authentication/index.js` -> `HomeScreen/index.js`
  - *Follow-Up List*: `FollowUpListing/index.js` (`POST /api/customer/unique/phone`)
  - *Quotation Creation*: `Quotations/index.js` -> `CustomerDetailsForm` -> `SelectVehicleForm` -> `PricingForm` -> `LeadDataForm` (`idGenerate` -> `POST /api/quotation` -> `pdfGenerate` -> `sendSms`)
  - *Follow-Up 360*: `FollowUp/index.js` -> `NewActivity` / `Messages` -> `CreateSMS` / `ActivityView` -> `PdfView`
- **Flashcards**:
  - *Q*: How does `platformApi` authenticate requests? *A*: Axios request interceptor reads `'token'` from `AsyncStorage` and sets `x-access-token` header (`src/api/index.js:26-33`).
  - *Q*: Why are `Quotations` and `Follow Up` unreachable right now? *A*: `<Drawer.Screen name="Quotations" component={QuotationRoute} />` is commented out in `src/routes/HomeScreen/index.js:40`.
  - *Q*: What insurance tiers exist in `PricingForm`? *A*: `1+5`, `5+5`, `1+5 ZD` (Zero Depreciation), `5+5 ZD`.
  - *Q*: Are analytics or Crashlytics enabled? *A*: No; only Flipper in debug builds (`ReactNativeFlipper.java` / `AppDelegate.m`).
- **Pre-Interview Checklist**:
  - [ ] Fill in personal contribution, backend stack details, and project outcome prompts above.
  - [ ] Be ready to walk through the 4-step quotation flow and the 3 major bugs (`App.js:11`, `src/api/index.js:13-49`, `HomeScreen/index.js:40`).
  - [ ] Review React Native Bridge, `AsyncStorage` vs. Keychain/Keystore, and `FlatList` vs. `ScrollView` tradeoffs.

---

## 20. Glossary and Source References

- **ATS (App Transport Security)**: iOS security policy requiring HTTPS by default unless overridden in `Info.plist`.
- **Autolinking**: React Native CLI mechanism (`native_modules.gradle` / `native_modules.rb`) that automatically links native dependencies from `package.json`.
- **CRM (Customer Relationship Management)**: System for tracking customer leads, interactions, quotations, and sales follow-ups.
- **Drawer Navigator / Stack Navigator**: `@react-navigation` navigation patterns providing a slide-out side menu and push/pop screen history.
- **Flipper**: Meta's extensible mobile debugging desktop app for inspecting network calls, layout, storage, and crashes in debug builds.
- **Hermes**: Lightweight JavaScript engine optimized for React Native Android (currently disabled in `android/app/build.gradle:81`).
- **JSC (JavaScriptCore)**: Default JavaScript engine used by React Native when Hermes is disabled.
- **Metro**: JavaScript bundler for React Native (`metro.config.js`).
- **ProGuard**: Android bytecode shrinker/obfuscator (currently disabled in `android/app/build.gradle:99`).
- **ZD (Zero Depreciation)**: Two-wheeler insurance add-on tier (`insurance1plus5ZD`, `insurance5plus5ZD`).

**Primary Source Files**:
- [package.json](./package.json) | [App.js](./App.js) | [index.js](./index.js) | [src/api/index.js](./src/api/index.js) | [src/ContextAPI/index.js](./src/ContextAPI/index.js)
- [AppRouter.js](./src/routes/AppRouter.js) | [HomeScreen/index.js](./src/routes/HomeScreen/index.js) | [QuotationRoute/index.js](./src/routes/QuotationRoute/index.js) | [BookingRegisterRoute/index.js](./src/routes/BookingRegisterRoute/index.js)
- [android/app/build.gradle](./android/app/build.gradle) | [ios/Podfile](./ios/Podfile) | [ios/autoinn/Info.plist](./ios/autoinn/Info.plist) | [__tests__/App-test.js](./__tests__/App-test.js)

---

## 21. What I Could Not Verify

1. **Runtime Execution, Tests, Lint, and Native Builds**: `node_modules/` and `ios/Pods/` are not installed in this checkout, so `npm test`, `npm run lint`, `react-native run-android`, and `react-native run-ios` were **not executed**.
2. **Backend Contracts & Server Behavior**: The `*.autocloud.in` backend code is outside this repository. Exact backend authentication/JWT structure, HTTP error codes, `branch` field shape on `/api/user/currentUser`, PDF storage provider, and SMS gateway vendor could not be verified.
3. **External Git Dependency Contents**: `react-native-material-dropdown` is referenced via `git+https://github.com/noway/react-native-material-dropdown.git` without `node_modules/` present locally, so its exact resolved implementation was not inspected.
4. **Production Release Signing & Distribution**: Whether release APKs/IPAs are signed out-of-band with a private keystore or Apple distribution profile outside git could not be verified.
