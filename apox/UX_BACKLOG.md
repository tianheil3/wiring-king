## 1. User Flow

#### EPIC-000-S1 As a new user, I want to register for an account using email/phone and password to gain access to the platform.
```mermaid
flowchart TD
A["User Accesses Registration Page"] --> B["User Enters Email or Phone"]
B --> C{"Input Valid"}
C -- "Yes" --> D["User Enters Password"]
D --> E["User Confirms Password"]
E --> F["User Clicks Register Button"]
F --> G{"Server Processes Registration"}
G -- "Success" --> H["System Creates Account"]
H --> I["System Logs User In"]
I --> J["Redirects to Dashboard"]
C -- "No" --> K["Displays Invalid Input Error"]
G -- "Email/Phone Exists" --> L["Displays Account Exists Error"]
G -- "Other Error" --> M["Displays Registration Failed Error"]
K --> B
L --> B
M --> B
```

#### EPIC-000-S2 As a registered user, I want to securely log in to my account to access my designs and features.
```mermaid
flowchart TD
A["User Accesses Login Page"] --> B["User Enters Email or Phone"]
B --> C["User Enters Password"]
C --> D["User Clicks Login Button"]
D --> E{"Server Verifies Credentials"}
E -- "Success" --> F["System Authenticates User"]
F --> G["System Logs User In"]
G --> H["Redirects to Dashboard"]
E -- "Invalid Credentials" --> I["Displays Invalid Login Error"]
E -- "Account Locked" --> J["Displays Account Locked Message"]
E -- "Other Error" --> K["Displays Login Failed Error"]
I --> B
J --> B
K --> B
```

#### EPIC-000-S3 As a user, I want to use third-party accounts e.g. WeChat, Google to log in to easily access the platform.
```mermaid
flowchart TD
A["User Accesses Login Page"] --> B["User Clicks Third Party Login Button"]
B --> C["Redirects to Third Party Authorization Page"]
C --> D["User Authorizes App"]
D --> E{"Third Party Returns Token"}
E -- "Success Token" --> F["System Validates Token"]
F --> G{"System Authenticates or Registers"}
G -- "Success" --> H["System Logs User In"]
H --> I["Redirects to Dashboard"]
E -- "Invalid Token" --> J["Displays Third Party Error"]
G -- "Registration Failure" --> K["Displays Registration Failed Error"]
J --> A
K --> A
```

#### EPIC-000-S4 As a user, I want to manage my profile information e.g. username, avatar, password to personalize my experience.
```mermaid
flowchart TD
A["User Navigates to Profile Settings"] --> B["Displays Current Profile Information"]
B --> C["User Edits Field e.g. Username Avatar Password"]
C --> D["User Clicks Save Button"]
D --> E{"Server Validates Input"}
E -- "Valid" --> F["Server Updates Profile"]
F --> G["Displays Update Success Message"]
E -- "Invalid Input" --> H["Displays Validation Error"]
F --> I{"Password Change"}
I -- "Yes" --> J["Requires Re login"]
I -- "No" --> G
H --> C
```

#### EPIC-001-S1 As an electrician/student/enthusiast, I want to view and manipulate circuit layouts in 3D to understand their physical arrangement intuitively.
```mermaid
flowchart TD
A["User Opens a Circuit Project"] --> B["System Loads 3D Circuit Layout"]
B --> C["Displays 3D Visualization of Circuit"]
C --> D["User Interacts with 3D View"]
D -- "Rotate or Zoom" --> E["System Renders New View"]
D -- "Select Component" --> F["System Highlights Component"]
F --> G["Displays Component Details"]
E --> D
G --> D
```

#### EPIC-001-S2 As a user, I want to place, connect, and configure electronic components in a 3D environment to build my circuit designs.
```mermaid
flowchart TD
A["User Enters 3D Design Mode"] --> B["User Selects Component from Library"]
B --> C["User Drags Component to Canvas"]
C --> D["User Places Component"]
D --> E["User Selects Connection Tool"]
E --> F["User Clicks First Component Pin"]
F --> G["User Clicks Second Component Pin"]
G --> H["System Draws Connection Wire"]
H --> I["User Configures Component Properties"]
I --> J["System Updates Component Model"]
J --> K["Displays Updated 3D Design"]
D --> L{"Placement Valid"}
L -- "No" --> M["Displays Placement Error"]
M --> C
```

#### EPIC-001-S3 As a user, I want to use gestures zoom, rotate, drag to navigate the 3D design space effortlessly to enhance my design experience.
```mermaid
flowchart TD
A["User is in 3D Design View"] --> B["User Performs Gesture Action"]
B -- "Pinch for Zoom" --> C["System Zooms 3D View"]
B -- "Two Finger Drag for Rotate" --> D["System Rotates 3D View"]
B -- "Single Finger Drag for Pan" --> E["System Pans 3D View"]
C --> F["Real time Rendering Update"]
D --> F
E --> F
F --> B
```

#### EPIC-001-S4 As a user, I want to manage different layers e.g. power, signal, ground within my 3D design to organize complex circuits effectively.
```mermaid
flowchart TD
A["User in 3D Design View"] --> B["User Accesses Layer Panel"]
B --> C["Displays List of Layers"]
C --> D["User Creates New Layer"]
C --> E["User Selects Existing Layer"]
D --> F["System Adds New Layer"]
E --> G["User Moves Component to Layer"]
G --> H["System Updates Component Layer"]
C --> I["User Toggles Layer Visibility"]
I --> J["System Shows or Hides Components on Layer"]
F --> C
H --> C
J --> C
```

#### EPIC-002-S1 As a user, I want to run a real-time simulation of my 3D circuit design to instantly verify its functionality and observe electrical behavior.
```mermaid
flowchart TD
A["User Completes 3D Circuit Design"] --> B["User Clicks Run Simulation Button"]
B --> C["System Prepares Simulation"]
C --> D{"Simulation Ready"}
D -- "Yes" --> E["System Starts Real time Simulation"]
E --> F["Displays Real time Electrical Parameters"]
E --> G["Visualizes Current Flow or Voltage Levels"]
F --> H["User Stops Simulation"]
G --> H
H --> I["Displays Final Simulation Results"]
D -- "No" --> J["Displays Simulation Setup Error"]
J --> A
```

#### EPIC-002-S2 As a user, I want to test my circuit under various predefined scenarios e.g. different input voltages, load conditions to understand its performance limits.
```mermaid
flowchart TD
A["User in Simulation Mode"] --> B["User Selects Predefined Scenario"]
B --> C{"Scenario Parameters Valid"}
C -- "Yes" --> D["System Configures Simulation Environment"]
D --> E["System Runs Simulation for Scenario"]
E --> F["Displays Performance Results for Scenario"]
C -- "No" --> G["Displays Invalid Scenario Error"]
F --> H["User Selects Another Scenario"]
H --> B
G --> B
```

#### EPIC-002-S3 As a user, I want to receive automatic fault diagnosis and suggestions when my circuit design has errors to quickly identify and correct problems.
```mermaid
flowchart TD
A["User Designs Circuit"] --> B["System Continuously Monitors Design"]
B --> C{"Error Detected"}
C -- "Yes" --> D["Highlights Faulty Components or Connections"]
D --> E["Displays Instant Fault Diagnosis Message"]
E --> F["Suggests Modifications or Solutions"]
F --> G["User Applies Suggested Fix"]
G --> H["System Re evaluates Design"]
H --> C
C -- "No" --> B
```

#### EPIC-002-S4 As a user, I want to generate a detailed performance analysis report e.g. voltage, current, power dissipation to evaluate and optimize my circuit design.
```mermaid
flowchart TD
A["User Completes Simulation"] --> B["User Clicks Generate Report Button"]
B --> C["System Compiles Simulation Data"]
C --> D{"Data Available"}
D -- "Yes" --> E["Generates Detailed Performance Report"]
E --> F["Displays Report in UI or as Downloadable File"]
D -- "No" --> G["Displays No Simulation Data Error"]
F --> H["User Views or Downloads Report"]
G --> A
```

