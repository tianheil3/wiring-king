## UI Backlog: Wiring King v1.0

### Project Overview
Wiring King is a next-generation smart circuit design and simulation software, combining 3D/AR visualization, AI assistance, cloud collaboration, and gamified learning for electricians, students, and enthusiasts. The UI design emphasizes a high-contrast, clean, modern, and professional aesthetic with prominent blue and white branding, clear iconography, large interactive elements, and smooth animations to enhance usability and engagement.

---

### 1. UI.Screens & Components

This section details the UI elements, their visual and interaction semantics, accessibility considerations, variants, and data states, strictly aligning with the provided UX Backlog.

| UI-ID | Page/Component | UX-ID | BelongsTo Screen | Element/Slot | Visual Semantics (Reference Site Style) | Interaction Semantics (State/Feedback) | Accessibility Key Points | Variants/Sizes | Data State |
|---|---|---|---|---|---|---|---|---|---|
| UI-001 | Registration Page | UX-001 | Registration Page | Screen Layout | Clean, modern, high-contrast, centered card layout on white/light grey background. Brand logo prominently displayed. | N/A | Semantic structure with headings, focus management for forms. | Desktop, Mobile (responsive) | N/A |
| UI-002 | Registration Page | UX-001 | Registration Page | Input Field (Email/Phone) | Minimalist, white background, light grey bottom border, blue (#1890FF) border on focus. Clear sans-serif text. | Focus: bottom border highlights blue; Error: border turns red, error message below. | `aria-label`, `aria-required`, `aria-invalid` for errors, `input type="email"` / `type="tel"`. | Default, Error, Disabled | value, placeholder, error message |
| UI-003 | Registration Page | UX-001 | Registration Page | Input Field (Password) | Same as Email/Phone Input, with password toggle icon for visibility. | Password toggle: icon changes state (eye open/closed), hover/focus on icon. | `aria-label`, `aria-required`, `type="password"`, password visibility toggle with `aria-pressed`. | Default, Error, Disabled | value, placeholder, error message |
| UI-004 | Registration Page | UX-001 | Registration Page | Input Field (Confirm Password) | Same as Password Input. | Error: "Passwords do not match". | `aria-label`, `aria-required`, `type="password"`. | Default, Error, Disabled | value, placeholder, error message |
| UI-005 | Registration Page | UX-001 | Registration Page | Terms Checkbox | Blue (#1890FF) square checkbox, white checkmark. Text link to terms/privacy. | Click: toggles checked state; Hover: slight background fill; Disabled: greyed out. | `aria-label` for checkbox, keyboard operable, clear link for terms. | Default, Checked, Disabled, Error | checked state |
| UI-006 | Registration Page | UX-001 | Registration Page | Primary Button (Register) | Large, solid blue (#1890FF) background, white bold text. Medium rounded corners. | Hover: background slightly darker blue; Active: slight scale down, darker blue; Disabled: light grey background, cursor `not-allowed`; Loading: spinner on button. | Focusable, `aria-disabled`, `aria-busy` when loading. | Large | enabled, disabled, loading |
| UI-007 | Login Page | UX-002 | Login Page | Screen Layout | Same as Registration Page layout (centered card, logo, high-contrast). | N/A | Semantic structure, focus management. | Desktop, Mobile (responsive) | N/A |
| UI-008 | Login Page | UX-002 | Login Page | Input Field (Email/Phone) | Same as UI-002. | Same as UI-002. | Same as UI-002. | Default, Error, Disabled | value, placeholder, error message |
| UI-009 | Login Page | UX-002 | Login Page | Input Field (Password) | Same as UI-003. | Same as UI-003. | Same as UI-003. | Default, Error, Disabled | value, placeholder, error message |
| UI-010 | Login Page | UX-002 | Login Page | Primary Button (Login) | Same as UI-006. | Same as UI-006. | Same as UI-006. | Large | enabled, disabled, loading |
| UI-011 | Login Page | UX-002 | Login Page | Text Link (Forgot Password) | Underlined blue (#1890FF) text, normal font weight. | Hover: underline slightly thicker or text slightly darker. | Keyboard operable, sufficient contrast. | Default | N/A |
| UI-012 | Login Page | UX-003 | Login Page | Third Party Login Buttons | Circular/square icons (WeChat, Google) on a light background, subtle border, easily recognizable. | Hover: slight shadow/scale, or icon color brightens; Active: slight scale down. | `aria-label` for each provider, focusable. | Small/Medium icons | enabled, disabled |
| UI-013 | Login Page | UX-003 | Login Page | Authorization WebView/Popup | Standard webview or popup modal with browser-like controls. | N/A | Ensures focus returns to main app on close. | Full-screen (mobile), Modal (desktop) | N/A |
| UI-014 | Profile Settings Page | UX-004 | Profile Settings Page | Screen Layout | Clean, modern layout with left navigation (or tabs on mobile), main content area. High-contrast. | N/A | Clear headings for sections, logical tab order. | Desktop, Mobile (responsive) | N/A |
| UI-015 | Profile Settings Page | UX-004 | Profile Settings Page | Input Field (Username) | Same as UI-002. | Same as UI-002. | Same as UI-002. | Default, Error, Disabled | value, placeholder, error message |
| UI-016 | Profile Settings Page | UX-004 | Profile Settings Page | Avatar Uploader | Circular avatar preview area with "upload" icon/text. Standard file input. | Click: opens file dialog; Uploading: progress spinner/bar; Error: red border on preview. | `aria-label` for upload area, accessible file input. | Medium circular | uploaded image, default placeholder, loading, error |
| UI-017 | Profile Settings Page | UX-004 | Profile Settings Page | Password Change Form | Collapsible section or distinct sub-form containing Old, New, Confirm Password inputs. | Expand/Collapse: smooth animation; Inputs: same as UI-003/004. | `aria-expanded` for collapsible section, logical grouping for form. | N/A | N/A |
| UI-018 | Profile Settings Page | UX-004 | Profile Settings Page | Secondary Button (Save) | White background, blue (#1890FF) border and text. Medium rounded corners. | Hover: background slightly blue, text/border darker blue; Active: slight scale down, darker blue; Disabled: light grey, no border. | Focusable, `aria-disabled`. | Medium | enabled, disabled, loading |
| UI-019 | 3D Editor Canvas | UX-005 | 3D Editor Canvas | Screen Layout | Full-width canvas for 3D view, sidebars for controls/panels, top/bottom toolbars. Minimalist surrounding UI. | N/A | Keyboard shortcuts, clear visual hierarchy. | Desktop (Primary), Tablet | N/A |
| UI-020 | 3D Editor Canvas | UX-005 | 3D Editor Canvas | 3D Viewport | Dominant central area, dark background. Components rendered in 3D. | Interaction: highlights selected component. | `aria-label` for 3D area, contextual interaction modes described visually. | Full size | current circuit, loading |
| UI-021 | 3D Editor Canvas | UX-005 | 3D Editor Canvas | Navigation Controls (3D) | Floating small panel or fixed corner buttons for common 3D view operations (e.g., reset view, home, top/front view). Icons. | Hover: icon highlights; Click: smooth camera transition. | `aria-label` for each control, keyboard accessible. | Small icons | enabled |
| UI-022 | 3D Editor Canvas | UX-005 | 3D Editor Canvas | Component Info Panel | Right-hand sidebar/drawer. Displays detailed specs of selected component. Clear, readable text. | Open/Close: smooth slide animation. | Screen reader friendly content, consistent structure. | Collapsible | selected component data |
| UI-023 | 3D Editor Canvas | UX-006 | 3D Editor Canvas | Component Palette | Left-hand sidebar/drawer. Categorized list/grid of component icons/thumbnails. | Drag: component icon follows cursor, smooth animation; Hover: item highlights. | `aria-label` for categories and components, keyboard selection. | Collapsible, Grid/List view | available components |
| UI-024 | 3D Editor Canvas | UX-006 | 3D Editor Canvas | Active Component Indicator | Subtle highlight/glow around a component when selected. | N/A | High contrast for visibility, keyboard focus matches. | N/A | selected state |
| UI-025 | 3D Editor Canvas | UX-006 | 3D Editor Canvas | Connection Tool | Icon in toolbar. On activation, cursor changes. | Click: initiates wiring; Release: completes wiring; Error: red outline/flash. | Clear visual feedback for active state, keyboard shortcuts. | N/A | active/inactive |
| UI-026 | 3D Editor Canvas | UX-006 | 3D Editor Canvas | Property Panel | Right-hand sidebar/drawer, similar to Component Info Panel. Displays editable properties of selected item. | Input fields: same as UI-002/003. | Accessible input fields, clear labels. | Collapsible | selected item properties |
| UI-027 | 3D Editor Canvas | UX-007 | 3D Editor Canvas | Gesture Interaction Layer | Invisible layer over 3D Viewport. | Pinch: smooth zoom; Two-finger drag: smooth rotate; Single-finger drag: smooth pan. | N/A (input mechanism) | N/A | N/A |
| UI-028 | 3D Editor Canvas | UX-008 | 3D Editor Canvas | Layer Panel | Left-hand sidebar/drawer. List of layers with visibility toggles and drag-and-drop handles. | Toggle: smooth show/hide; Drag: layer item follows cursor; Context menu: opens on right-click. | Keyboard navigation, `aria-label` for toggles, `aria-roledescription` for drag-and-drop. | Collapsible | layer list, visibility |
| UI-029 | 3D Editor Canvas | UX-008 | 3D Editor Canvas | Component Context Menu | Small, minimalist floating menu triggered on right-click (desktop) or long-press (mobile) on component. | Hover: item highlights; Click: performs action; Close: click outside or ESC. | Keyboard operable, `aria-haspopup`, `aria-expanded`. | N/A | N/A |
| UI-030 | Simulation Panel | UX-009 | 3D Editor Canvas | Simulation Panel | Bottom toolbar or expandable section. Contains Run/Stop, data displays. | Expand/Collapse: smooth animation. | Clear labels for controls, logical grouping. | Collapsible | N/A |
| UI-031 | Simulation Panel | UX-009 | 3D Editor Canvas | Run/Stop Button | Icon button (Play/Pause/Stop icons). Distinct color for active state (e.g., blue for play, red for stop). | Hover: icon highlights; Click: changes state, smooth icon transition. | `aria-label` for current action (e.g., "Run Simulation"), `aria-pressed`. | Small icon button | running, stopped, paused |
| UI-032 | Simulation Panel | UX-009 | 3D Editor Canvas | Real-time Data Display | Small text/numerical readouts on components/panel. Uses distinct colors for different parameters (e.g., green for voltage, orange for current). | Updates smoothly in real-time. | Sufficient contrast for numbers and text. | N/A | voltage, current, power |
| UI-033 | Simulation Panel | UX-009 | 3D Editor Canvas | Visual Flow Indicators | Animated lines on wires/components within 3D Viewport (e.g., moving dots/arrows, color gradient). | Smooth animation. | Clear visual feedback, adaptable for color blindness if needed (e.g., distinct patterns). | N/A | flow direction, intensity |
| UI-034 | Simulation Panel | UX-010 | 3D Editor Canvas | Scenario Selector (Dropdown) | Standard dropdown component. Blue outline on focus. | Open: smooth animation; Select: value updates. | Keyboard operable, `aria-haspopup`, `aria-expanded`. | Default | selected scenario |
| UI-035 | Simulation Panel | UX-010 | 3D Editor Canvas | Result Display | Dedicated area within Simulation Panel. Displays graphs, tables, summary metrics after a scenario test. | N/A | Clear, readable content, proper table markup. | N/A | scenario results |
| UI-036 | 3D Editor Canvas | UX-011 | 3D Editor Canvas | Real-time Error Overlay | Red highlight/glow on faulty components/wires in 3D Viewport. Tooltip on hover with error message. | Appears instantly on error detection. | High contrast for highlights, `aria-live` regions for error messages, keyboard navigation to errors. | N/A | error highlight |
| UI-037 | AI Assistant Panel | UX-011 | 3D Editor Canvas | AI Assistant Panel | Right-hand sidebar/drawer. Clean, minimalist design. Distinct sections for different AI features. | Open/Close: smooth slide animation. | Clear headings, logical tab order within panel. | Collapsible | N/A |
| UI-038 | Simulation Panel | UX-012 | 3D Editor Canvas | Secondary Button (Generate Report) | White background, blue (#1890FF) border and text. Medium rounded corners. | Same as UI-018. | Same as UI-018. | Medium | enabled, disabled, loading |
| UI-039 | Report Viewer | UX-012 | Report Viewer (Modal Screen) | Report Viewer Modal | Full-screen modal or large overlay. Clean, readable document-like layout. | Open/Close: smooth fade/slide. | Accessible content, keyboard navigable, clear close button. | Full-screen (mobile), Large Modal (desktop) | generated report data |
| UI-040 | Report Viewer | UX-012 | Report Viewer (Modal Screen) | Primary Button (Download) | Same as UI-006. | Same as UI-006. | Same as UI-006. | Large | enabled, disabled, loading |
| UI-041 | AI Assistant Panel | UX-013 | 3D Editor Canvas | Voice Input Button | Microphone icon, circular button. Blue fill when active. | Click: changes to listening state, subtle pulsing animation; Hover: slight scale up. | `aria-label="Start voice input"`, `aria-pressed`. | Small circular | listening, inactive |
| UI-042 | AI Assistant Panel | UX-013 | 3D Editor Canvas | Text Input Box (AI Requirements) | Multi-line text area, minimalist style. | Same as UI-002. | `aria-label` for text area. | Multi-line | value, placeholder |
| UI-043 | AI Assistant Panel | UX-013 | 3D Editor Canvas | Primary Button (Generate) | Same as UI-006. | Same as UI-006. | Same as UI-006. | Large | enabled, disabled, loading |
| UI-044 | AI Assistant Panel | UX-013 | 3D Editor Canvas | Design Preview (AI) | Small 3D viewport or static image area showing AI-generated design. | N/A | Informative `alt` text if static, clear label. | Small | generated design, loading |
| UI-045 | AI Assistant Panel | UX-014 | 3D Editor Canvas | Component Recommendation List | Scrollable list of component cards with name, image, key specs. | Hover: card highlights; Click: opens detail view or selects. | Keyboard navigation for list items, clear semantic structure. | N/A | list of recommended components |
| UI-046 | AI Assistant Panel | UX-014 | 3D Editor Canvas | Secondary Button (Add to Design) | White background, blue (#1890FF) border and text. Small icon + text. | Same as UI-018. | Same as UI-018. | Small | enabled, disabled |
| UI-047 | 3D Editor Canvas | UX-015 | 3D Editor Canvas | Error Notification Bar | Top-level banner or small overlay. Red background, white text, dismiss icon. | Appears with slide-down animation, can be dismissed. | `aria-live="assertive"` for critical errors, clear dismiss button with `aria-label`. | Default | message |
| UI-048 | AI Assistant Panel | UX-016 | 3D Editor Canvas | Optimization Goal Selector (Dropdown) | Standard dropdown component. | Same as UI-034. | Same as UI-034. | Default | selected goal |
| UI-049 | AI Assistant Panel | UX-016 | 3D Editor Canvas | Primary Button (Optimize) | Same as UI-006. | Same as UI-006. | Same as UI-006. | Large | enabled, disabled, loading |
| UI-050 | AI Assistant Panel | UX-016 | 3D Editor Canvas | Design Comparison View | Split view or tabbed interface showing original and optimized 3D designs side-by-side with metrics. | Interaction: toggle between original/optimized. | Clear labels for comparison items, accessible metric tables. | Split view | original/optimized designs, metrics |
| UI-051 | Component Library Page | UX-017 | Component Library Page | Screen Layout | Grid/list view of components, search bar, filter panel. Clean and organized. | N/A | Logical structure, responsive grid. | Desktop, Mobile (responsive) | N/A |
| UI-052 | Component Library Page | UX-017 | Component Library Page | Component Grid/List | Grid or list of component cards (image, name, brief spec). | Hover: card highlights; Click: opens Detail View Modal. | Keyboard navigation, `aria-label` for each card. | Grid, List | list of components |
| UI-053 | Component Library Page | UX-017 | Component Library Page | Search Bar | Standard text input with magnifying glass icon. | Same as UI-002, with clear/reset icon when text is present. | `aria-label="Search components"`. | Default | search query |
| UI-054 | Component Library Page | UX-017 | Component Library Page | Detail View Modal | Large modal window. Displays image, detailed specs, data sheets, purchase links. | Open/Close: smooth fade/slide. | Focus lock within modal, clear close button, accessible content. | Large Modal | selected component data |
| UI-055 | Component Library Page | UX-018 | Component Library Page | Filter Panel | Left-hand sidebar or accordion menu (mobile). Contains various parameter inputs/checkboxes. | Expand/Collapse: smooth animation. | Clear labels, logical grouping of filters, keyboard operable. | Collapsible | filter criteria |
| UI-056 | Component Library Page | UX-018 | Component Library Page | Image Upload Button | Icon button (camera/upload icon) with "Upload Image" text. | Click: opens file dialog; Uploading: progress spinner. | `aria-label="Upload component image"`, accessible file input. | Medium | N/A |
| UI-057 | Component Library Page | UX-018 | Component Library Page | Search Results List | Integrated with Component Grid/List (UI-052). Shows filtered/searched results. | N/A | Pagination/load more button should be accessible. | N/A | filtered component list |
| UI-058 | Component Comparison Tool | UX-019 | Component Comparison Tool (Modal Screen) | Comparison Tool Modal | Full-screen modal or large overlay. Clear, tabular layout for comparison. | Open/Close: smooth fade/slide. | Focus lock, clear close button, semantic table markup. | Full-screen (mobile), Large Modal (desktop) | N/A |
| UI-059 | Component Comparison Tool | UX-019 | Component Comparison Tool (Modal Screen) | Comparison Table | Grid-like table displaying component specs side-by-side. Highlights differences. | N/A | Proper table headers, column/row scope for accessibility, sufficient contrast. | N/A | component comparison data |
| UI-060 | Component Comparison Tool | UX-019 | Component Comparison Tool (Modal Screen) | Component Selector (for comparison) | Multi-select dropdown or add buttons next to components. | Select: adds to comparison list; Deselect: removes. | Keyboard operable, `aria-multiselectable`. | N/A | selected components |
| UI-061 | Detail View Modal | UX-020 | Component Library Page | Primary Button (Purchase Link) | Same as UI-006. Prominent call to action. | Same as UI-006. | `aria-label="Purchase component on e-commerce"`. | Large | enabled, disabled |
| UI-062 | AR View (Mobile App) | UX-021 | AR View (Mobile App) | Screen Layout (AR) | Full-screen camera feed with translucent overlays. Minimalist UI controls. | N/A | Motion-safe animations, clear haptic feedback for interactions. | Mobile-specific | N/A |
| UI-063 | AR View (Mobile App) | UX-021 | AR View (Mobile App) | Camera Feed (AR) | Background element, live video stream. | N/A | N/A | N/A | N/A |
| UI-064 | AR View (Mobile App) | UX-021 | AR View (Mobile App) | Overlayed Info Labels | Translucent text labels and icons floating above recognized physical components. Blue/white text. | Dynamic positioning/resizing. | High contrast text on varying backgrounds, screen reader reads relevant info. | Small/Medium | component data |
| UI-065 | AR View (Mobile App) | UX-021 | AR View (Mobile App) | Contextual Menu (AR) | Small, floating circular/rectangular menu appearing next to recognized components. Icons/short text. | Open/Close: fade in/out; Hover: item highlights. | `aria-label` for actions, keyboard operable via virtual keyboard. | Small | N/A |
| UI-066 | AR View (Mobile App) | UX-022 | AR View (Mobile App) | Virtual Design Overlay | Ghosted 3D model of circuit overlaid on real-world surface. Blue wireframe/translucent fill. | Responds to user gestures (scale, rotate, move). | Clear distinction between virtual and real, visual grid for alignment. | N/A | 3D model |
| UI-067 | AR View (Mobile App) | UX-022 | AR View (Mobile App) | Adjustment Controls (AR) | Minimalist icons on screen edges/corners for fine-tuning virtual design placement (e.g., rotate, scale, pan). | Click: activates mode; Drag: manipulates object; Hover: highlights. | `aria-label` for each control. | Small icon buttons | enabled |
| UI-068 | AR View (Mobile App) | UX-023 | AR View (Mobile App) | Step-by-step Instructions (AR) | Prominent, clear text box at top/bottom of screen. Numbered steps. | Progresses on user action. | Large text for readability, read aloud option. | N/A | current step, text |
| UI-069 | AR View (Mobile App) | UX-023 | AR View (Mobile App) | AR Guidance Overlays | Animated arrows, colored highlights, virtual component outlines showing where to connect/place. | Dynamic animations (pulsing, moving). | Distinct colors/patterns for guidance, high contrast. | N/A | guidance type, target |
| UI-070 | 3D Editor Canvas | UX-024 | 3D Editor Canvas | Cursor Indicators for Collaborators | Small, colored cursor icons with collaborator names next to them, moving in real-time. | Smooth movement, clear color differentiation. | `aria-label` with collaborator name for focusable elements. | Small | collaborator name |
| UI-071 | 3D Editor Canvas | UX-024 | 3D Editor Canvas | Chat Panel | Collapsible sidebar. Input box, message display area. | Send: message appears instantly. | `aria-live="polite"` for new messages, accessible input. | Collapsible | messages, input value |
| UI-072 | Project Settings | UX-025 | Project Settings Page | Screen Layout | Similar to Profile Settings Page (UI-014), but with project-specific settings. | N/A | N/A | Desktop, Mobile (responsive) | N/A |
| UI-073 | Project Settings | UX-025 | Project Settings Page | Version History List | Scrollable list of version entries (timestamp, author, brief description). | Hover: row highlights; Click: expands details/activates view. | Keyboard navigation, semantic list structure. | N/A | list of versions |
| UI-074 | Project Settings | UX-025 | Project Settings Page | Secondary Button (View Version) | White background, blue (#1890FF) border and text. Small text button. | Same as UI-018. | Same as UI-018. | Small | enabled |
| UI-075 | Project Settings | UX-025 | Project Settings Page | Primary Button (Rollback) | Solid blue (#1890FF) background, white text. Prominent. | Same as UI-006. | `aria-label="Rollback project to this version"`. | Medium | enabled, disabled |
| UI-076 | Project Settings | UX-025 | Project Settings Page | Confirmation Dialog | Generic modal dialog. Title, message, primary "Confirm" and secondary "Cancel" buttons. | Open/Close: smooth fade in/out. | Focus lock, `aria-modal`, `aria-describedby`. | Small Modal | title, message |
| UI-077 | Project Settings | UX-026 | Project Settings Page | Member List | Table or list of project members (avatar, name, role). | Hover: row highlights. | Semantic table/list, `aria-label` for each member. | N/A | list of members |
| UI-078 | Project Settings | UX-026 | Project Settings Page | Role Selector (Dropdown) | Standard dropdown, embedded in each member row. Lists available roles (Editor, Viewer). | Open: smooth animation; Select: value updates. | Keyboard operable, `aria-label="Select role for [Member Name]"`. | Small | selected role |
| UI-079 | 3D Editor Canvas | UX-027 | 3D Editor Canvas | Auto-save Indicator | Small, subtle text/icon (e.g., "Saving..." or cloud with spinning arrows) in a corner. | Appears briefly during save, then fades. | `aria-live="polite"` if text appears. | Small | saving/synced status |
| UI-080 | 3D Editor Canvas | UX-027 | 3D Editor Canvas | Cloud Sync Status | Small icon (cloud with checkmark/X) in a corner. | Changes color/icon based on sync status (green for synced, red for error). | `aria-label` for current status. | Small icon | synced, error, syncing |
| UI-081 | Learning System | UX-028 | Learning System Page | Screen Layout | Dashboard-like layout with sections for levels, challenges, skill tree, progress. Engaging visuals. | N/A | Clear section headings, logical navigation. | Desktop, Mobile (responsive) | N/A |
| UI-082 | Learning System | UX-028 | Learning System Page | Level Map | Visual progression map. Nodes representing levels/challenges, interconnected. | Hover: node highlights; Click: opens Challenge Card. | Keyboard navigation through nodes, `aria-label` for each node (e.g., "Level 1: Basic Circuits"). | N/A | unlocked/locked levels |
| UI-083 | Learning System | UX-028 | Learning System Page | Challenge Card | Rectangular card for each challenge. Title, difficulty, status (locked/unlocked), progress. | Hover: card highlights; Click: opens Challenge Mode Editor. | `aria-label` for challenge, clear visual status indicators. | Medium | challenge status, progress |
| UI-084 | 3D Editor Canvas | UX-028 | 3D Editor Canvas | Design Editor (Challenge Mode) | Full 3D Editor Canvas, but with specific challenge objectives/constraints overlay. | N/A | N/A | N/A | challenge objective |
| UI-085 | Results Screen | UX-028 | Results Screen (Modal Screen) | Results Modal | Full-screen modal or large overlay. Displays score, feedback, next steps. | Open/Close: smooth fade/slide. | Accessible content, clear buttons for navigation. | Full-screen (mobile), Large Modal (desktop) | score, feedback |
| UI-086 | Global | UX-029 | N/A (Global Toast) | Achievement Notifications | Small, transient toast/pop-up at screen edge. Icon, title, message. | Appears with slide-in animation, auto-dismisses or can be manually dismissed. | `aria-live="polite"`, dismiss button `aria-label`. | Small | achievement data |
| UI-087 | Learning System | UX-029 | Learning System Page | Progress Dashboard | Section with visual indicators (e.g., progress bars, pie charts) of learning progress. | N/A | Clear labels for charts/metrics, keyboard accessible data. | N/A | progress data |
| UI-088 | Learning System | UX-029 | Learning System Page | Leaderboard | List or table showing top users, their scores/points. | Hover: row highlights. | Semantic table/list, accessible names for users and scores. | N/A | ranking data |
| UI-089 | Learning System | UX-030 | Learning System Page | Tutorial List | List or grid of tutorial cards/entries. Title, thumbnail, difficulty, completion status. | Hover: card highlights; Click: opens Interactive Tutorial Viewer. | Keyboard navigation, `aria-label` for each tutorial. | N/A | tutorial list |
| UI-090 | Interactive Tutorial Viewer | UX-030 | Interactive Tutorial Viewer (Modal Screen) | Tutorial Viewer Modal | Full-screen modal or large overlay. Content area, navigation buttons, progress bar. | Open/Close: smooth fade/slide. | Focus lock, clear navigation controls, `aria-label` for progress. | Full-screen (mobile), Large Modal (desktop) | N/A |
| UI-091 | Interactive Tutorial Viewer | UX-030 | Interactive Tutorial Viewer (Modal Screen) | Progress Bar (Tutorial) | Horizontal bar at top/bottom of viewer. Fills with blue color. | Smooth fill animation. | `aria-valuenow`, `aria-valuemin`, `aria-valuemax`, `aria-label`. | Default | current progress |
| UI-092 | Learning System | UX-031 | Learning System Page | Skill Tree Visualization | Interactive graph visualization of skills, showing dependencies and unlocked/locked status. | Hover: node highlights; Click: opens Skill Node Info Panel. | Keyboard navigation, `aria-label` for each skill node. | N/A | skill graph data |
| UI-093 | Learning System | UX-031 | Learning System Page | Skill Node Info Panel | Small sidebar or popover triggered by clicking a skill node. Displays skill name, description, prerequisites, and link to learning content. | Open/Close: smooth fade in/out. | Clear content, accessible links. | N/A | skill details |
| UI-094 | Project Gallery | UX-032 | Project Gallery Page | Screen Layout | Grid/list view of user-uploaded projects. Search, filter, upload button. | N/A | Logical content flow, responsive layout. | Desktop, Mobile (responsive) | N/A |
| UI-095 | Project Gallery | UX-032 | Project Gallery Page | Primary Button (Upload) | Large, solid blue (#1890FF) background, white bold text. | Same as UI-006. | `aria-label="Upload new project"`. | Large | enabled, disabled |
| UI-096 | Project Details Form | UX-032 | Project Details Form (Modal Screen) | Project Details Form Modal | Large modal for project submission. Inputs for title, description, tags, privacy. | Open/Close: smooth fade/slide. | Focus lock, accessible form inputs. | Large Modal | N/A |
| UI-097 | Project Details Form | UX-032 | Project Details Form (Modal Screen) | Input Field (Project Title) | Same as UI-002. | Same as UI-002. | `aria-required`. | Default, Error | value, placeholder |
| UI-098 | Project Details Form | UX-032 | Project Details Form (Modal Screen) | Text Area (Description) | Multi-line text area, minimalist style. | Same as UI-002. | `aria-label="Project Description"`. | Default, Error | value, placeholder |
| UI-099 | Project Details Form | UX-032 | Project Details Form (Modal Screen) | Input Field (Tags) | Input with auto-completion/suggestions for tags. | Auto-suggest: popover list. | `aria-autocomplete`, `aria-controls`. | Default | value, list of tags |
| UI-100 | Project Details Form | UX-032 | Project Details Form (Modal Screen) | Privacy Settings (Dropdown) | Dropdown with options like Public/Private/Unlisted. | Same as UI-034. | `aria-label="Project Visibility"`. | Default | selected visibility |
| UI-101 | Project Details Form | UX-032 | Project Details Form (Modal Screen) | Primary Button (Submit Upload) | Same as UI-006. | Same as UI-006. | Same as UI-006. | Large | enabled, disabled, loading |
| UI-102 | Project Detail Page | UX-033 | Project Detail Page | Screen Layout | Single column layout, prominent project display, comments, and action buttons. | N/A | Clear content hierarchy, responsive. | Desktop, Mobile (responsive) | N/A |
| UI-103 | Project Detail Page | UX-033 | Project Detail Page | Like Button | Heart icon with count. Blue fill when liked. | Click: toggles liked state, subtle pulse animation; Hover: slight scale. | `aria-label="Like this project"`, `aria-pressed`. | Small icon | liked state, count |
| UI-104 | Project Detail Page | UX-033 | Project Detail Page | Comment Section | Collapsible section below project display. Input field, list of comments. | Expand/Collapse: smooth animation; Post: comment appears instantly. | `aria-label="Comments"`, `aria-live="polite"` for new comments. | Collapsible | comments list, input value |
| UI-105 | Project Detail Page | UX-033 | Project Detail Page | Share Button | Icon button (share icon). | Click: opens native sharing options or a share modal. | `aria-label="Share project"`. | Small icon | enabled |
| UI-106 | Project Detail Page | UX-033 | Project Detail Page | Project Display | Large embedded 3D viewer (similar to 3D Viewport UI-020) or image gallery for project screenshots. | N/A | Accessible content description. | Large | project content |
| UI-107 | Tutorial Resource Library | UX-034 | Tutorial Resource Library Page | Screen Layout | Grid/list view of resources, category filters, search bar. | N/A | N/A | Desktop, Mobile (responsive) | N/A |
| UI-108 | Tutorial Resource Library | UX-034 | Tutorial Resource Library Page | Category Filters | Sidebar or horizontal scrollable tabs. List of categories. | Click: filters resources. | Keyboard operable, `aria-label="Filter by category"`. | N/A | selected category |
| UI-109 | Tutorial Resource Library | UX-034 | Tutorial Resource Library Page | Search (Resource) | Same as UI-053. | Same as UI-053. | `aria-label="Search resources"`. | Default | search query |
| UI-110 | Tutorial Resource Library | UX-034 | Tutorial Resource Library Page | Resource Cards | Rectangular cards for each tutorial/document (thumbnail, title, type). | Hover: card highlights; Click: opens Video Player/Document Viewer. | Keyboard navigation, `aria-label` for each resource. | Medium | resource data |
| UI-111 | Tutorial Resource Library | UX-034 | Tutorial Resource Library Page | Video Player/Document Viewer | Modal window or dedicated inline player/viewer. | Play/Pause: button state change; Scroll: content moves. | `aria-label` for controls, keyboard operable, captions for video. | Inline, Modal | video/document content |
| UI-112 | Q&A Forum | UX-035 | Q&A Forum Page | Screen Layout | List of questions, filters, "Ask Question" button. Clean, readable layout. | N/A | Clear headings, accessible navigation. | Desktop, Mobile (responsive) | N/A |
| UI-113 | Q&A Forum | UX-035 | Q&A Forum Page | Primary Button (Ask Question) | Large, solid blue (#1890FF) background, white bold text. | Same as UI-006. | `aria-label="Ask a new question"`. | Large | enabled, disabled |
| UI-114 | Question Form | UX-035 | Question Form (Modal Screen) | Question Form Modal | Large modal for question submission. Inputs for title, description, tags. | Open/Close: smooth fade/slide. | Focus lock, accessible form inputs. | Large Modal | N/A |
| UI-115 | Question Form | UX-035 | Question Form (Modal Screen) | Input Field (Question Title) | Same as UI-002. | Same as UI-002. | `aria-required`. | Default, Error | value, placeholder |
| UI-116 | Question Form | UX-035 | Question Form (Modal Screen) | Text Area (Question Details) | Multi-line text area, minimalist style. | Same as UI-002. | `aria-label="Question details"`. | Default, Error | value, placeholder |
| UI-117 | Question Form | UX-035 | Question Form (Modal Screen) | Primary Button (Submit Question) | Same as UI-006. | Same as UI-006. | Same as UI-006. | Large | enabled, disabled, loading |
| UI-118 | Q&A Forum | UX-035 | Q&A Forum Page | Thread View | Clickable cards for each question, opening to show answers. | Hover: card highlights. | Keyboard navigation, clear semantic hierarchy. | N/A | list of questions |
| UI-119 | Q&A Forum | UX-035 | Q&A Forum Page | Answer Input | Text area for submitting an answer, with a "Post Answer" button. | Same as UI-002 for input, UI-018 for button. | `aria-label="Write your answer"`. | Default | input value |

---

### UX–UI Coverage Table (Alignment Validation Output)

| UX-ID | Page/Component | BelongsTo Screen | List of Covered UI-IDs | Notes |
|---|---|---|---|---|
| UX-001 | Registration Page | Registration Page | UI-001, UI-002, UI-003, UI-004, UI-005, UI-006 | All elements for registration page are covered. |
| UX-002 | Login Page | Login Page | UI-007, UI-008, UI-009, UI-010, UI-011 | All primary login elements are covered. |
| UX-003 | Login Page: Third Party Login Buttons (WeChat, Google), Authorization WebView/Popup | Login Page | UI-012, UI-013 | Third-party login mechanism including the popup is covered. |
| UX-004 | Profile Settings Page | Profile Settings Page | UI-014, UI-015, UI-016, UI-017, UI-018 | All profile management elements are covered. |
| UX-005 | 3D Editor Canvas | 3D Editor Canvas | UI-019, UI-020, UI-021, UI-022 | Core 3D editor view and information panel are covered. |
| UX-006 | 3D Editor Canvas: Component Palette, Active Component, Connection Tool, Property Panel | 3D Editor Canvas | UI-023, UI-024, UI-025, UI-026 | Component interaction and property configuration are covered. |
| UX-007 | 3D Editor Canvas: 3D Viewport | 3D Editor Canvas | UI-020, UI-027 | 3D Viewport interaction covered (UI-020 is the visual, UI-027 the interaction layer). |
| UX-008 | 3D Editor: Layer Panel, Component Context Menu | 3D Editor Canvas | UI-028, UI-029 | Layer management and component context menu are covered. |
| UX-009 | Simulation Panel: Run/Stop Button, Real-time Data Display (voltage, current), Visual Flow Indicators | 3D Editor Canvas | UI-030, UI-031, UI-032, UI-033 | Simulation controls and visualizations are covered. |
| UX-010 | Simulation Panel: Scenario Selector (Dropdown/List), Run Button, Result Display | 3D Editor Canvas | UI-030, UI-031, UI-034, UI-035 | Scenario selection and result display are covered within the Simulation Panel. |
| UX-011 | 3D Editor Canvas: Real-time Error Overlay, AI Assistant Panel | 3D Editor Canvas | UI-036, UI-037 | Real-time error feedback and AI Assistant panel container are covered. |
| UX-012 | Simulation Panel: Generate Report Button, Report Viewer (Modal/Page), Download Button | Report Viewer (Modal Screen) | UI-038, UI-039, UI-040 | Report generation and viewing flow is covered. |
| UX-013 | AI Assistant Panel: Voice Input Button, Text Input Box, Generate Button, Design Preview | 3D Editor Canvas | UI-037, UI-041, UI-042, UI-043, UI-044 | Natural language input for AI design and preview are covered. |
| UX-014 | AI Assistant Panel: Component Recommendation List, Add to Design Button | 3D Editor Canvas | UI-037, UI-045, UI-046 | AI component recommendations and adding to design are covered. |
| UX-015 | 3D Editor: Error Notification Bar, AI Assistant Panel (Suggestions) | 3D Editor Canvas | UI-037, UI-047 | Error notification and AI suggestions within the editor context are covered. |
| UX-016 | AI Assistant Panel: Optimization Goal Selector, Optimize Button, Design Comparison View | 3D Editor Canvas | UI-037, UI-048, UI-049, UI-050 | AI design optimization and comparison view are covered. |
| UX-017 | Component Library Page: Component Grid/List, Search Bar, Detail View Modal | Component Library Page | UI-051, UI-052, UI-053, UI-054 | Core component library features are covered. |
| UX-018 | Component Library Page: Search Input, Filter Panel (parameters), Image Upload Button, Search Results List | Component Library Page | UI-053, UI-055, UI-056, UI-057 | Advanced search and filtering capabilities are covered. |
| UX-019 | Component Comparison Tool: Comparison Table, Component Selector | Component Comparison Tool (Modal Screen) | UI-058, UI-059, UI-060 | Component comparison functionality is covered. |
| UX-020 | Component Detail View: Purchase Link Button | Component Library Page | UI-054, UI-061 | Purchase link integration is covered within the detail view. |
| UX-021 | AR View (Mobile App): Camera Feed, Overlayed Info Labels, Contextual Menu | AR View (Mobile App) | UI-062, UI-063, UI-064, UI-065 | AR component recognition and information overlay are covered. |
| UX-022 | AR View (Mobile App): Camera Feed, Virtual Design Overlay, Adjustment Controls | AR View (Mobile App) | UI-062, UI-063, UI-066, UI-067 | Virtual-real design integration and controls are covered. |
| UX-023 | AR View (Mobile App): Camera Feed, Step-by-step Instructions, AR Guidance Overlays | AR View (Mobile App) | UI-062, UI-063, UI-068, UI-069 | AR-guided wiring instructions are covered. |
| UX-024 | 3D Editor Canvas: Cursor Indicators for Collaborators, Chat Panel | 3D Editor Canvas | UI-070, UI-071 | Real-time collaboration indicators and chat are covered. |
| UX-025 | Project Settings: Version History List, View/Rollback Buttons, Confirmation Dialog | Project Settings Page | UI-072, UI-073, UI-074, UI-075, UI-076 | Version control and rollback functionality are covered. |
| UX-026 | Project Settings: Member List, Role Selector (Dropdown), Save Button | Project Settings Page | UI-072, UI-077, UI-078, UI-018 (reused) | Permission management is covered. |
| UX-027 | 3D Editor: Auto-save Indicator, Cloud Sync Status | 3D Editor Canvas | UI-079, UI-080 | Auto-save and cloud sync status indicators are covered. |
| UX-028 | Learning System: Level Map, Challenge Card, Design Editor (Challenge Mode), Results Screen | Learning System Page | UI-081, UI-082, UI-083, UI-084, UI-085 | Gamified learning progression, challenges, and results are covered. |
| UX-029 | Learning System: Achievement Notifications, Progress Dashboard, Leaderboard | Learning System Page | UI-086, UI-087, UI-088 | Achievement tracking and progress display are covered. (UI-086 is global toast, listed under Learning System for context) |
| UX-030 | Learning System: Tutorial List, Interactive Tutorial Viewer, Progress Bar | Interactive Tutorial Viewer (Modal Screen) | UI-089, UI-090, UI-091 | Interactive tutorials and progress tracking are covered. |
| UX-031 | Learning System: Skill Tree Visualization, Skill Node Info Panel | Learning System Page | UI-092, UI-093 | Skill tree visualization and details are covered. |
| UX-032 | Project Gallery: Upload Button, Project Details Form (title, desc, tags), Privacy Settings | Project Gallery Page | UI-094, UI-095, UI-096, UI-097, UI-098, UI-099, UI-100, UI-101 | Project upload and details form are covered. |
| UX-033 | Project Detail Page: Like Button, Comment Section, Share Button, Project Display | Project Detail Page | UI-102, UI-103, UI-104, UI-105, UI-106 | Project detail view and social interactions are covered. |
| UX-034 | Tutorial Resource Library: Category Filters, Search, Resource Cards, Video Player/Document Viewer | Tutorial Resource Library Page | UI-107, UI-108, UI-109, UI-110, UI-111 | Resource library browsing and viewing are covered. |
| UX-035 | Q&A Forum: Ask Question Button, Question Form, Thread View, Answer Input | Q&A Forum Page | UI-112, UI-113, UI-114, UI-115, UI-116, UI-117, UI-118, UI-119 | Q&A forum functionality is covered. |

---

### 2. UI.StyleTokens

```json
{
  "color": {
    "brand": {
      "primary": "#1890FF",
      "on-primary": "#FFFFFF"
    },
    "text": {
      "primary": "#333333",
      "secondary": "#666666",
      "light": "#999999",
      "inverted": "#FFFFFF",
      "link": "#1890FF"
    },
    "surface": {
      "background": "#F0F2F5",
      "card": "#FFFFFF",
      "dark-backdrop": "rgba(0, 0, 0, 0.6)"
    },
    "border": {
      "default": "#D9D9D9",
      "active": "#1890FF",
      "focus": "#1890FF",
      "error": "#FF4D4F",
      "success": "#52C41A"
    },
    "status": {
      "danger": "#FF4D4F",
      "success": "#52C41A",
      "warning": "#FAAD14",
      "info": "#1890FF"
    }
  },
  "font": {
    "family": {
      "primary": "'Inter', 'Helvetica Neue', Arial, sans-serif",
      "mono": "'SF Mono', 'Roboto Mono', monospace"
    },
    "size": {
      "xs": "12px",
      "sm": "14px",
      "base": "16px",
      "lg": "18px",
      "xl": "24px",
      "xxl": "32px",
      "xxxl": "40px"
    },
    "weight": {
      "light": 300,
      "normal": 400,
      "medium": 500,
      "semibold": 600,
      "bold": 700
    },
    "lineHeight": {
      "tight": 1.25,
      "normal": 1.5,
      "loose": 1.75
    }
  },
  "space": {
    "xxs": "4px",
    "xs": "8px",
    "sm": "12px",
    "md": "16px",
    "lg": "24px",
    "xl": "32px",
    "xxl": "48px",
    "xxxl": "64px"
  },
  "radius": {
    "none": "0",
    "sm": "2px",
    "md": "4px",
    "lg": "8px",
    "full": "9999px"
  },
  "shadow": {
    "sm": "0 1px 2px rgba(0, 0, 0, 0.05)",
    "md": "0 4px 6px rgba(0, 0, 0, 0.1), 0 1px 3px rgba(0, 0, 0, 0.08)",
    "lg": "0 10px 15px rgba(0, 0, 0, 0.1), 0 4px 6px rgba(0, 0, 0, 0.05)"
  },
  "motion": {
    "duration": {
      "fast": "150ms",
      "normal": "300ms",
      "slow": "500ms"
    },
    "easing": {
      "ease-in-out": "cubic-bezier(0.4, 0, 0.2, 1)",
      "ease-out": "cubic-bezier(0, 0, 0.2, 1)",
      "ease-in": "cubic-bezier(0.4, 0, 1, 1)"
    }
  },
  "breakpoint": {
    "sm": "640px",
    "md": "768px",
    "lg": "1024px",
    "xl": "1280px",
    "xxl": "1536px"
  }
}
```

---

### 3. UI.Accessibility

*   **Contrast**:
    *   **WCAG 2.1 AA Compliance**: All text and interactive elements will meet a minimum contrast ratio of 4.5:1 for normal text and 3:1 for large text (18pt/24px or 14pt bold/18.66px bold) as per WCAG 2.1 AA guidelines.
    *   **Brand Primary Blue (#1890FF)**: When used with white text (`#FFFFFF`), it yields a contrast ratio of ~3.0:1. For larger text buttons or icons, this is acceptable. For smaller text, a darker shade of blue or a contrasting dark text color will be used.
    *   **High-Contrast Mode**: The application will detect system-level high-contrast settings and apply appropriate styles, ensuring all interactive elements and text remain distinguishable.
*   **Keyboard Accessibility**:
    *   **Logical Tab Order**: All interactive elements (buttons, links, form fields, toggles, menu items) will be navigable via the Tab key in a logical, sequential order.
    *   **Visible Focus Rings**: A clear, high-contrast focus indicator (e.g., a 2px blue ring outside the element) will be visible on all keyboard-focused elements, ensuring users know where their focus is.
    *   **Standard Key Behavior**:
        *   `Enter` key: Activates buttons, submits forms, follows links, toggles checkboxes/switches when focused.
        *   `Spacebar`: Toggles checkboxes/switches when focused, activates buttons when focused (though `Enter` is often preferred for buttons).
        *   `ESC` key: Closes modals, popovers, drawers, and dismisses toasts/notifications.
        *   Arrow keys: Navigate within menus, dropdowns, sliders, and list items.
*   **ARIA Attributes**:
    *   **Labels**: All form inputs, interactive icons, and complex components will have descriptive `aria-label` or `aria-labelledby` attributes to convey their purpose to screen reader users.
    *   **Live Regions**: Dynamic content updates (e.g., error messages, loading states, achievement notifications, chat messages) will use `aria-live="polite"` or `aria-live="assertive"` to announce changes to screen readers without interrupting user flow.
    *   **States**:
        *   `aria-invalid="true"`: Applied to form fields with validation errors.
        *   `aria-busy="true"`: Applied to elements (e.g., buttons) or regions during loading/processing.
        *   `aria-pressed`: For toggle buttons (e.g., voice input button, layer visibility).
        *   `aria-expanded`: For collapsible elements (e.g., layer panel, password change form).
        *   `aria-modal`: For modal dialogs to indicate focus trapping.
*   **Accessibility Feedback**:
    *   **Toasts/Notifications**: Will be implemented as `aria-live="polite"` regions to announce non-critical feedback (e.g., "Profile updated successfully!") without interrupting screen reader users. Critical alerts might use `aria-live="assertive"`.
    *   **Error Messages**: Clearly associated with their respective input fields using `aria-describedby` and visually placed immediately below the input. Input fields will have `aria-invalid="true"`.
    *   **Loading States**: Visual loading indicators (spinners, progress bars) will be accompanied by `aria-busy="true"` on the relevant element or region, and potentially `aria-label` for screen readers (e.g., "Loading...").

---

### 4. UI.InteractionSpecs

The design prioritizes "操作效率，减少点击步骤" (operational efficiency, reduced clicks) and "实时预览和验证提示" (real-time preview and validation).

*   **State Matrix**:
    *   **Default**: Base visual style as defined by StyleTokens.
    *   **Hover**:
        *   **Buttons**: `background-color` darkens by `5%`, `box-shadow` `shadow-sm` adds a subtle lift. `transition: background-color, box-shadow {motion.duration.fast} {motion.easing.ease-out}`.
        *   **Links**: `text-decoration: underline` thickens slightly or color darkens.
        *   **Cards/List Items**: `background-color` changes to a lighter shade of grey, `box-shadow` `shadow-sm` adds a subtle lift.
        *   **Icons**: Color brightens slightly or a `shadow-xxs` is applied.
    *   **Focus**:
        *   **All Interactive Elements**: Visible 2px `outline` using `color.brand.primary` (or a contrasting high-contrast color if `color.brand.primary` is too close to background). `transition: outline {motion.duration.fast} {motion.easing.ease-out}`. This overrides hover effects.
        *   **Input Fields**: `border-bottom-color` changes to `color.border.active` (blue).
    *   **Active (Click/Press)**:
        *   **Buttons**: `background-color` darkens by `10%`, slight `transform: scale(0.98)`, `box-shadow: none`. `transition: transform, background-color {motion.duration.fast} {motion.easing.ease-in}`.
        *   **Toggle Buttons/Checkboxes**: Visual state changes (e.g., blue fill for checked).
    *   **Disabled**:
        *   **All Interactive Elements**: `opacity: 0.5`, `cursor: not-allowed`. `background-color` often changes to a muted grey. No hover/active effects.
    *   **Loading**:
        *   **Buttons**: Text replaced by an animated spinner, `aria-busy="true"`. Button remains clickable if it's an action that can be interrupted, otherwise `disabled`.
        *   **Content Areas**: Overlay with a spinner or skeleton loader.
    *   **Error**:
        *   **Input Fields**: `border-bottom-color` `color.border.error` (red), accompanying error message in `color.status.danger`.
        *   **General**: Error Notification Bar (UI-047) uses `color.status.danger` background.
    *   **Success**:
        *   **Input Fields**: `border-bottom-color` `color.border.success` (green), optional success message.
        *   **General**: Global Toasts (UI-086) use `color.status.success` styling.

*   **Microinteractions**:
    *   **Transition Duration**: All UI state changes (hover, focus, active) will use `motion.duration.fast` (150ms) for quick, responsive feedback. Complex animations (e.g., modal openings, sidebar slides) will use `motion.duration.normal` (300ms) or `motion.duration.slow` (500ms) for smoothness.
    *   **Shadow Changes**: Subtle `shadow-sm` or `shadow-md` for hover/active states to give depth.
    *   **Scaling**: `transform: scale(0.98)` on button active state, slight `scale(1.02)` on hovered icons.
    *   **Offset/Translate**: Smooth `transform: translateY(-2px)` on hovered items for subtle lift.
    *   **Component Drag & Drop**: Smooth `transform` transitions for component movement, with a ghosted visual representation following the cursor (`motion.duration.normal` {motion.easing.ease-out}).
    *   **Wiring Connection**: Dynamic line drawing effect, possibly a short `pulse` animation on connection points when a wire is successfully attached.
    *   **Simulation Current Flow**: Animated dots or subtle color gradients moving along wires and components to visualize current and voltage.

*   **Feedback Mechanisms**:
    *   **Form Error Notifications**: Real-time validation, displaying inline error messages (UI-002.Error) and highlighting fields as `color.border.error`. Global notification bar (UI-047) for form submission errors.
    *   **Global Toasts**: Non-intrusive `Achievement Notifications` (UI-086) for success or information, appearing at screen corners, auto-dismissing after a set `motion.duration.slow`.
    *   **Success Feedback**: Visual confirmation (e.g., green checkmark, positive message) for successful operations like saving, uploading, or completing challenges.
    *   **Loading Spinners**: For longer operations (e.g., AI generation, 3D model loading), a central spinner or a button-embedded spinner (UI-006.Loading).
    *   **Real-time Previews**: AI-generated designs (UI-044), simulation visual flow (UI-033) provide immediate feedback.
    *   **Haptic Feedback (Mobile)**: Subtle vibrations for critical actions or successful gesture recognition in AR.

---

### 5. UI.ResponsiveRules

The system supports mobile responsive design from 320px to 1920px.

*   **Grid Layout**:
    *   **Desktop (>= 1024px / `breakpoint.lg`)**:
        *   Main content area uses a 12-column flexible grid.
        *   `space.lg` (24px) padding.
        *   Max container width around `breakpoint.xl` (1280px) or `breakpoint.xxl` (1536px) for main content, allowing sidebars (e.g., Component Palette, AI Assistant Panel) to occupy remaining space.
        *   3D Editor Canvas takes precedence, dynamically resizing.
    *   **Tablet (768px - 1023px / `breakpoint.md`)**:
        *   8-column flexible grid.
        *   `space.md` (16px) padding.
        *   Sidebars often collapse into drawers or bottom sheets, accessible via toggle buttons.
        *   Main content areas adapt to fill width.
    *   **Mobile (< 768px / `breakpoint.sm`)**:
        *   4-column flexible grid.
        *   `space.sm` (12px) padding.
        *   Primary navigation collapses into a hamburger menu/drawer.
        *   All sidebars become full-width bottom sheets or slide-in drawers.
        *   Cards and list items reflow to single column where appropriate.
        *   "大按钮设计" translates to full-width buttons on mobile.
*   **Navigation Collapse**:
    *   **Desktop**: Persistent left or top navigation.
    *   **Tablet/Mobile**: Main navigation (e.g., Design Studio, Learning System, Community) collapses into a bottom navigation bar or a full-screen drawer accessible via a hamburger icon. Contextual navigation (e.g., within 3D Editor) might be condensed into floating action buttons or smaller toolbars.
*   **Font/Scaling**:
    *   **Desktop**: `font.size.base` (16px) as standard, scaling up to `xxxl`.
    *   **Tablet**: Base font size scales down to `font.size.sm` (14px) or `xs` (12px) for secondary text if needed, to accommodate more content. Headings scale proportionally.
    *   **Mobile**: `font.size.base` (16px) for readability on smaller screens, with generous line heights. Headings scale down but maintain hierarchy. Text within interactive elements (buttons, inputs) maintains `font.size.base` or larger for touch target size.
*   **Touch Targets**: All interactive elements (buttons, icons, links) will have a minimum touch target size of 44x44px, especially on mobile, regardless of their visual size, for easy finger operation.
*   **AR View**: Exclusively mobile/tablet, optimized for full-screen camera view and touch interactions. Controls are minimal and non-obstructive.

---

### 6. UI.DevNotes

*   **Adherence to Design Tokens**: All UI implementations must strictly use the defined `UI.StyleTokens`. Direct hexadecimal color values, hardcoded font sizes, or arbitrary spacing/shadow values are strictly prohibited. The design system should be the single source of truth for styling.
*   **Full State Implementation**: All described states (hover, focus, active, disabled, loading, error, success) for every interactive component and element must be fully implemented. This includes visual changes, accessibility attributes, and appropriate interaction feedback.
*   **Leverage UI Library Features**: For chosen UI component libraries (e.g., Ant Design or Element Plus), developers should prioritize using their built-in features for states (`<Button loading />`, `<Input status="error" />`), accessibility attributes, and responsive behaviors. Custom implementations should only be used when the library does not provide the required functionality or customization.
*   **Performance Optimization**: Given the 3D rendering, AR, and real-time collaboration, UI performance is critical. Animations should be hardware-accelerated (e.g., `transform`, `opacity`), unnecessary re-renders should be minimized, and complex UI sections should be lazy-loaded where possible.
*   **Cross-Browser & Device Compatibility**: Ensure consistent UI/UX across all specified browsers and mobile devices, especially for 3D and AR components. Degradation strategies for AR on unsupported devices must be handled gracefully in the UI (e.g., showing a message or alternative non-AR flow).
*   **Iconography**: Use a consistent icon set. Electronic component icons specifically need to be clear and easily identifiable. If using SVG icons, ensure they are optimized and accessible.
*   **Microinteractions & Animations**: Implement smooth animations as specified in `UI.InteractionSpecs` and `Special Notes` using CSS transitions/animations or dedicated animation libraries for complex effects (e.g., Three.js/Babylon.js for 3D scene animations). Ensure animations are performant and respect `prefers-reduced-motion` where applicable.

---

### 7. File Directory Structure

Based on the `BelongsTo Screen` column from the UI.Screens & Components table, the unique set of screens (`ScreenSet`) is:

```
ScreenSet = {
  "Registration Page",
  "Login Page",
  "Profile Settings Page",
  "3D Editor Canvas",
  "Report Viewer",
  "Component Library Page",
  "Component Comparison Tool",
  "AR View (Mobile App)",
  "Project Settings Page",
  "Learning System Page",
  "Results Screen",
  "Interactive Tutorial Viewer",
  "Project Gallery Page",
  "Project Details Form",
  "Project Detail Page",
  "Tutorial Resource Library Page",
  "Q&A Forum Page",
  "Question Form",
  "Authorization WebView/Popup"
}
```

The system explicitly mentions "Mobile Browser Compatibility" and "AR Function Device Requirements" (iOS/Android), indicating both `web` and `mobile` platforms. GDPR and Chinese PIPL are mentioned, suggesting internationalization is relevant.

```
apox/
└── ui-pages/
    ├── manifest.json
    └── dist/
        ├── web/
        │   ├── assets/
        │   │   └── i18n/
        │   │       ├── en.json
        │   │       └── zh.json
        │   ├── registration-page/
        │   │   └── index.html
        │   ├── login-page/
        │   │   └── index.html
        │   ├── profile-settings-page/
        │   │   └── index.html
        │   ├── 3d-editor-canvas/
        │   │   └── index.html
        │   ├── report-viewer/
        │   │   └── index.html
        │   ├── component-library-page/
        │   │   └── index.html
        │   ├── component-comparison-tool/
        │   │   └── index.html
        │   ├── project-settings-page/
        │   │   └── index.html
        │   ├── learning-system-page/
        │   │   └── index.html
        │   ├── results-screen/
        │   │   └── index.html
        │   ├── interactive-tutorial-viewer/
        │   │   └── index.html
        │   ├── project-gallery-page/
        │   │   └── index.html
        │   ├── project-details-form/
        │   │   └── index.html
        │   ├── project-detail-page/
        │   │   └── index.html
        │   ├── tutorial-resource-library-page/
        │   │   └── index.html
        │   ├── q-a-forum-page/
        │   │   └── index.html
        │   ├── question-form/
        │   │   └── index.html
        │   └── authorization-webview-popup/
        │       └── index.html
        └── mobile/
            ├── assets/
            │   └── i18n/
            │       ├── en.json
            │       └── zh.json
            ├── registration-page/
            │   └── index.html
            ├── login-page/
            │   └── index.html
            ├── profile-settings-page/
            │   └── index.html
            ├── 3d-editor-canvas/
            │   └── index.html
            ├── report-viewer/
            │   └── index.html
            ├── component-library-page/
            │   └── index.html
            ├── component-comparison-tool/
            │   └── index.html
            ├── ar-view-mobile-app/
            │   └── index.html
            ├── project-settings-page/
            │   └── index.html
            ├── learning-system-page/
            │   └── index.html
            ├── results-screen/
            │   └── index.html
            ├── interactive-tutorial-viewer/
            │   └── index.html
            ├── project-gallery-page/
            │   └── index.html
            ├── project-details-form/
            │   └── index.html
            ├── project-detail-page/
            │   └── index.html
            ├── tutorial-resource-library-page/
            │   └── index.html
            ├── q-a-forum-page/
            │   └── index.html
            ├── question-form/
            │   └── index.html
            └── authorization-webview-popup/
                └── index.html
```

---

### 8. manifest.json Structure Template

```json
{
  "projectSlug": "wiring-king",
  "assetsManifest": {
    "i18n": [
      "dist/web/assets/i18n/{locale}.json",
      "dist/mobile/assets/i18n/{locale}.json"
    ]
  },
  "pages": [
    {
      "platform": "web",
      "slug": "registration-page",
      "displayName": "Registration Page",
      "uxIds": ["UX-001"],
      "uiIds": ["UI-001", "UI-002", "UI-003", "UI-004", "UI-005", "UI-006"],
      "file": "dist/web/registration-page/index.html",
      "route": "/register"
    },
    {
      "platform": "web",
      "slug": "login-page",
      "displayName": "Login Page",
      "uxIds": ["UX-002", "UX-003"],
      "uiIds": ["UI-007", "UI-008", "UI-009", "UI-010", "UI-011", "UI-012", "UI-013"],
      "file": "dist/web/login-page/index.html",
      "route": "/login"
    },
    {
      "platform": "web",
      "slug": "profile-settings-page",
      "displayName": "Profile Settings Page",
      "uxIds": ["UX-004"],
      "uiIds": ["UI-014", "UI-015", "UI-016", "UI-017", "UI-018"],
      "file": "dist/web/profile-settings-page/index.html",
      "route": "/profile/settings"
    },
    {
      "platform": "web",
      "slug": "3d-editor-canvas",
      "displayName": "3D Editor Canvas",
      "uxIds": ["UX-005", "UX-006", "UX-007", "UX-008", "UX-009", "UX-010", "UX-011", "UX-013", "UX-014", "UX-015", "UX-016", "UX-024", "UX-027", "UX-028"],
      "uiIds": ["UI-019", "UI-020", "UI-021", "UI-022", "UI-023", "UI-024", "UI-025", "UI-026", "UI-027", "UI-028", "UI-029", "UI-030", "UI-031", "UI-032", "UI-033", "UI-034", "UI-035", "UI-036", "UI-037", "UI-041", "UI-042", "UI-043", "UI-044", "UI-045", "UI-046", "UI-047", "UI-048", "UI-049", "UI-050", "UI-070", "UI-071", "UI-079", "UI-080", "UI-084"],
      "file": "dist/web/3d-editor-canvas/index.html",
      "route": "/design/editor"
    },
    {
      "platform": "web",
      "slug": "report-viewer",
      "displayName": "Report Viewer",
      "uxIds": ["UX-012"],
      "uiIds": ["UI-039", "UI-040"],
      "file": "dist/web/report-viewer/index.html",
      "route": "/design/report"
    },
    {
      "platform": "web",
      "slug": "component-library-page",
      "displayName": "Component Library Page",
      "uxIds": ["UX-017", "UX-018", "UX-020"],
      "uiIds": ["UI-051", "UI-052", "UI-053", "UI-054", "UI-055", "UI-056", "UI-057", "UI-061"],
      "file": "dist/web/component-library-page/index.html",
      "route": "/components"
    },
    {
      "platform": "web",
      "slug": "component-comparison-tool",
      "displayName": "Component Comparison Tool",
      "uxIds": ["UX-019"],
      "uiIds": ["UI-058", "UI-059", "UI-060"],
      "file": "dist/web/component-comparison-tool/index.html",
      "route": "/components/compare"
    },
    {
      "platform": "web",
      "slug": "project-settings-page",
      "displayName": "Project Settings Page",
      "uxIds": ["UX-025", "UX-026"],
      "uiIds": ["UI-072", "UI-073", "UI-074", "UI-075", "UI-076", "UI-077", "UI-078", "UI-018"],
      "file": "dist/web/project-settings-page/index.html",
      "route": "/project/settings"
    },
    {
      "platform": "web",
      "slug": "learning-system-page",
      "displayName": "Learning System Page",
      "uxIds": ["UX-028", "UX-029", "UX-031"],
      "uiIds": ["UI-081", "UI-082", "UI-083", "UI-087", "UI-088", "UI-092", "UI-093"],
      "file": "dist/web/learning-system-page/index.html",
      "route": "/learn"
    },
    {
      "platform": "web",
      "slug": "results-screen",
      "displayName": "Results Screen",
      "uxIds": ["UX-028"],
      "uiIds": ["UI-085"],
      "file": "dist/web/results-screen/index.html",
      "route": "/learn/results"
    },
    {
      "platform": "web",
      "slug": "interactive-tutorial-viewer",
      "displayName": "Interactive Tutorial Viewer",
      "uxIds": ["UX-030"],
      "uiIds": ["UI-090", "UI-091"],
      "file": "dist/web/interactive-tutorial-viewer/index.html",
      "route": "/learn/tutorial"
    },
    {
      "platform": "web",
      "slug": "project-gallery-page",
      "displayName": "Project Gallery Page",
      "uxIds": ["UX-032"],
      "uiIds": ["UI-094", "UI-095"],
      "file": "dist/web/project-gallery-page/index.html",
      "route": "/community/gallery"
    },
    {
      "platform": "web",
      "slug": "project-details-form",
      "displayName": "Project Details Form",
      "uxIds": ["UX-032"],
      "uiIds": ["UI-096", "UI-097", "UI-098", "UI-099", "UI-100", "UI-101"],
      "file": "dist/web/project-details-form/index.html",
      "route": "/community/upload"
    },
    {
      "platform": "web",
      "slug": "project-detail-page",
      "displayName": "Project Detail Page",
      "uxIds": ["UX-033"],
      "uiIds": ["UI-102", "UI-103", "UI-104", "UI-105", "UI-106"],
      "file": "dist/web/project-detail-page/index.html",
      "route": "/community/project/:id"
    },
    {
      "platform": "web",
      "slug": "tutorial-resource-library-page",
      "displayName": "Tutorial Resource Library Page",
      "uxIds": ["UX-034"],
      "uiIds": ["UI-107", "UI-108", "UI-109", "UI-110", "UI-111"],
      "file": "dist/web/tutorial-resource-library-page/index.html",
      "route": "/community/resources"
    },
    {
      "platform": "web",
      "slug": "q-a-forum-page",
      "displayName": "Q&A Forum Page",
      "uxIds": ["UX-035"],
      "uiIds": ["UI-112", "UI-113", "UI-118"],
      "file": "dist/web/q-a-forum-page/index.html",
      "route": "/community/qna"
    },
    {
      "platform": "web",
      "slug": "question-form",
      "displayName": "Question Form",
      "uxIds": ["UX-035"],
      "uiIds": ["UI-114", "UI-115", "UI-116", "UI-117"],
      "file": "dist/web/question-form/index.html",
      "route": "/community/qna/ask"
    },
    {
      "platform": "web",
      "slug": "authorization-webview-popup",
      "displayName": "Authorization WebView Popup",
      "uxIds": ["UX-003"],
      "uiIds": ["UI-013"],
      "file": "dist/web/authorization-webview-popup/index.html",
      "route": "/auth/external"
    },
    {
      "platform": "mobile",
      "slug": "registration-page",
      "displayName": "Registration Page",
      "uxIds": ["UX-001"],
      "uiIds": ["UI-001", "UI-002", "UI-003", "UI-004", "UI-005", "UI-006"],
      "file": "dist/mobile/registration-page/index.html",
      "deeplink": "app://register"
    },
    {
      "platform": "mobile",
      "slug": "login-page",
      "displayName": "Login Page",
      "uxIds": ["UX-002", "UX-003"],
      "uiIds": ["UI-007", "UI-008", "UI-009", "UI-010", "UI-011", "UI-012", "UI-013"],
      "file": "dist/mobile/login-page/index.html",
      "deeplink": "app://login"
    },
    {
      "platform": "mobile",
      "slug": "profile-settings-page",
      "displayName": "Profile Settings Page",
      "uxIds": ["UX-004"],
      "uiIds": ["UI-014", "UI-015", "UI-016", "UI-017", "UI-018"],
      "file": "dist/mobile/profile-settings-page/index.html",
      "deeplink": "app://profile/settings"
    },
    {
      "platform": "mobile",
      "slug": "3d-editor-canvas",
      "displayName": "3D Editor Canvas",
      "uxIds": ["UX-005", "UX-006", "UX-007", "UX-008", "UX-009", "UX-010", "UX-011", "UX-013", "UX-014", "UX-015", "UX-016", "UX-024", "UX-027", "UX-028"],
      "uiIds": ["UI-019", "UI-020", "UI-021", "UI-022", "UI-023", "UI-024", "UI-025", "UI-026", "UI-027", "UI-028", "UI-029", "UI-030", "UI-031", "UI-032", "UI-033", "UI-034", "UI-035", "UI-036", "UI-037", "UI-041", "UI-042", "UI-043", "UI-044", "UI-045", "UI-046", "UI-047", "UI-048", "UI-049", "UI-050", "UI-070", "UI-071", "UI-079", "UI-080", "UI-084"],
      "file": "dist/mobile/3d-editor-canvas/index.html",
      "deeplink": "app://design/editor"
    },
    {
      "platform": "mobile",
      "slug": "report-viewer",
      "displayName": "Report Viewer",
      "uxIds": ["UX-012"],
      "uiIds": ["UI-039", "UI-040"],
      "file": "dist/mobile/report-viewer/index.html",
      "deeplink": "app://design/report"
    },
    {
      "platform": "mobile",
      "slug": "component-library-page",
      "displayName": "Component Library Page",
      "uxIds": ["UX-017", "UX-018", "UX-020"],
      "uiIds": ["UI-051", "UI-052", "UI-053", "UI-054", "UI-055", "UI-056", "UI-057", "UI-061"],
      "file": "dist/mobile/component-library-page/index.html",
      "deeplink": "app://components"
    },
    {
      "platform": "mobile",
      "slug": "component-comparison-tool",
      "displayName": "Component Comparison Tool",
      "uxIds": ["UX-019"],
      "uiIds": ["UI-058", "UI-059", "UI-060"],
      "file": "dist/mobile/component-comparison-tool/index.html",
      "deeplink": "app://components/compare"
    },
    {
      "platform": "mobile",
      "slug": "ar-view-mobile-app",
      "displayName": "AR View (Mobile App)",
      "uxIds": ["UX-021", "UX-022", "UX-023"],
      "uiIds": ["UI-062", "UI-063", "UI-064", "UI-065", "UI-066", "UI-067", "UI-068", "UI-069"],
      "file": "dist/mobile/ar-view-mobile-app/index.html",
      "deeplink": "app://ar/view"
    },
    {
      "platform": "mobile",
      "slug": "project-settings-page",
      "displayName": "Project Settings Page",
      "uxIds": ["UX-025", "UX-026"],
      "uiIds": ["UI-072", "UI-073", "UI-074", "UI-075", "UI-076", "UI-077", "UI-078", "UI-018"],
      "file": "dist/mobile/project-settings-page/index.html",
      "deeplink": "app://project/settings"
    },
    {
      "platform": "mobile",
      "slug": "learning-system-page",
      "displayName": "Learning System Page",
      "uxIds": ["UX-028", "UX-029", "UX-031"],
      "uiIds": ["UI-081", "UI-082", "UI-083", "UI-087", "UI-088", "UI-092", "UI-093"],
      "file": "dist/mobile/learning-system-page/index.html",
      "deeplink": "app://learn"
    },
    {
      "platform": "mobile",
      "slug": "results-screen",
      "displayName": "Results Screen",
      "uxIds": ["UX-028"],
      "uiIds": ["UI-085"],
      "file": "dist/mobile/results-screen/index.html",
      "deeplink": "app://learn/results"
    },
    {
      "platform": "mobile",
      "slug": "interactive-tutorial-viewer",
      "displayName": "Interactive Tutorial Viewer",
      "uxIds": ["UX-030"],
      "uiIds": ["UI-090", "UI-091"],
      "file": "dist/mobile/interactive-tutorial-viewer/index.html",
      "deeplink": "app://learn/tutorial"
    },
    {
      "platform": "mobile",
      "slug": "project-gallery-page",
      "displayName": "Project Gallery Page",
      "uxIds": ["UX-032"],
      "uiIds": ["UI-094", "UI-095"],
      "file": "dist/mobile/project-gallery-page/index.html",
      "deeplink": "app://community/gallery"
    },
    {
      "platform": "mobile",
      "slug": "project-details-form",
      "displayName": "Project Details Form",
      "uxIds": ["UX-032"],
      "uiIds": ["UI-096", "UI-097", "UI-098", "UI-099", "UI-100", "UI-101"],
      "file": "dist/mobile/project-details-form/index.html",
      "deeplink": "app://community/upload"
    },
    {
      "platform": "mobile",
      "slug": "project-detail-page",
      "displayName": "Project Detail Page",
      "uxIds": ["UX-033"],
      "uiIds": ["UI-102", "UI-103", "UI-104", "UI-105", "UI-106"],
      "file": "dist/mobile/project-detail-page/index.html",
      "deeplink": "app://community/project/:id"
    },
    {
      "platform": "mobile",
      "slug": "tutorial-resource-library-page",
      "displayName": "Tutorial Resource Library Page",
      "uxIds": ["UX-034"],
      "uiIds": ["UI-107", "UI-108", "UI-109", "UI-110", "UI-111"],
      "file": "dist/mobile/tutorial-resource-library-page/index.html",
      "deeplink": "app://community/resources"
    },
    {
      "platform": "mobile",
      "slug": "q-a-forum-page",
      "displayName": "Q&A Forum Page",
      "uxIds": ["UX-035"],
      "uiIds": ["UI-112", "UI-113", "UI-118"],
      "file": "dist/mobile/q-a-forum-page/index.html",
      "deeplink": "app://community/qna"
    },
    {
      "platform": "mobile",
      "slug": "question-form",
      "displayName": "Question Form",
      "uxIds": ["UX-035"],
      "uiIds": ["UI-114", "UI-115", "UI-116", "UI-117"],
      "file": "dist/mobile/question-form/index.html",
      "deeplink": "app://community/qna/ask"
    },
    {
      "platform": "mobile",
      "slug": "authorization-webview-popup",
      "displayName": "Authorization WebView Popup",
      "uxIds": ["UX-003"],
      "uiIds": ["UI-013"],
      "file": "dist/mobile/authorization-webview-popup/index.html",
      "deeplink": "app://auth/external"
    }
  ]
}
```