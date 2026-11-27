# Develop and edit Python plugins

## Entry point

Develop in `<id>.py` and ship the same UTF-8 Python text as `<id>.plugin`. The SDK tokenizes top-level assignments to known metadata keys and parses those statements via AST before importing the module. Use ordinary `=` assignments with literal values. For example, `__requirements__ = ["requests", "pillow"]` is supported. Keep one concrete `BasePlugin` subclass visible in the entry module and import helpers without exposing additional subclasses there. Required fields are `__id__` and `__name__`. IDs match `[A-Za-z][A-Za-z0-9_-]{1,31}` and must be available as module names in the host.

Optional fields include `__description__`, `__author__`, `__version__`, `__icon__`, `__app_version__`, `__sdk_version__`, `__requirements__` and `__category__`. Version constraints are strings such as `">=12.5.1"`. Legacy `__min_version__` specifies a minimum app version. Icons use a sticker-pack name and index, such as `exteraPlugins/1`. Catalog categories accept one to three values from `appearance`, `chats`, `media`, `privacy`, `tools`, `integrations`, `fun`, and `libraries`.

```python
from base_plugin import BasePlugin
from ui.settings import Switch

__id__ = "compact_preview"
__name__ = "Compact Preview"
__version__ = "1.0.0"
__app_version__ = ">=12.5.1"
__sdk_version__ = ">=1.4.4.3"
__category__ = "appearance"


class CompactPreviewPlugin(BasePlugin):
    def on_plugin_load(self):
        self.logger.info("Compact Preview enabled")

    def create_settings(self):
        return [
            Switch(key="compact_mode", text="Compact mode", default=False),
        ]
```

## Lifecycle and UI

- Register hooks, listeners, and background work in `on_plugin_load`. `on_app_event` receives `AppEvent.START/STOP/PAUSE/RESUME`. Make `on_plugin_unload` safe after partial initialization. Cancel owned tasks, listeners, observers and timers.
- Return `ui.settings` rows from `create_settings()`: `Header`, `Divider`, `Switch`, `Selector`, `Input`, `Text`, `EditText`, or `Custom`. A `Selector` persists an index, so preserve option order or migrate the saved value. Use `get_setting` and `set_setting`. Use `reload_settings=True` when page structure changes. Reuse a `SimpleSettingFactory` across page builds and `release()` a temporary one after its screens close. Check each control's callback signature.
- Use `MenuItemData` and `MenuItemType`. Verify the menu context and handle absent optional values. The SDK removes menus and Java hooks registered through its API on unload. Clean up direct registrations yourself.
- Use `android_utils.run_on_ui_thread` for UI and `client_utils.run_on_queue` for expensive work. Before applying a background result, check that the plugin is still active and the screen is current. Use `ui.alert` and `ui.bulletin` helpers with the target SDK signatures.
- In SDK 1.4.6.5, these queue helpers bind plugin-owned work to the load lifecycle and return cancellable handles on successful scheduling. `send_request` binds its callback and cancels the request when its scope closes. Work already executing can continue. Use `self.stop_event` for cooperative cancellation of custom work and `self.register_cleanup(callback)` after acquiring resources. The engines close the scope before calling `on_plugin_unload`. If overriding `__init__` is necessary, call `super().__init__()` and register resources in `on_plugin_load`, after the host has assigned `self.id`.
- Settings callbacks receive the changed value (`bool` for `Switch`, `int` for `Selector`, `str` for `Input` and `EditText`). `Text.on_click` receives a `View`; `Text.create_sub_fragment` takes no arguments and returns rows. Set `link_alias` on a supported row when using settings deep links. Check `ui/settings.py` and `PluginSettingsActivity.kt` for the target build.

## Hooks and accounts