#### EPIC-003-S1 As a user, I want to describe my circuit requirements using natural language voice or text so AI can automatically generate a preliminary circuit design for me.
```mermaid
flowchart TD
A["User Accesses AI Design Assistant"] --> B["User Selects Voice or Text Input"]
B -- "Voice" --> C["User Speaks Requirements"]
B -- "Text" --> D["User Types Requirements"]
C --> E["AI Transcribes Voice"]
D --> E["AI Processes Natural Language Input"]
E --> F{"Requirements Clear"}
F -- "Yes" --> G["AI Generates Preliminary Circuit Design"]
G --> H["Displays 3D Design in Editor"]
H --> I["User Reviews Generated Design"]
I --> J{"Accept Design"}
J -- "Yes" --> K["Design Saved to Project"]
J -- "No" --> L["User Refines Requirements"]
L --> E
F -- "No" --> M["AI Asks for Clarification"]
M --> C
M --> D
```

#### EPIC-003-S2 As a user, I want AI to recommend suitable electronic components based on my design context and goals to optimize my component selection.
```mermaid
flowchart TD
A["User Designing Circuit"] --> B["AI Monitors Design Context"]
B --> C{"Component Selection Needed"}
C -- "Yes" --> D["AI Analyzes Design Goals"]
D --> E["AI Recommends Components"]
E --> F["Displays Recommended Components"]
F --> G["User Selects Recommended Component"]
G --> H["System Adds Component to Design"]
C -- "No" --> B
```

#### EPIC-003-S3 As a user, I want AI to detect design errors in real-time and suggest modifications to prevent mistakes and improve learning efficiency.
```mermaid
flowchart TD
A["User is Designing Circuit"] --> B["AI Real time Monitors Design Actions"]
B --> C{"Potential Error Detected"}
C -- "Yes" --> D["AI Identifies Error Type"]
D --> E["Displays Real time Error Notification"]
E --> F["Suggests Specific Modification"]
F --> G["User Accepts or Ignores Suggestion"]
G -- "Accepts" --> H["System Applies Modification"]
H --> I["AI Re checks Design"]
I --> B
G -- "Ignores" --> B
C -- "No" --> B
```

#### EPIC-003-S4 As a user, I want AI to intelligently optimize my existing circuit designs for performance, cost, or size to achieve better outcomes.
```mermaid
flowchart TD
A["User Has Existing Circuit Design"] --> B["User Selects AI Optimize Option"]
B --> C["User Chooses Optimization Goal e.g. Performance Cost"]
C --> D["AI Analyzes Design Against Goal"]
D --> E{"Optimization Possible"}
E -- "Yes" --> F["AI Generates Optimized Design Suggestion"]
F --> G["Displays Original vs Optimized Design Comparison"]
G --> H["User Accepts or Rejects Optimization"]
H -- "Accepts" --> I["System Applies Optimized Design"]
I --> J["Design Updated"]
J --> A
H -- "Rejects" --> A
E -- "No" --> K["Displays No Optimization Possible Message"]
K --> A
```

#### EPIC-004-S1 As a user, I want access to a massive library of electronic components with detailed specifications to select the right parts for my designs.
```mermaid
flowchart TD
A["User Accesses Component Library"] --> B["Displays Comprehensive List of Components"]
B --> C["User Selects a Component"]
C --> D["Displays Detailed Specifications"]
D --> E["User Adds Component to Design"]
E --> F["Component Appears in Editor"]
F --> A
```

#### EPIC-004-S2 As a user, I want to search for components using various methods e.g. name, parameters, image recognition to quickly find what I need.
```mermaid
flowchart TD
A["User in Component Library"] --> B["User Selects Search Method"]
B -- "Text Search" --> C["User Enters Keywords"]
B -- "Parameter Filter" --> D["User Sets Parameters"]
B -- "Image Recognition" --> E["User Uploads Component Image"]
C --> F["System Performs Search"]
D --> F
E --> F["AI Processes Image for Recognition"]
F --> G{"Search Results Found"}
G -- "Yes" --> H["Displays List of Matching Components"]
H --> I["User Selects Component"]
I --> A
G -- "No" --> J["Displays No Matching Components Message"]
J --> A
```

#### EPIC-004-S3 As a user, I want to compare performance parameters and prices of different components side-by-side to make informed selection decisions.
```mermaid
flowchart TD
A["User in Component Library or Search Results"] --> B["User Selects Multiple Components for Comparison"]
B --> C["System Compiles Comparison Data"]
C --> D["Displays Side by Side Comparison Table"]
D --> E["User Analyzes Comparison"]
E --> F["User Makes Selection Decision"]
F --> G["Adds Selected Component to Design"]
G --> A
```

#### EPIC-004-S4 As a user, I want one-click links to e-commerce platforms to purchase required components directly after designing.
```mermaid
flowchart TD
A["User in Design View or Component Detail"] --> B["User Selects a Component to Purchase"]
B --> C["System Provides Purchase Link"]
C --> D["User Clicks Purchase Link"]
D --> E["Redirects to E commerce Platform"]
E --> F["User Completes Purchase on E commerce Site"]
F --> G["Returns to Wiring King App"]
```

#### EPIC-005-S1 As an electrician, I want to use my mobile phone camera to recognize real electronic components and overlay virtual information onto them for on-site assistance.
```mermaid
flowchart TD
A["Electrician Activates AR Mode"] --> B["Camera View Opens"]
B --> C["Electrician Points Camera at Component"]
C --> D{"AR System Recognizes Component"}
D -- "Yes" --> E["Overlays Virtual Information e.g. Specs Diagram"]
E --> F["Displays Contextual Menu for Component"]
F --> G["Electrician Interacts with Virtual Info"]
G --> C
D -- "No" --> H["Displays Component Not Recognized Message"]
H --> C
```

#### EPIC-005-S2 As an electrician/trainee, I want to overlay my virtual circuit designs onto real environments to visualize and plan physical wiring.
```mermaid
flowchart TD
A["User Opens Circuit Design in AR Mode"] --> B["Camera View Opens"]
B --> C["User Scans Real Environment for Placement"]
C --> D{"Environment Recognized"}
D -- "Yes" --> E["Overlays Virtual 3D Circuit Design onto Real Environment"]
E --> F["User Adjusts Position and Scale"]
F --> G["Displays Physical Wiring Plan"]
G --> H["User Confirms Placement"]
H --> I["Design Saved for Reference"]
I --> J["AR Session Ends"]
D -- "No" --> K["Displays Environment Not Recognized Error"]
K --> C
```

#### EPIC-005-S3 As a trainee, I want AR to guide me through actual wiring operations step-by-step to practice safely and effectively.
```mermaid
flowchart TD
A["Trainee Selects AR Wiring Tutorial"] --> B["Activates AR Guided Wiring Mode"]
B --> C["Displays Step 1 Instructions and AR Overlay"]
C --> D["Trainee Performs Action as Guided"]
D --> E{"Action Detected Correct"}
E -- "Yes" --> F["System Progresses to Next Step"]
F --> G{"All Steps Completed"}
G -- "Yes" --> H["Displays Tutorial Completion"]
H --> I["AR Mode Ends"]
G -- "No" --> C
E -- "No" --> J["Displays Correction Guidance in AR"]
J --> C
```

#### EPIC-006-S1 As a team member, I want to collaborate in real-time with others on the same circuit project to work efficiently together.
```mermaid
flowchart TD
A["User Opens Shared Project"] --> B["System Loads Project Data"]
B --> C["Displays Project in Editor"]
C --> D["Other Collaborator Joins"]
D --> E["System Synchronizes Changes in Real time"]
E --> F["User Edits Project"]
F --> G["System Transmits User Changes"]
G --> H["Other Collaborators See Changes Instantly"]
H --> E
```

#### EPIC-006-S2 As a project leader, I want comprehensive version history and rollback functionality for my projects to manage changes and revert to previous states if needed.
```mermaid
flowchart TD
A["Project Leader Accesses Project History"] --> B["Displays List of Project Versions"]
B --> C["Leader Selects a Version"]
C --> D["Displays Version Details and Changes"]
D --> E{"Leader Chooses Rollback"}
E -- "Yes" --> F["System Prompts for Confirmation"]
F --> G["Leader Confirms Rollback"]
G --> H["System Reverts Project to Selected Version"]
H --> I["Displays Rollback Success"]
I --> J["Project Updated to Previous State"]
J --> A
E -- "No" --> A
```

