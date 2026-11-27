# Verify plugin behavior against exteraGram source

The inspected [exteraGram source checkout](https://github.com/exterasquad/exteragram) is at commit `b4d852f48f2734a0bee1a74a0939be621612262a` (exteraGram 13.2.2). Use the checkout that matches the user's target when available. Check `gradle.properties` for the app version, `plugins-pysdk/src/_sdk_version.py` for the bundled SDK, `build.gradle` for Chaquopy and `TMessagesProj/gradle/extera-python.gradle` for Python. The SDK can update independently of the APK, so confirm the installed SDK in the target client when testing.

| To verify | Read in the checkout |
| --- | --- |
| Public imports and callback signatures | `plugins-pysdk/src/base_plugin.py`, `client_utils.py`, `android_utils.py`, `hook_utils.py`, and `ui/settings.py` under the same SDK directory |
| `.plugin` loading and metadata | `plugins-pysdk/src/extera_utils/metadata_parser.py`, `PythonPluginsEngine.kt` |
| Event ordering, plugin activity, menus and cleanup | `PluginsController.kt`, `hooks/`, `utils/MenuContextBuilder.kt` |
| Settings rendering and storage | `ui/PluginSettingsActivity.kt`, `models/`, `plugins-pysdk/src/plugin_settings.py`, `plugins-pysdk/src/elyxcore/settings.py` |
| Elyx manifest, imports, and lifecycle | `plugins-pysdk/src/elyxcore/_plugin.py`, `_importer.py`, `_plugin_engine.py` and `_dev_server.py` |
| Partial hooks and source-side tests | `plugins-pysdk/examples/partial_hooks_demo.plugin` and `plugins-pysdk/tests/` |

Host Kotlin paths in the table are relative to `TMessagesProj/src/full/java/com/exteragram/messenger/plugins/`. Telegram Android classes live under `TMessagesProj/src/main/java/org/telegram/`. The `full` flavour supplies the plugin runtime.

## Locate the Java call site

1. Find the concrete class and its callers. Start with `ui/ChatActivity.java` for the open chat, `ui/Cells/ChatMessageCell.java` for message rendering, `ui/ProfileActivity.java` for profiles, `ui/LaunchActivity.java` for navigation and `messenger/NotificationCenter.java` for observers. Look for TL classes in both `tgnet/TLRPC.java` and `tgnet/tl/`.
2. Read the declaration and callers to verify the owner, overload, static or instance receiver, primitive versus boxed types, arrays, nullability, and timing. For example, `rg -n 'buildLayout\(' TMessagesProj/src/main/java/org/telegram/ui/Cells/DialogCell.java` locates `public void buildLayout()` and its callers. Its no-argument overload resolves via `get_method("org.telegram.ui.Cells.DialogCell", "buildLayout")` in the inspected checkout.
3. Trace event hooks to `tgnet/ConnectionsManager.java` for requests and responses, `messenger/SendMessagesHelper.java` for `SendMessageParams`, and `messenger/MessagesController.java` for update containers and individual updates. Check both host engines when the plugin can ship in either format. Read how the Java caller uses a modified value or handles a cancellation before selecting a strategy.
4. For menus, follow the `MenuContextBuilder` calls for the exact UI surface. `from(fragment)` supplies `fragment`, `account` and `context` when available. Builders can add `dialog_id`, `message`, `groupedMessages`, `user`/`userId` and `chat`/`chatId`. Read only the keys supplied at that call site and pass its account explicitly for Telegram actions.

Use `plugins-pysdk/README.md` for SDK maintenance and host tests. For changed hooks and UI, confirm the signature, callback behavior and cleanup on the target device.