- Register outgoing message handling with `self.add_on_send_message_hook()` and implement `on_send_message_hook(self, account, params)`. For TL hooks, `self.add_hook(name, match_substring=False, priority=0)` uses the Java simple class name, such as `TL_messages_getHistory`. `pre_request_hook(self, name, account, request)` and `post_request_hook(self, name, account, response, error)` share the request name. `on_update_hook(self, name, account, update)` and `on_updates_hook(self, name, account, updates)` use the individual update and container names respectively. Event hooks run in descending priority, with plugin ID ascending for ties.
- Return `HookResult()` outside the target case. Supply the field that matches the callback when using `MODIFY` (`params`, `request`, `response`/`error`, `update` or `updates`). For sends, pre-requests and updates, `CANCEL` makes dispatch return `null` and `MODIFY_FINAL` passes the last result straight back to the caller. Check the Java caller for its handling of `null`. Post-request hooks in 13.2.2 handle modification strategies only. The `.plugin` engine preserves response and error as a pair. Elyx's post-request `MODIFY` branch constructs a `HookResult` with the response alone and compares the enum to a string for `MODIFY_FINAL`, so verify response-changing Elyx hooks on the target before relying on them.
- For actions triggered by a hook, use `self.client(account)` or pass the event's `account` explicitly, including inside queued callbacks. In 1.4.6.5 `get_hook_account()` exposes the callback context, while omitted account arguments still resolve to the selected UI account. Pass the `NotificationCenterDelegate` account explicitly too. Account-bound helpers require SDK 1.4.5.0+. The selected account is appropriate for a UI action explicitly scoped to it.
- `send_request` takes a TLObject and a callback with `response` and `error`. Handle both outcomes and log error codes or sanitized diagnostics.

## Java, data and dependencies

- Resolve the exact Java class and overload in the target build before using `hook_utils` or reflection. Check primitive and boxed argument types. `MethodHook` wraps before/after callbacks. `MethodReplacement` replaces the implementation. For early removal call `self.unhook_method(handle)`. If a signature is missing, skip only the feature that relies on it and log the reason.
- Use the class proxy DSL in `extera_utils.classes` for Java subclasses, including `Base`, `java_subclass` and `joverride`. `new_instance()` returns the Python peer. Pass `.java` to Java where required. DexMaker generates the proxy class, while the Python implementation stays in Python.
- Resolve files through `file_utils` or `elyx`. Use `IntentsManager` from `intents` for incoming Android intents when needed. Filter by action or URI and remove owned registrations. Use `extera_utils.text_formatting.parse_text` for markup and pass the parsed entities with the plain text. For manually built entities, check UTF-16 offsets around emoji.
- Declare dependencies in `__requirements__`. The host parses these declarations before its PIP controller resolves pure-Python wheels into shared storage. Verify complex specifiers against the target parser. Check already provided packages, Python 3.11 compatibility and version conflicts with other plugins.

## Partial Java hooks

For an interception limited to one instruction in a containing method, see `plugins-pysdk/examples/partial_hooks_demo.plugin`. Its declared minimums are app 13.2.1 and SDK 1.4.6.4. Verify the containing method and instruction on the target build, especially after an app update.

- `hook_call_site` intercepts calls to a particular callee inside the containing method. `hook_field_read` and `hook_field_write` intercept field accesses there. `hook_string_constant` replaces a matching literal and `hook_return_value` transforms a return value. Resolve reflection targets with `hook_utils.get_method` and `get_field`. Use binary names such as `org.telegram.tgnet.TLRPC$User`, and use strings such as `int` and `int[]` for primitive parameters.
- `occurrence=-1` selects all matches. A nonnegative value selects by zero-based bytecode order. The callback receives a `PartialChain`. Use `chain.proceed()` to preserve the original operation, or `chain.proceed(*args)` with the exact parameter count and compatible Java types. A field-write callback calls `chain.proceed(value)` for the write to occur. A read or return-value callback returns the value the caller should receive.
- Check the returned handle and runtime logs. Remove a partial hook early with `self.unhook_partial(handle)`. The controller removes remaining tracked handles during plugin cleanup.

[Plugin Class](https://plugins.exteragram.app/docs/plugin-class) · [Multi-account](https://plugins.exteragram.app/docs/multi-account) · [Plugin Settings](https://plugins.exteragram.app/docs/plugin-settings) · [Client Utilities](https://plugins.exteragram.app/docs/client-utils) · [Class Proxy](https://plugins.exteragram.app/docs/class-proxy) · [Xposed](https://plugins.exteragram.app/docs/xposed-hooking)