#### EPIC-006-S3 As a project leader, I want to set flexible permissions for team members e.g. editor, viewer to control access to project data.
```mermaid
flowchart TD
A["Project Leader Accesses Project Settings"] --> B["Displays Member List and Current Permissions"]
B --> C["Leader Selects a Team Member"]
C --> D["Leader Modifies Member Permission Level"]
D --> E["Leader Clicks Save Changes"]
E --> F{"Server Updates Permissions"}
F -- "Success" --> G["Displays Permission Update Success"]
F -- "Failure" --> H["Displays Permission Update Error"]
G --> B
H --> B
```

#### EPIC-006-S4 As a user, I want my project data to be automatically synchronized and backed up to the cloud in real-time to ensure data safety and accessibility from any device.
```mermaid
flowchart TD
A["User Edits Project"] --> B["System Detects Changes"]
B --> C["System Triggers Auto save every 30s Assumption"]
C --> D["System Uploads Changes to Cloud"]
D --> E{"Cloud Sync Success"}
E -- "Yes" --> F["Cloud Backup Updated"]
F --> B
E -- "No" --> G["Displays Sync Error Notification"]
G --> H["System Retries Sync Automatically"]
H --> D
```

#### EPIC-007-S1 As a student/trainee, I want to progress through a series of level challenges from simple to complex to master circuit design skills progressively.
```mermaid
flowchart TD
A["User Navigates to Learning System"] --> B["Displays Available Level Challenges"]
B --> C["User Selects a Level Challenge"]
C --> D["Displays Challenge Description"]
D --> E["User Attempts Challenge"]
E --> F{"Challenge Completed Successfully"}
F -- "Yes" --> G["Awards Points and Unlocks Next Level"]
G --> H["Displays Challenge Success Message"]
H --> B
F -- "No" --> I["Displays Challenge Failure Message"]
I --> J["Suggests Review or Retrying"]
J --> E
```

#### EPIC-007-S2 As a student/trainee, I want to earn badges and points for completing tasks and challenges to track my progress and stay motivated.
```mermaid
flowchart TD
A["User Completes Task or Challenge"] --> B["System Evaluates Performance"]
B --> C{"Achievement Unlocked"}
C -- "Yes" --> D["Awards Badge and Points"]
D --> E["Displays Achievement Notification"]
E --> F["Updates User Profile and Leaderboard"]
F --> G["User Checks Progress"]
G --> A
C -- "No" --> A
```

#### EPIC-007-S3 As a beginner, I want access to interactive tutorials that guide me through basic operations and concepts in an engaging way.
```mermaid
flowchart TD
A["New User Onboarding or Tutorial Access"] --> B["Displays List of Interactive Tutorials"]
B --> C["User Selects a Tutorial"]
C --> D["Tutorial Starts with Step 1"]
D --> E["Displays Explanations and Interactive Elements"]
E --> F["User Follows Instructions and Interacts"]
F --> G{"Action Correct"}
G -- "Yes" --> H["System Proceeds to Next Step"]
H --> I{"Tutorial Completed"}
I -- "Yes" --> J["Displays Completion Message"]
J --> K["Returns to Learning System"]
K --> B
I -- "No" --> D
G -- "No" --> L["Displays Incorrect Action Feedback"]
L --> E
```

#### EPIC-007-S4 As a student, I want to see my skill learning paths and track my progress on a 'skill tree' to understand what I need to learn next.
```mermaid
flowchart TD
A["User Accesses Skill Tree"] --> B["Displays Visual Skill Tree Representation"]
B --> C["Shows Unlocked Skills and Progress"]
C --> D["Highlights Next Available Skills to Learn"]
D --> E["User Clicks on a Skill Node"]
E --> F["Displays Skill Details and Prerequisites"]
F --> G["User Selects Learning Content for Skill"]
G --> H["Starts Learning Content"]
H --> A
```

#### EPIC-008-S1 As a user, I want to upload and showcase my circuit design projects in a public gallery to share my work and get feedback.
```mermaid
flowchart TD
A["User Completes Circuit Design"] --> B["User Clicks Share to Community"]
B --> C["User Enters Project Details e.g. Title Description Tags"]
C --> D["User Selects Visibility Public Private"]
D --> E["User Clicks Upload Button"]
E --> F{"Server Processes Upload"}
F -- "Success" --> G["Project Appears in Public Gallery"]
G --> H["Displays Upload Success Message"]
H --> A
F -- "Failure" --> I["Displays Upload Failed Error"]
I --> C
```

#### EPIC-008-S2 As a user, I want to interact with other users' designs through likes, comments, and shares to engage with the community.
```mermaid
flowchart TD
A["User Browses Community Gallery"] --> B["User Selects a Project"]
B --> C["Displays Project Details and Interaction Options"]
C --> D["User Clicks Like Button"]
C --> E["User Enters Comment"]
C --> F["User Clicks Share Button"]
D --> G["System Records Like"]
E --> H["System Posts Comment"]
F --> I["System Prompts Share Options"]
G --> C
H --> C
I --> C
```

#### EPIC-008-S3 As a user, I want to access a rich library of video tutorials, case studies, and technical documentation to deepen my knowledge and skills.
```mermaid
flowchart TD
A["User Accesses Tutorial Resource Library"] --> B["Displays Categories of Resources"]
B --> C["User Selects a Category or Uses Search"]
C --> D["Displays List of Tutorials or Documents"]
D --> E["User Selects a Resource"]
E --> F["System Displays or Plays Resource"]
F --> G["User Consumes Content"]
G --> H{"Resource Completed"}
H -- "Yes" --> B
H -- "No" --> E
```

#### EPIC-008-S4 As a user, I want to ask questions and receive answers from community experts online to get help with my design challenges.
```mermaid
flowchart TD
A["User Accesses Expert QandA Section"] --> B["Displays Existing Questions and Answers"]
B --> C["User Clicks Ask Question Button"]
C --> D["User Enters Question Details"]
D --> E["User Clicks Submit Question"]
E --> F{"Question Submitted"}
F -- "Success" --> G["Question Appears in QandA Feed"]
G --> H["Expert Provides Answer"]
H --> I["System Notifies User of Answer"]
I --> J["User Views Answer"]
J --> B
F -- "Failure" --> K["Displays Submission Error"]
K --> C
```

## 2. Screens & Components

