# Agent control

From v0.1.0-alpha.20. Give a compatible AI agent a TideDesk display to work on. It can inspect a window, click or drag a control, send a shortcut and write Unicode into supported text fields. Choose this computer for direct access, or connect through the viewer to work on a remote host.

## This computer

This mode acts as you, on your own desktop: the sharing permissions a host gives a viewer do not apply here. Only start it for an agent you would let use your computer, and stop it from its control window. On Windows, nothing is read or typed while your computer is locked or another desktop has the input.

On Linux X11, screenshots, pointer and keyboard input, and Unicode edits in supported fields have been tested both directly and through the viewer. On Windows, this build has been tested on an inactive desktop, where it refused to read or type, and with a viewer that had no connected host, which refused requests for this computer. Capture, pointer and keyboard input, and Unicode edits in native Edit fields still need testing on an unlocked Windows desktop.

Start TideDesk once to accept the terms, then configure your agent's local MCP command to start the TideDesk executable with the arguments `mcp` and `--local`.

For a client that reads an `mcpServers` configuration, replace the example path with the location of your executable.

```json
{
  "mcpServers": {
    "tidedesk": {
      "command": "C:\\Tools\\TideDesk\\tidedesk.exe",
      "args": ["mcp", "--local"]
    }
  }
}
```

TideDesk opens an agent control window. **Stop agent control** or close that window to end the connection. Start the configured command again for a new session.

Call `list_displays` to select a local monitor, then pass its `target` to `screenshot`. Supply `region` to read only those pixels from the desktop. For example, `{"x":40,"y":60,"width":320,"height":160}` with `scale` set to `"1/2"` returns a 160 × 80 PNG. This mode opens no remote desktop session. Linux local screenshots require X11. On Windows, the control window must belong to the active input desktop to read its display.

For pointer input, call `observe_point` with the selected display's `target` and its physical `x` and `y` coordinates. Use the returned PNG to inspect the intended control. The observation is single-use and expires after 30 seconds. A new point observation replaces the previous one.

Pass the same display target and the returned `observation` to `pointer_action`. Choose one action:

| Action | Example `action` argument |
| --- | --- |
| Move the pointer | `{"kind":"move"}` |
| Click | `{"kind":"click","button":"left"}` |
| Scroll up two steps | `{"kind":"scroll","lines":2}` |

For a left-button drag, first observe the starting point. Call `observe_point` again at the destination, on the same display, with `drag_from` set to the first observation. Inspect the destination image, then use its observation with `pointer_action` and `{"kind":"drag"}`. Both endpoints must still match, and the 30-second limit starts with the first observation. The result shows the destination region after the button is released.

A click, drag or scroll returns a fresh regional PNG with `region_changed` when nearby pixels change. Inspect the image to determine whether the application did what you wanted. A `feedback_timeout` means input was sent and the region stayed visually unchanged for one second. Recheck the application before repeating it. If the pointer moved, the window changed, or the observed pixels changed before input, observe the point again. Close the control window to end the session.

To send a keyboard shortcut, observe a point in the focused application and check that the result contains `"keyboard_ready":true`. Pass its `target` and `observation` to `keyboard_shortcut` with a `chord` such as `"Ctrl+Shift+S"`, `"Alt+Left"`, `"F5"` or `"Enter"`. The shortcut uses physical US keyboard positions. A shortcut acts wherever that chord acts on a real keyboard: Alt+Tab or Ctrl+Esc reach past the observed window. The Windows key is refused. The host's keyboard layout and the application's bindings determine their effect. For exact Unicode text, use `type_text` in supported fields.

Sending a shortcut leaves the pointer in place. TideDesk checks keyboard focus and the observed window and region before dispatch. A person holding a key can finish the keystroke before the agent observes again. The result includes a fresh regional image and reports a visible change or a feedback timeout.

For a field on a selected display, call `observe_field` with its `target` and physical `x`, `y` coordinates inside the focused field. The result contains its text and an observation. Pass the target, observation and replacement `text` to `type_text`. A verified result means TideDesk read back the expected contents. TideDesk uses native Edit controls on Windows and the desktop accessibility bus on X11 to address a field. On Linux, the accessibility service must be running in the application's desktop session. Place the whole field on the selected display. A password field is excluded.

Windows also supports selecting a field by window title. On an unlocked Windows desktop these steps still need testing.

1. Call `observe_field` with `{"target":"local"}` to read the focused field. To address an application by its exact, unique window title, also supply `window`. The result contains the text and a single-use observation identifier.
2. Call `type_text` with `target`, `observation` and `text`. The text replaces the observed selection. Windows line endings are used for multiline text.
3. A verified result means TideDesk read back the expected contents. If focus, the text or the selection changed, read the field again before deciding whether to retry.

This path reads and writes the field directly, without sending a screenshot or using the clipboard. Password and read-only fields are excluded. An application with a custom editor can report that its field is unsupported.

## A remote computer

Set the MCP arguments to `["mcp", "--remote"]`. In the viewer that opens, connect to the host as usual and type the access code there. This viewer handles the code and any fingerprint confirmation. You can also supply a host address or a device ID after `--remote`. Keep the access code out of the agent's configuration file, where it would be stored as plain text.

Everything the remote computer shows or returns, its pictures, field text and messages, goes to the agent. Connect only to computers whose screen you would let the agent read.

Call `list_sessions` to see which connected displays have a picture available. Pass the returned `target` to `screenshot`. For a region of the screen, add `region` with `x`, `y`, `width` and `height` in remote display pixels. An optional `scale` of `"1/2"` gives a smaller overview. The result includes a PNG image, the source rectangle, the output dimensions and the age of the received picture.

While a connection opens, `list_sessions` can return an empty list. If the host refuses the connection and there are no other sessions, the tool returns an error with a `refusal` field and a message.

For a Windows or X11 host on the same release, use the same `observe_point`, `pointer_action` and `keyboard_shortcut` calls described above. Supply the remote display target to every call. The viewer sends the request on its authenticated session. The host checks its sharing permissions, the display and the original window before dispatch. A click needs mouse control and a shortcut needs keyboard control. A view-only connection can take screenshots. Once a viewer requests guarded input, the host window and tray identify it as an agent session. Select **Disconnect** in the host window to end that connection. On a Windows host, input and text on an unlocked desktop still need testing.

For text, use `observe_field` and `type_text` with the remote display target. The host must grant keyboard access. A field observation belongs to that connection and display and expires after 30 seconds. A verified edit returns without an image. If the application reports an interrupted edit, read the field before retrying.

If the host's desktop does not answer within a few seconds, the call returns an error and the session goes on. The input may still have reached the application, so observe again before retrying. Until the late action has finished, further calls are refused.

After reconnecting or changing displays, list the sessions again. Closing the agent control window ends its viewer sessions.
