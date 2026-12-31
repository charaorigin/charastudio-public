# CHANGELOG
## v1.4.4 - 2026-12-28
+ [Added] **Visual novels**: Import a novel, generate scripts and storyboards by chapter, and manage character portraits and expressions.
+ [Added] **MCP setup**: Browse available tools and copy settings for Codex, Claude, and other clients.
+ [Added] In **Settings → File storage**, you can see how much space each module uses and move local files and the database to a new folder.
+ [Changed] **Light blue theme**: Updated colors and typography for clearer navigation and model lists in light and dark modes.
+ [Changed] **Update dialog**: Browse past releases and see Chinese release notes when the interface is set to Chinese.

## v1.4.3 - 2026-12-15
+ [Changed] Model billing is now priced in USD; model prices and usage costs are displayed in USD, while points use a fixed rate of 100 points = $1.00 USD and are used only for top-up and deduction bookkeeping
+ [Changed] Improved price and cost display: decimals scale with the amount to avoid display/charge mismatches caused by rounding, and models not yet synced to the new pricing schema show "—" temporarily
+ [Changed] Fixed several known bugs

## v1.4.2 - 2026-12-09
+ [Changed] Updated the API server address. Please upgrade to this version, as previous versions are no longer available

## v1.4.1 - 2026-11-18
+ [Changed] Fixed macOS build issues
+ [Changed] Fixed several known bugs

## v1.4.0 - 2026-11-15
+ [Added] Desktop pet feature migrated to a standalone software charabuddy.com
+ [Added] Multimodal support for language models
+ [Added] Media task MCP interface feature
+ [Changed] Optimized Buddy module, added screen visual recognition
+ [Changed] Fixed several known bugs

## v1.3.8 - 2026-10-30
+ [Added] Video workbench feature module
+ [Added] Character story module
+ [Changed] Optimized story workbench features
+ [Changed] Fixed several known bugs

## v1.3.5 - 2026-10-07
+ [Added] Book analysis feature module
+ [Added] Workbench skill module
+ [Changed] Optimized story workbench features
+ [Changed] Fixed several known bugs

## v1.3.0 - 2026-09-31
+ [Added] Comic workbench and canvas features
+ [Changed] Optimized story workbench features
+ [Changed] Fixed several known bugs

## v1.2.2 - 2026-09-15
+ [Changed] Fixed several known bugs
+ [Changed] Optimized character creation features
+ [Changed] Optimized desktop character features, including desktop character creation, sprite sheet creation, and desktop character interactions

## v1.2.0 - 2026-09-01#
+ [Changed] Fixed several known bugs
+ [Changed] Optimized file and data storage logic
+ [Added] Desktop character features, including desktop character creation, sprite sheet creation, and desktop character interactions
+ [Added] User onboarding module, including a character creation onboarding tutorial

## v1.1.1 - 2026-08-10
+ [Changed] Fixed several known bugs
+ [Changed] Removed guest login feature
+ [Added] i18n optimization and Korean language support

## v1.1.0 - 2026-08-06
+ [Changed] Full UI overhaul for improved visual effects and interaction experience
+ [Changed] Refactored character creation flow with a step-by-step authoring experience
+ [Added] CharaGateway official model provider for one-click integration
+ [Added] Membership center: points system, quota management, subscription upgrades
+ [Added] Payment system: product browsing, payment method selection, QR code payment
+ [Added] Google account quick login
+ [Added] Notifications and announcements: system notifications and bulletin viewing
+ [Added] Project management and workbench: project creation, tabbed display for characters/stories/assets, project statistics
+ [Added] Visual canvas: drag-and-drop node editing, canvas toolbar, right-click menu
+ [Added] Story module: story authoring system with outline editing, chapter management, and AI assistance
+ [Added] Social sharing: share character cards/stories to Discord, Telegram, X, Instagram, LINE, and Xiaohongshu with one click
+ [Added] Legal compliance: Terms of Service, Privacy Policy, Acceptable Use Policy
+ [Added] i18n optimization and Korean language support

## v1.0.0 - 2026-06-03

+ [Added] Character creation, editing, deletion, and complete information management (basic info, background story, personality, appearance, life events, relationships, metadata).
+ [Added] Preset + custom tag system (personality traits, strengths/weaknesses, habits, body type, hairstyle, skin tone, eye color, features, accessories, etc.) with quick filtering.
+ [Added] Character relationship management with add, edit, and delete capabilities.
+ [Added] AI-assisted character creation: auto-generate background stories, personality analysis, relationship suggestions, and character concept tips.
+ [Added] Markdown editor with structured field parsing.
+ [Added] Character gallery: upload local images (JPG, PNG, WebP, max 10MB per file).
+ [Added] AI image generation for characters: two-step generation (LLM prompt generation -> image model output), supporting portrait, four-view, expressions, poses, story nodes, and more, with art style, aspect ratio, and generation parameter controls.
+ [Added] Gallery management: batch delete, set as cover, preview.
+ [Added] Real-time character chat with streaming responses for a smooth experience.
+ [Added] Multi-session management: create new sessions, switch between sessions, delete sessions.
+ [Added] Chat export functionality.
+ [Added] Character profile import/export for easy backup and sharing.
+ [Added] Chat mode switching: roleplay and story narration modes.
+ [Added] Model selection: specify the language model for generation.
+ [Added] Generation parameter controls: Temperature, Max Tokens, TopP, minimum output length.
+ [Added] System prompt template editor: view, edit, and reset system prompts for deep customization of character behavior.
+ [Added] Model management: configure language models (LLM), image generation models, and ComfyUI models with OpenAI-compatible API, supporting local or cloud services.
+ [Added] Account system: registration, login, profile management.
+ [Added] Data export: export user data for backup.
+ [Added] Internationalization: Chinese (Simplified), English, Japanese with real-time switching without restart.
+ [Added] UI style preference customization.
+ [Added] Automatic update detection and notifications.