| UX-ID | Story ID | User Flow Snippet | Page/Component | Interaction Description | Abnormal Scenarios | Style/Constraints |
| --- | --- | --- | --- | --- | --- | --- |
| UX-001 | EPIC-000-S1 | Enter email/password → Click Register → Redirect to dashboard | Registration Page: Email/Phone Input, Password Input, Confirm Password Input, Register Button, Terms Checkbox | User fills forms, clicks Register. System validates input format, checks for existing accounts, creates new user. | Invalid input format, Email/Phone already exists, Server error | Error messages below inputs, Register button disabled until valid input [Assumption] |
| UX-002 | EPIC-000-S2 | Enter email/password → Click Login → Redirect to dashboard | Login Page: Email/Phone Input, Password Input, Login Button, Forgot Password Link | User fills forms, clicks Login. System validates credentials, logs in user. | Incorrect credentials, Account locked/disabled, Server error | Clear error message below login form, Forgot Password link is clickable [Assumption] |
| UX-003 | EPIC-000-S3 | Click Third Party Login → Authorize → Redirect to dashboard | Login Page: Third Party Login Buttons (WeChat, Google), Authorization WebView/Popup | User clicks button, redirected for authorization, receives token. System uses token for auth/registration. | Authorization denied, Invalid token, Network issues | Prominent social login icons, clear status messages for authorization [Assumption] |
| UX-004 | EPIC-000-S4 | Edit profile fields → Click Save → Display success | Profile Settings Page: Username Input, Avatar Uploader, Password Change Form, Save Button | User modifies fields, clicks Save. System validates, updates user data. | Invalid input (e.g., weak password), Server update failure, Network error | Avatar preview, password strength indicator, success/error toasts [Assumption] |
| UX-005 | EPIC-001-S1 | Open project → View 3D layout → Interact (rotate, zoom) | 3D Editor Canvas: 3D Viewport, Navigation Controls, Component Info Panel | User loads project, 3D model renders. User uses mouse/touch gestures to manipulate view. | Slow loading (3D model), Rendering glitches, Large project performance drop | High-performance 3D rendering, intuitive gesture support, responsive controls |
| UX-006 | EPIC-001-S2 | Select component → Drag to canvas → Connect components | 3D Editor Canvas: Component Palette, Active Component, Connection Tool, Property Panel | User selects from palette, drags onto 3D space. User clicks pins to draw wires. Configures component properties. | Invalid placement (collision), Connection errors, Property validation issues | Snap-to-grid/pin for connections, clear visual feedback for selected/placed items [Assumption] |
| UX-007 | EPIC-001-S3 | Perform gestures (pinch, drag) → 3D view updates | 3D Editor Canvas: 3D Viewport | User uses multi-touch (mobile) or mouse/keyboard (desktop) for zoom, rotate, pan. | Lagging gestures, Unresponsive controls, Device specific input issues | Smooth animation for transitions, gesture sensitivity settings [Assumption] |
| UX-008 | EPIC-001-S4 | Access Layer Panel → Manage layers (add, hide, move) | 3D Editor: Layer Panel, Component Context Menu | User opens panel, adds new layer, drags component to layer, toggles layer visibility. | Layer limit reached, Components not movable, Performance impact on complex layers | Layer list with checkboxes for visibility, drag-and-drop for components between layers [Assumption] |
| UX-009 | EPIC-002-S1 | Click Run Simulation → View real-time parameters | Simulation Panel: Run/Stop Button, Real-time Data Display (voltage, current), Visual Flow Indicators | User initiates simulation. System calculates and updates electrical parameters in real-time on components/wires. | Simulation engine error, Overload detected, Data visualization lag | Clear numerical displays, color-coded visual feedback for flow/voltage, pause/resume option [Assumption] |
| UX-010 | EPIC-002-S2 | Select scenario → Run simulation → View results | Simulation Panel: Scenario Selector (Dropdown/List), Run Button, Result Display | User picks a scenario from a list. System reconfigures simulation and reruns. | Invalid scenario parameters, Simulation failure, Comparison data not available | Predefined scenario templates, clear labeling for each scenario, side-by-side comparison of results [Assumption] |
| UX-011 | EPIC-002-S3 | Design circuit → Receive fault diagnosis → Apply fix | 3D Editor Canvas: Real-time Error Overlay, AI Assistant Panel | System continuously analyzes design. On error, highlights faulty parts, shows message, suggests fixes. | False positives/negatives, Slow detection, Irrelevant suggestions | Red highlight on error, tooltip with error message, AI assistant panel for detailed suggestions [Assumption] |
| UX-012 | EPIC-002-S4 | Click Generate Report → View/Download report | Simulation Panel: Generate Report Button, Report Viewer (Modal/Page), Download Button | User clicks button. System compiles simulation data, generates a structured report. | Data compilation error, Report generation failed, Empty report | Clear, organized report layout, export options (PDF, CSV), print function [Assumption] |
| UX-013 | EPIC-003-S1 | Input requirements (voice/text) → AI generates design | AI Assistant Panel: Voice Input Button, Text Input Box, Generate Button, Design Preview | User speaks or types requirements. AI processes, generates design, displays in editor. | Misinterpretation of input, No design generated, Inefficient design | Microphone icon for voice input, progress spinner during generation, editable prompt [Assumption] |
| UX-014 | EPIC-003-S2 | AI recommends components → User selects | AI Assistant Panel: Component Recommendation List, Add to Design Button | AI suggests components based on design context. User reviews list and adds to design. | Irrelevant recommendations, No suitable components found, Slow recommendation | Recommendation list with key specs, filter/sort options within recommendations [Assumption] |
| UX-015 | EPIC-003-S3 | AI detects errors → Shows modification suggestions | 3D Editor: Error Notification Bar, AI Assistant Panel (Suggestions) | AI detects real-time errors, provides instant feedback. User can apply suggested fix. | Overly intrusive notifications, Incorrect suggestions, Performance impact of real-time detection | Non-blocking notification, one-click apply for suggestions, undo option for applied fixes [Assumption] |
| UX-016 | EPIC-003-S4 | Select Optimize → Choose goal → AI optimizes | AI Assistant Panel: Optimization Goal Selector, Optimize Button, Design Comparison View | User specifies optimization goal. AI analyzes and suggests an optimized version of the design. | Suboptimal results, Long optimization time, No improvement | Before/after comparison of design and metrics, accept/reject optimization option [Assumption] |
| UX-017 | EPIC-004-S1 | Access Component Library → Browse components → View details | Component Library Page: Component Grid/List, Search Bar, Detail View Modal | User browses, clicks component to see specs. Adds to current design. | Empty library, Missing component data, Slow loading of library | Categorized component list, high-quality component images, data sheets link [Assumption] |
| UX-018 | EPIC-004-S2 | Search (text, param, image) → View results | Component Library Page: Search Input, Filter Panel (parameters), Image Upload Button, Search Results List | User types keyword, sets filters, or uploads image. System returns matching components. | No results, Inaccurate image recognition, Slow search | Advanced search filters, image upload progress, pagination for results [Assumption] |
| UX-019 | EPIC-004-S3 | Select components → Compare side-by-side | Component Comparison Tool: Comparison Table, Component Selector | User selects components. System displays a table comparing specs, prices, etc. | Inconsistent data, Too many components selected, Comparison criteria unclear | Clear column headers, highlight differences, option to add to design from comparison [Assumption] |
| UX-020 | EPIC-004-S4 | Click purchase link → Redirect to e-commerce | Component Detail View: Purchase Link Button | User clicks button. System opens external e-commerce platform in new tab/browser. | Broken links, Unavailable components, Pop-up blocker issues | Prominent 'Buy Now' button, clear external link indicator, disclaimer about third-party site [Assumption] |
| UX-021 | EPIC-005-S1 | Activate AR → Point camera → Recognize component | AR View (Mobile App): Camera Feed, Overlayed Info Labels, Contextual Menu | User points camera. AR system recognizes component, overlays name/specs. | Recognition failure, Inaccurate overlay, Device compatibility issues | Real-time recognition feedback, dynamic resizing of overlay, clear visual cues for recognized objects [Assumption] |
| UX-022 | EPIC-005-S2 | Open design in AR → Scan environment → Overlay design | AR View (Mobile App): Camera Feed, Virtual Design Overlay, Adjustment Controls | User scans physical space. Virtual circuit design appears, user can move/scale it. | Environment mapping failure, Unstable overlay, Design too complex for AR | Grid overlay for alignment, pinch/zoom/drag gestures for AR object manipulation, reset button [Assumption] |
| UX-023 | EPIC-005-S3 | Select AR tutorial → Follow steps → Receive feedback | AR View (Mobile App): Camera Feed, Step-by-step Instructions, AR Guidance Overlays | User starts tutorial. AR shows virtual wires/components, guides user through physical wiring steps. | Incorrect action detection, Overlay misalignment, Tutorial step errors | Highlight target points, animated AR arrows for direction, audible feedback [Assumption] |
| UX-024 | EPIC-006-S1 | Open shared project → Collaborators join → Real-time sync | 3D Editor Canvas: Cursor Indicators for Collaborators, Chat Panel | Multiple users edit same project. Changes appear instantly for all, with visual indicators of who is editing what. | Synchronization lag, Conflict resolution issues, Connection drop | Real-time cursor/selection highlights, undo/redo synchronization, in-app chat [Assumption] |
| UX-025 | EPIC-006-S2 | Access history → Select version → Rollback | Project Settings: Version History List, View/Rollback Buttons, Confirmation Dialog | User sees list of versions, selects one to view or revert. Confirms rollback. | Data loss warning, Rollback failure, Slow version loading | Timestamped version entries, diff viewer for changes between versions, clear confirmation of irreversible action [Assumption] |
| UX-026 | EPIC-006-S3 | Access project settings → Manage member permissions | Project Settings: Member List, Role Selector (Dropdown), Save Button | Project leader changes roles (editor/viewer) for team members. | Permission update failure, Unauthorized changes, Accidental role assignment | Role dropdown for each member, clear definitions of roles, audit log for permission changes [Assumption] |
| UX-027 | EPIC-006-S4 | Edit project → Auto-sync to cloud | 3D Editor: Auto-save Indicator, Cloud Sync Status | System periodically saves changes to cloud. User sees confirmation of sync. | Sync failure (network, server), Data corruption, Version conflicts | Subtle auto-save animation, status icon (e.g., cloud with checkmark), manual sync option [Assumption] |
| UX-028 | EPIC-007-S1 | Select level challenge → Attempt → Get feedback | Learning System: Level Map, Challenge Card, Design Editor (Challenge Mode), Results Screen | User picks a challenge, enters a special design editor. System evaluates submission. | Challenge logic errors, Unclear instructions, Difficulty spikes | Progress map with locked/unlocked levels, timer for challenges, clear scoring criteria [Assumption] |
| UX-029 | EPIC-007-S2 | Complete task → Earn badges/points | Learning System: Achievement Notifications, Progress Dashboard, Leaderboard | System awards virtual currency/badges upon task completion. User sees notification. | Achievement not awarded, Points calculation error, Leaderboard not updating | Pop-up notification for achievements, dedicated "My Achievements" section, visual badge collection [Assumption] |
| UX-030 | EPIC-007-S3 | Select tutorial → Interact with steps → Progress | Learning System: Tutorial List, Interactive Tutorial Viewer, Progress Bar | User follows interactive guide with prompts and actions. System checks interaction. | Tutorial stuck, Incorrect interaction feedback, Content loading issues | Step-by-step navigation, visual prompts for interactive elements, progress tracking [Assumption] |
| UX-031 | EPIC-007-S4 | Access Skill Tree → View progress → Select next skill | Learning System: Skill Tree Visualization, Skill Node Info Panel | User sees a graphical representation of skills. Clicks nodes for details and learning paths. | Unclear dependencies, Skill tree not updating, Overly complex visualization | Color-coded nodes (mastered, in progress, locked), links to relevant tutorials/challenges from skill nodes [Assumption] |
| UX-032 | EPIC-008-S1 | Upload design → Enter details → Share to gallery | Project Gallery: Upload Button, Project Details Form (title, desc, tags), Privacy Settings | User fills out form, sets visibility, uploads. Project appears in public gallery. | Upload failed, Invalid project data, Moderation rejection | Rich text editor for description, image upload for project thumbnail, clear privacy options [Assumption] |
| UX-033 | EPIC-008-S2 | View project → Like, comment, share | Project Detail Page: Like Button, Comment Section, Share Button, Project Display | User views project, clicks like, types comment, or shares via social media. | Failed to like/comment, Spam comments, Broken share links | Heart icon for like, text input for comments, social media share icons [Assumption] |
| UX-034 | EPIC-008-S3 | Browse resources → Select video/document → View | Tutorial Library: Category Filters, Search, Resource Cards, Video Player/Document Viewer | User navigates through resources, selects one, and consumes content. | Video buffering, Document loading errors, Outdated content | Categorized resource lists, star ratings, keyword search, full-screen viewer [Assumption] |
| UX-035 | EPIC-008-S4 | Ask question → Submit → Get expert answer | Q&A Forum: Ask Question Button, Question Form, Thread View, Answer Input | User writes question, submits. Experts respond. User receives notification. | Question submission error, No expert answers, Unclear question formatting | Categorized questions, upvote/downvote for answers, notification system for new answers [Assumption] |

