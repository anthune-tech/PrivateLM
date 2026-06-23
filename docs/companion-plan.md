# AI Companion — Future Feature Plan

## Overview
Transform PrivateLM from a generic AI chat into a personalized AI companion with personality, memory, voice, and proactive interaction.

---

## Phase 1 — Companion Basics

### New Files
- `lib/models/companion_profile.dart` — data model (id, name, avatar, personality prompt, greeting)
- `lib/views/companion_settings_view.dart` — create/edit companion profiles UI

### Changes
| File | What |
|---|---|
| `lib/core/constants.dart` | Add `companions` Hive box key, companion setting keys |
| `lib/models/chat_session.dart` | Add `companionId` field |
| `lib/services/hive_service.dart` | Register companion box |
| `lib/controllers/settings_controller.dart` | Add companion selector state |
| `lib/controllers/chat_controller.dart` | Inject companion personality into system prompt, use companion greeting on empty chat |
| `lib/views/settings_view.dart` | Add companion profile management section |
| `lib/views/chat_view.dart` | Show companion name/avatar in app bar, companion greeting on empty state |

---

## Phase 2 — Memory

### New Files
- `lib/models/user_fact.dart` — fact data model (key, value, category)
- `lib/services/memory_service.dart` — fact extraction, storage, prompt injection

### Changes
| File | What |
|---|---|
| `lib/core/constants.dart` | Add `user_facts` Hive box key |
| `lib/services/hive_service.dart` | Register user_facts box |
| `lib/controllers/chat_controller.dart` | Call memory service before generation, append relevant facts to system prompt |
| `lib/controllers/settings_controller.dart` | Add memory viewer state |
| `lib/views/settings_view.dart` | Add memory viewer UI (see what companion remembers) |
| `lib/main.dart` | Register `MemoryService` |

---

## Phase 3 — Interactive

### Changes
| File | What |
|---|---|
| `pubspec.yaml` | Add `flutter_tts` dependency |
| `lib/widgets/chat_bubble.dart` | Add emoji reaction buttons (long-press: ❤️😂👍😮😢🙏), TTS speaker icon on each AI message |
| `lib/models/chat_message.dart` | Add `reactions` field (Map<String, int> of emoji → count) |
| `lib/views/chat_view.dart` | Add emoji picker overlay, TTS auto-play option in settings |
| `lib/controllers/chat_controller.dart` | Handle reaction saves/updates, TTS trigger |

---

## Phase 4 — Proactive Check-ins

### Changes
| File | What |
|---|---|
| `lib/services/image_generation_notification_service.dart` | Reuse notification infrastructure, add companion check-in scheduler |
| `lib/controllers/settings_controller.dart` | Add check-in interval setting slider (off / 1h / 3h / 6h / 12h / 24h) |
| `lib/views/settings_view.dart` | Add check-in interval slider in companion settings section |
| `lib/main.dart` | Initialize check-in scheduler on app start |
| `lib/controllers/chat_controller.dart` | Auto-generate companion greeting when opened from notification |

---

## Design Notes

- **Default companion**: "Private" — friendly, helpful, conversational
- **Personality injection**: Companion prompt prepended to system prompt before user message
- **Memory injection**: Facts appended as "The user's known info: {name=John, likes=pizza}" in system prompt context
- **Greeting flow**: On new chat → show companion greeting ("Hey John! What's on your mind?") instead of generic "Hello"
- **TTS**: Tap speaker icon on message bubble to read aloud. Optional auto-play per-message.
- **Reactions**: Persisted in Hive, shown as small badge overlays on message bubbles