## 3. Interaction Spec

#### EPIC-000-S1 As a new user, I want to register for an account using email/phone and password to gain access to the platform.
*   **User Action**: Enters valid email/phone and password, confirms password, clicks "Register".
*   **System Response**: Validates input format, checks database for existing accounts. If valid and unique, hashes password and stores user data. Sends verification email/SMS.
*   **Success Feedback**: "Registration successful! Please check your email/phone to verify your account." message. Redirects to login page or directly logs in [Assumption].
*   **Exception Feedback**: "Invalid email format" or "Password too weak" (input validation). "An account with this email/phone already exists." (data conflict). "Registration failed. Please try again later." (server error).

#### EPIC-000-S2 As a registered user, I want to securely log in to my account to access my designs and features.
*   **User Action**: Enters registered email/phone and password, clicks "Login".
*   **System Response**: Authenticates credentials against stored data. If valid, generates a session token.
*   **Success Feedback**: Redirects to the user's dashboard/home page.
*   **Exception Feedback**: "Incorrect email or password." (invalid credentials). "Your account is locked. Please contact support." (account status). "Login failed. Please try again later." (server error).

#### EPIC-000-S3 As a user, I want to use third-party accounts e.g. WeChat, Google to log in to easily access the platform.
*   **User Action**: Clicks on a third-party login button (e.g., "Login with Google").
*   **System Response**: Redirects user to the chosen third-party provider's authorization page. After authorization, the provider redirects back with an authorization token. System verifies token and retrieves user basic info.
*   **Success Feedback**: User is logged into Wiring King, potentially after a quick profile setup if it's their first time. Redirects to dashboard.
*   **Exception Feedback**: "Third-party authorization failed." (user denied, or token invalid). "Could not create account. Please try direct registration." (registration failure).

#### EPIC-000-S4 As a user, I want to manage my profile information e.g. username, avatar, password to personalize my experience.
*   **User Action**: Navigates to profile settings, modifies fields (e.g., types new username, uploads new avatar, enters new password), clicks "Save".
*   **System Response**: Validates input (e.g., unique username, strong password). If valid, updates user's profile information in the database.
*   **Success Feedback**: "Profile updated successfully!" toast message. Avatar updates, new username/password effective immediately (password changes may require re-login).
*   **Exception Feedback**: "Username already taken." (validation). "New password does not meet requirements." (validation). "Failed to update profile. Please try again." (server error).

#### EPIC-001-S1 As an electrician/student/enthusiast, I want to view and manipulate circuit layouts in 3D to understand their physical arrangement intuitively.
*   **User Action**: Selects an existing circuit project from their dashboard.
*   **System Response**: Loads project data and initializes the 3D rendering engine. Displays the circuit layout in a 3D viewport.
*   **Success Feedback**: 3D circuit model appears, ready for interaction.
*   **Exception Feedback**: "Failed to load project. Please try again." (data loading error). "3D rendering failed. Your device may not be supported." (rendering error).

#### EPIC-001-S2 As a user, I want to place, connect, and configure electronic components in a 3D environment to build my circuit designs.
*   **User Action**: Drags a component from the library onto the 3D canvas, clicks component pins to draw wires, or modifies properties in a panel.
*   **System Response**: Renders the new component at the specified position. Visualizes wire connections between pins. Updates component's appearance or behavior based on property changes.
*   **Success Feedback**: Component appears and snaps into place. Wire visually connects two pins. Property panel updates.
*   **Exception Feedback**: "Cannot place component here." (collision/invalid position). "Invalid connection points." (wiring error). "Failed to update component properties." (data saving error).

#### EPIC-001-S3 As a user, I want to use gestures zoom, rotate, drag to navigate the 3D design space effortlessly to enhance my design experience.
*   **User Action**: Performs touch gestures (pinch, two-finger drag) or mouse actions (scroll, click+drag) within the 3D viewport.
*   **System Response**: Updates the 3D camera's position, orientation, or zoom level in real-time.
*   **Success Feedback**: The 3D view smoothly zooms, rotates, or pans according to the gesture.
*   **Exception Feedback**: "3D navigation unresponsive." (rendering lag/performance issue). "Gesture not recognized." (input error).

#### EPIC-001-S4 As a user, I want to manage different layers e.g. power, signal, ground within my 3D design to organize complex circuits effectively.
*   **User Action**: Opens the layer management panel, clicks "Add Layer", drags components between layers, or toggles layer visibility.
*   **System Response**: Creates a new layer. Reassigns the component to the new layer. Hides or shows all components belonging to the toggled layer.
*   **Success Feedback**: New layer appears in the panel. Component visually moves to new layer. Components on a hidden layer disappear from the 3D view.
*   **Exception Feedback**: "Cannot create layer. Maximum layers reached." (limit exceeded). "Failed to move component." (logic error).

#### EPIC-002-S1 As a user, I want to run a real-time simulation of my 3D circuit design to instantly verify its functionality and observe electrical behavior.
*   **User Action**: Clicks the "Run Simulation" button in the 3D editor.
*   **System Response**: Initializes the simulation engine, analyzes the circuit, and starts real-time computation of electrical parameters. Updates visual indicators (e.g., current flow lines, voltage readouts) on the 3D model.
*   **Success Feedback**: Simulation begins, and real-time data is displayed, showing voltage/current on components/wires.
*   **Exception Feedback**: "Simulation failed. Check circuit for errors." (circuit design errors). "Simulation engine could not start." (system error). "Performance warning: Complex circuit may run slowly." [Assumption]

#### EPIC-002-S2 As a user, I want to test my circuit under various predefined scenarios e.g. different input voltages, load conditions to understand its performance limits.
*   **User Action**: Selects a scenario from a dropdown or list, then clicks "Run Test".
*   **System Response**: Applies the specified scenario parameters (e.g., changes input voltage, adjusts load resistance). Runs the circuit simulation.
*   **Success Feedback**: Simulation runs, and a summary of performance under the selected scenario is displayed.
*   **Exception Feedback**: "Invalid scenario parameters." (user input error). "Scenario test failed to execute." (simulation engine error).

#### EPIC-002-S3 As a user, I want to receive automatic fault diagnosis and suggestions when my circuit design has errors to quickly identify and correct problems.
*   **User Action**: (Passive) As the user designs, or attempts a simulation.
*   **System Response**: The AI continuously analyzes the circuit for common faults (e.g., short circuits, open circuits, incorrect component values). If an error is detected, it highlights the problematic area.
*   **Success Feedback**: A visual indicator (e.g., red highlight) appears on the faulty component/wire, with a tooltip message (e.g., "Short circuit detected"). An AI Assistant panel opens with specific suggestions.
*   **Exception Feedback**: "Fault diagnosis unavailable due to system error." (AI service offline). "No suggestions available for this type of error." (AI limitation).

#### EPIC-002-S4 As a user, I want to generate a detailed performance analysis report e.g. voltage, current, power dissipation to evaluate and optimize my circuit design.
*   **User Action**: Clicks "Generate Report" after a simulation has completed.
*   **System Response**: Gathers all simulation data, formats it into a comprehensive report.
*   **Success Feedback**: A detailed report appears in a modal or new tab, displaying graphs, tables, and summaries of voltage, current, power, and other relevant parameters. Option to download as PDF.
*   **Exception Feedback**: "No simulation data available for report generation." (simulation not run). "Report generation failed." (system error).

#### EPIC-003-S1 As a user, I want to describe my circuit requirements using natural language voice or text so AI can automatically generate a preliminary circuit design for me.
*   **User Action**: Clicks a "Speak/Type Requirements" button, then speaks or types a description (e.g., "Design a simple LED driver circuit for 5V input").
*   **System Response**: Records voice and transcribes it, or processes text input. AI interprets the natural language, queries its knowledge base, and generates a conceptual circuit design.
*   **Success Feedback**: A preliminary 3D circuit design is rendered in the editor, along with a summary of the AI's interpretation.
*   **Exception Feedback**: "Voice input not clear. Please try again." (transcription error). "Could not understand requirements. Please be more specific." (AI interpretation error). "AI design generation failed." (AI service error).

#### EPIC-003-S2 As a user, I want AI to recommend suitable electronic components based on my design context and goals to optimize my component selection.
*   **User Action**: (Passive) As the user places/connects components or explicitly requests a recommendation from the AI Assistant.
*   **System Response**: AI analyzes the current circuit state, design goals (if set), and component compatibility. Presents a list of recommended components from the library.
*   **Success Feedback**: A "Recommended Components" panel appears, showing component names, key specifications, and a "Add to Design" button.
*   **Exception Feedback**: "No suitable recommendations found for this context." (AI limitation). "Component recommendation service temporarily unavailable." (AI service error).

#### EPIC-003-S3 As a user, I want AI to detect design errors in real-time and suggest modifications to prevent mistakes and improve learning efficiency.
*   **User Action**: (Passive) As the user modifies the circuit in the 3D editor.
*   **System Response**: AI monitors design changes in real-time. If it detects a potential error (e.g., incorrect wiring, incompatible components), it flags the issue.
*   **Success Feedback**: A small, non-intrusive alert icon appears near the error, and a "Suggestion" appears in the AI Assistant panel (e.g., "Consider adding a resistor here.").
*   **Exception Feedback**: "Real-time error detection temporarily unavailable." (AI service error). "AI unable to provide a modification suggestion for this issue." (AI limitation).

#### EPIC-003-S4 As a user, I want AI to intelligently optimize my existing circuit designs for performance, cost, or size to achieve better outcomes.
*   **User Action**: Selects an existing circuit, then clicks "Optimize Design" in the AI Assistant, choosing an optimization goal (e.g., "Minimize Cost", "Maximize Performance").
*   **System Response**: AI analyzes the circuit and the chosen goal, generates an optimized version of the design (e.g., suggesting different components, adjusting values).
*   **Success Feedback**: The editor displays a side-by-side comparison of the original and optimized design, with clear metrics (e.g., "Cost reduced by 15%"). User can choose to "Apply Optimization".
*   **Exception Feedback**: "No significant optimization found for the selected goal." (AI limitation). "Optimization service failed." (AI service error).

#### EPIC-004-S1 As a user, I want access to a massive library of electronic components with detailed specifications to select the right parts for my designs.
*   **User Action**: Clicks "Component Library" from the main menu or a "+" button in the 3D editor.
*   **System Response**: Displays a categorized and searchable list of electronic components with thumbnails. Clicking a component opens a detailed specification sheet.
*   **Success Feedback**: Component library loads quickly, showing a vast array of components. Detailed specs are clearly presented.
*   **Exception Feedback**: "Failed to load component library." (server error/network issue). "Component data missing." (data integrity issue).

#### EPIC-004-S2 As a user, I want to search for components using various methods e.g. name, parameters, image recognition to quickly find what I need.
*   **User Action**: Uses the search bar (text), applies filters (parameters), or uploads an image (image recognition) in the component library.
*   **System Response**: Processes the search query/filters/image, queries the component database. Displays a filtered list of components matching the criteria.
*   **Success Feedback**: Relevant components appear quickly in the search results. Image recognition accurately identifies the component.
*   **Exception Feedback**: "No components found matching your search." (no match). "Image recognition failed. Please try a clearer image." (AI error).

#### EPIC-004-S3 As a user, I want to compare performance parameters and prices of different components side-by-side to make informed selection decisions.
*   **User Action**: Selects multiple components (e.g., checkboxes, drag-and-drop) and clicks "Compare".
*   **System Response**: Gathers detailed specifications and pricing for the selected components. Displays them in a tabular format for easy comparison.
*   **Success Feedback**: A comparison table appears, highlighting differences in key parameters and price.
*   **Exception Feedback**: "Cannot compare more than X components." (limit reached). "Comparison data incomplete for selected components." (missing data).

#### EPIC-004-S4 As a user, I want one-click links to e-commerce platforms to purchase required components directly after designing.
*   **User Action**: Clicks a "Purchase" button or link on a component's detail page or in the Bill of Materials.
*   **System Response**: Opens a new browser tab or window, navigating directly to the component's product page on a recognized e-commerce platform.
*   **Success Feedback**: The user is seamlessly redirected to the product page of the component.
*   **Exception Feedback**: "Purchase link not available for this component." (no link). "Failed to open link. Please check your browser settings." (browser error).

#### EPIC-005-S1 As an electrician, I want to use my mobile phone camera to recognize real electronic components and overlay virtual information onto them for on-site assistance.
*   **User Action**: Opens the Wiring King mobile app, activates "AR Component Recognition" and points their phone camera at a physical electronic component.
*   **System Response**: The AR engine (ARKit/ARCore) analyzes the camera feed, identifies the component, and retrieves relevant data. Overlays virtual labels (e.g., name, specs, datasheet link) directly onto the recognized component in the live camera view.
*   **Success Feedback**: A digital label floats above the physical component, displaying identifying information and a contextual menu.
*   **Exception Feedback**: "Component not recognized." (AR recognition failure). "AR feature unavailable on this device." (device incompatibility). "Information retrieval failed." (network error).

#### EPIC-005-S2 As an electrician/trainee, I want to overlay my virtual circuit designs onto real environments to visualize and plan physical wiring.
*   **User Action**: Opens a saved 3D circuit design in AR mode, then scans a flat surface in the real environment with their mobile camera.
*   **System Response**: The AR engine maps the environment. The virtual 3D circuit model appears overlaid on the detected surface. User can scale and position the virtual model using gestures.
*   **Success Feedback**: The virtual circuit design is stably projected onto the real environment, allowing for realistic spatial planning.
*   **Exception Feedback**: "Failed to detect a surface. Please try again in a well-lit area." (environment mapping error). "AR overlay unstable. Device movement too fast." (tracking issue).

#### EPIC-005-S3 As a trainee, I want AR to guide me through actual wiring operations step-by-step to practice safely and effectively.
*   **User Action**: Selects an AR wiring tutorial, then follows on-screen AR instructions using physical components.
*   **System Response**: Presents step-by-step instructions. Uses AR overlays (e.g., arrows, highlights) on the live camera feed to indicate where to place components or connect wires. Detects if the user's physical action matches the guided step.
*   **Success Feedback**: The system confirms correct action (e.g., "Correct!"), and proceeds to the next step of the wiring guide.
*   **Exception Feedback**: "Incorrect connection detected." (miswiring). "Component not placed accurately." (placement error). "Guidance stopped. AR tracking lost." (AR error).

#### EPIC-006-S1 As a team member, I want to collaborate in real-time with others on the same circuit project to work efficiently together.
*   **User Action**: Joins a shared project. Edits the circuit design (places components, draws wires).
*   **System Response**: Establishes a WebSocket connection to the collaboration server. Transmits user's changes in real-time. Receives and renders changes from other collaborators instantly.
*   **Success Feedback**: Other collaborators' cursors and selections are visible. All design changes appear instantly on everyone's screen.
*   **Exception Feedback**: "Lost connection to collaboration server." (network issue). "Changes not syncing. Please refresh." (sync error). "Conflict detected. Please review." (simultaneous conflicting edits).

#### EPIC-006-S2 As a project leader, I want comprehensive version history and rollback functionality for my projects to manage changes and revert to previous states if needed.
*   **User Action**: Accesses "Project History", selects a previous version from a list, and clicks "Rollback".
*   **System Response**: Displays a list of saved project versions with timestamps and authors. On rollback, retrieves the selected version from cloud storage and replaces the current project state.
*   **Success Feedback**: "Project successfully reverted to [Version ID]." toast. The 3D editor updates to show the previous state.
*   **Exception Feedback**: "Failed to retrieve version history." (server error). "Rollback failed. Data corrupted." (data integrity).

#### EPIC-006-S3 As a project leader, I want to set flexible permissions for team members e.g. editor, viewer to control access to project data.
*   **User Action**: Navigates to "Project Settings", selects a team member, and changes their role (e.g., from "Viewer" to "Editor") using a dropdown, then clicks "Save".
*   **System Response**: Updates the member's permission level for that specific project in the database.
*   **Success Feedback**: "Permissions updated for [Member Name]." toast. The member's access level changes immediately.
*   **Exception Feedback**: "Failed to update permissions." (server error). "You do not have permission to change roles." (authorization).

#### EPIC-006-S4 As a user, I want my project data to be automatically synchronized and backed up to the cloud in real-time to ensure data safety and accessibility from any device.
*   **User Action**: (Passive) Works on a circuit design.
*   **System Response**: Periodically (e.g., every 30 seconds) saves the current project state to the cloud. Uploads incremental changes.
*   **Success Feedback**: A subtle "Saving..." or "Synced" indicator appears briefly in the UI. User can access the project from any device.
*   **Exception Feedback**: "Cloud sync failed. Working offline." (network error). "Backup error. Please check your storage plan." (cloud storage issue).

#### EPIC-007-S1 As a student/trainee, I want to progress through a series of level challenges from simple to complex to master circuit design skills progressively.
*   **User Action**: Selects a challenge level from the "Learning System" dashboard, attempts the associated circuit design task in a dedicated challenge editor, and clicks "Submit".
*   **System Response**: Loads the challenge environment. Evaluates the submitted design against predefined criteria (e.g., functionality, efficiency).
*   **Success Feedback**: "Challenge Complete! Level Unlocked." message. User earns points and the next level becomes available.
*   **Exception Feedback**: "Challenge Failed. Review errors and try again." (incorrect design). "Challenge evaluation error." (system error).

#### EPIC-007-S2 As a student/trainee, I want to earn badges and points for completing tasks and challenges to track my progress and stay motivated.
*   **User Action**: (Passive) Completes a tutorial, challenge, or design project.
*   **System Response**: Recognizes the completed task, awards predefined points and/or unlocks specific badges. Updates user's profile and displays a notification.
*   **Success Feedback**: A "New Badge Unlocked!" notification appears, showing the badge image and points earned. Points total on profile increases.
*   **Exception Feedback**: "Failed to record achievement." (system error). "Points/badges not awarded correctly." (logic error).

#### EPIC-007-S3 As a beginner, I want access to interactive tutorials that guide me through basic operations and concepts in an engaging way.
*   **User Action**: Selects an interactive tutorial from the "Learning System". Follows prompts and performs actions within the tutorial interface.
*   **System Response**: Displays step-by-step instructions, highlights UI elements, and provides virtual tools. Validates user's interactions (e.g., clicking the correct button, placing the correct component).
*   **Success Feedback**: "Great job! Next step." message. Tutorial progresses to the next instruction.
*   **Exception Feedback**: "Incorrect action. Please try again." (user error). "Tutorial stopped. System error." (content loading error).

#### EPIC-007-S4 As a student, I want to see my skill learning paths and track my progress on a 'skill tree' to understand what I need to learn next.
*   **User Action**: Clicks "Skill Tree" in the "Learning System".
*   **System Response**: Loads and renders a graphical representation of interconnected skills. Highlights mastered skills, shows progress on current skills, and indicates unlockable skills.
*   **Success Feedback**: A visual skill tree appears, clearly showing learned paths and future goals.
*   **Exception Feedback**: "Failed to load skill tree. Please try again." (data loading error). "Skill tree data corrupted." (data integrity).

#### EPIC-008-S1 As a user, I want to upload and showcase my circuit design projects in a public gallery to share my work and get feedback.
*   **User Action**: Clicks "Share to Community" on a completed design. Fills out project details (title, description, tags), sets privacy, and clicks "Upload".
*   **System Response**: Validates project details. Stores project data and associated metadata in the community database.
*   **Success Feedback**: "Project uploaded successfully and is awaiting review [Assumption]." toast. Project appears in the public gallery after moderation.
*   **Exception Feedback**: "Upload failed. Invalid project details." (validation). "Server error. Could not upload project." (system error). "Content moderation rejected your submission." [Assumption]

#### EPIC-008-S2 As a user, I want to interact with other users' designs through likes, comments, and shares to engage with the community.
*   **User Action**: On a project's detail page, clicks the "Like" button, types a comment into the input field and clicks "Post", or clicks "Share" to open sharing options.
*   **System Response**: Records the "Like" action. Stores the comment in the database and updates the project's comment count. Opens the device's native sharing interface.
*   **Success Feedback**: "Liked!" visual change. Comment appears under the project. Sharing options pop up.
*   **Exception Feedback**: "Failed to like/comment. Please try again." (server error). "Sharing functionality unavailable." (platform issue).

#### EPIC-008-S3 As a user, I want to access a rich library of video tutorials, case studies, and technical documentation to deepen my knowledge and skills.
*   **User Action**: Navigates to the "Tutorial Resource Library", selects a category, clicks on a video/document.
*   **System Response**: Loads and displays the selected video in an embedded player or renders the document.

*   **Success Feedback**: Video starts playing, or document content appears.
*   **Exception Feedback**: "Failed to load resource. Please try again." (content server error). "Video playback error." (player issue).

#### EPIC-008-S4 As a user, I want to ask questions and receive answers from community experts online to get help with my design challenges.
*   **User Action**: Clicks "Ask Question" in the Q&A section, types question details, and clicks "Submit".
*   **System Response**: Validates the question content. Stores the question in the Q&A database and notifies relevant experts/community.
*   **Success Feedback**: "Your question has been submitted and will be reviewed by experts." message. Question appears in the Q&A feed.
*   **Exception Feedback**: "Question submission failed. Please check content." (validation). "Server error. Could not submit question." (system error).

## 4. Information Architecture

```mermaid
flowchart TD
A["Wiring King Application"] --> B["Account Management"]
B --> B1["Registration"]
B --> B2["Login"]
B --> B3["Profile Settings"]
B --> B4["Third Party Login"]

A --> C["Design Studio"]
C --> C1["3D Editor"]
C1 --> C1A["Component Palette"]
C1 --> C1B["Layer Management"]
C1 --> C1C["Gesture Navigation"]
C --> C2["AI Assistant"]
C2 --> C2A["Natural Language Design"]
C2 --> C2B["Component Recommendations"]
C2 --> C2C["Real time Error Detection"]
C2 --> C2D["Design Optimization"]
C --> C3["Simulation Testing"]
C3 --> C3A["Real time Simulation"]
C3 --> C3B["Scenario Testing"]
C3 --> C3C["Fault Diagnosis"]
C3 --> C3D["Performance Reports"]
C --> C4["Component Library"]
C4 --> C4A["Massive Data"]
C4 --> C4B["Intelligent Search"]
C4 --> C4C["Component Comparison"]
C4 --> C4D["Purchase Links"]

A --> D["AR Interaction"]
D --> D1["Component Recognition"]
D --> D2["Virtual Real Design Overlay"]
D --> D3["Physical Wiring Guide"]

A --> E["Collaboration Project Management"]
E --> E1["Real time Collaboration"]
E --> E2["Version Control"]
E --> E3["Permission Management"]
E --> E4["Cloud Auto Synchronization"]

A --> F["Learning System"]
F --> F1["Level Challenges"]
F --> F2["Achievement Rewards"]
F --> F3["Interactive Tutorials"]
F --> F4["Skill Tree"]

A --> G["Community Platform"]
G --> G1["Work Sharing Gallery"]
G --> G2["Social Interaction"]
G --> G3["Tutorial Resource Library"]
G --> G4["Expert QandA"]
```

## 5. Covering Index

*   **Epic 1: [EPIC-000] User & Account Management**
    *   [EPIC-000-S1] As a new user, I want to register for an account using email/phone and password to gain access to the platform. ✅ Output
    *   [EPIC-000-S2] As a registered user, I want to securely log in to my account to access my designs and features. ✅ Output
    *   [EPIC-000-S3] As a user, I want to use third-party accounts (e.g., WeChat, Google) to log in to easily access the platform. ✅ Output
    *   [EPIC-000-S4] As a user, I want to manage my profile information (e.g., username, avatar, password) to personalize my experience. ✅ Output
*   **Epic 2: [EPIC-001] 3D Interactive Design Core**
    *   [EPIC-001-S1] As an electrician/student/enthusiast, I want to view and manipulate circuit layouts in 3D to understand their physical arrangement intuitively. ✅ Output
    *   [EPIC-001-S2] As a user, I want to place, connect, and configure electronic components in a 3D environment to build my circuit designs. ✅ Output
    *   [EPIC-001-S3] As a user, I want to use gestures (zoom, rotate, drag) to navigate the 3D design space effortlessly to enhance my design experience. ✅ Output
    *   [EPIC-001-S4] As a user, I want to manage different layers (e.g., power, signal, ground) within my 3D design to organize complex circuits effectively. ✅ Output
*   **Epic 3: [EPIC-002] Smart Circuit Simulation & Testing**
    *   [EPIC-002-S1] As a user, I want to run a real-time simulation of my 3D circuit design to instantly verify its functionality and observe electrical behavior. ✅ Output
    *   [EPIC-002-S2] As a user, I want to test my circuit under various predefined scenarios (e.g., different input voltages, load conditions) to understand its performance limits. ✅ Output
    *   [EPIC-002-S3] As a user, I want to receive automatic fault diagnosis and suggestions when my circuit design has errors to quickly identify and correct problems. ✅ Output
    *   [EPIC-002-S4] As a user, I want to generate a detailed performance analysis report (e.g., voltage, current, power dissipation) to evaluate and optimize my circuit design. ✅ Output
*   **Epic 4: [EPIC-003] AI Intelligent Design Assistant**
    *   [EPIC-003-S1] As a user, I want to describe my circuit requirements using natural language (voice or text) so AI can automatically generate a preliminary circuit design for me. ✅ Output
    *   [EPIC-003-S2] As a user, I want AI to recommend suitable electronic components based on my design context and goals to optimize my component selection. ✅ Output
    *   [EPIC-003-S3] As a user, I want AI to detect design errors in real-time and suggest modifications to prevent mistakes and improve learning efficiency. ✅ Output
    *   [EPIC-003-S4] As a user, I want AI to intelligently optimize my existing circuit designs for performance, cost, or size to achieve better outcomes. ✅ Output
*   **Epic 5: [EPIC-004] Comprehensive Component Library**
    *   [EPIC-004-S1] As a user, I want access to a massive library of electronic components with detailed specifications to select the right parts for my designs. ✅ Output
    *   [EPIC-004-S2] As a user, I want to search for components using various methods (e.g., name, parameters, image recognition) to quickly find what I need. ✅ Output
    *   [EPIC-004-S3] As a user, I want to compare performance parameters and prices of different components side-by-side to make informed selection decisions. ✅ Output
    *   [EPIC-004-S4] As a user, I want one-click links to e-commerce platforms to purchase required components directly after designing. ✅ Output
*   **Epic 6: [EPIC-005] AR Real-Scene Interaction**
    *   [EPIC-005-S1] As an electrician, I want to use my mobile phone camera to recognize real electronic components and overlay virtual information onto them for on-site assistance. ✅ Output
    *   [EPIC-005-S2] As an electrician/trainee, I want to overlay my virtual circuit designs onto real environments to visualize and plan physical wiring. ✅ Output
    *   [EPIC-005-S3] As a trainee, I want AR to guide me through actual wiring operations step-by-step to practice safely and effectively. ✅ Output
*   **Epic 7: [EPIC-006] Cloud Collaboration & Project Management**
    *   [EPIC-006-S1] As a team member, I want to collaborate in real-time with others on the same circuit project to work efficiently together. ✅ Output
    *   [EPIC-006-S2] As a project leader, I want comprehensive version history and rollback functionality for my projects to manage changes and revert to previous states if needed. ✅ Output
    *   [EPIC-006-S3] As a project leader, I want to set flexible permissions for team members (e.g., editor, viewer) to control access to project data. ✅ Output
    *   [EPIC-006-S4] As a user, I want my project data to be automatically synchronized and backed up to the cloud in real-time to ensure data safety and accessibility from any device. ✅ Output
*   **Epic 8: [EPIC-007] Gamified Learning & Progression**
    *   [EPIC-007-S1] As a student/trainee, I want to progress through a series of level challenges from simple to complex to master circuit design skills progressively. ✅ Output
    *   [EPIC-007-S2] As a student/trainee, I want to earn badges and points for completing tasks and challenges to track my progress and stay motivated. ✅ Output
    *   [EPIC-007-S3] As a beginner, I want access to interactive tutorials that guide me through basic operations and concepts in an engaging way. ✅ Output
    *   [EPIC-007-S4] As a student, I want to see my skill learning paths and track my progress on a 'skill tree' to understand what I need to learn next. ✅ Output
*   **Epic 9: [EPIC-008] Community & Knowledge Sharing Platform**
    *   [EPIC-008-S1] As a user, I want to upload and showcase my circuit design projects in a public gallery to share my work and get feedback. ✅ Output
    *   [EPIC-008-S2] As a user, I want to interact with other users' designs through likes, comments, and shares to engage with the community. ✅ Output
    *   [EPIC-008-S3] As a user, I want to access a rich library of video tutorials, case studies, and technical documentation to deepen my knowledge and skills. ✅ Output
    *   [EPIC-008-S4] As a user, I want to ask questions and receive answers from community experts online to get help with my design challenges. ✅ Output