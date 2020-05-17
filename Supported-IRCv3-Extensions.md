# `server-time`
This makes the client use the Discord timestamp instead of the time it received the message.

## Weechat
`/set irc.server_default.capabilities server-time` (you can use multiple capabilities with commas)

# `echo-message`
The client will wait for the message to be echoed back to it before it displays it on the screen.
This has the benefit of feedback on when your message was actually sent to discord, and correct formatting shown.
## Weechat

`/set irc.server_default.capabilities echo-message`

```diff
--- a/src/plugins/irc/irc-input.c
+++ b/src/plugins/irc/irc-input.c
@@ -180,7 +180,8 @@ irc_input_send_user_message (struct t_gui_buffer *buffer, int flags,
             str_args = weechat_hashtable_get (hashtable, hash_key);
             if (!str_args)
                 break;
-            irc_input_user_message_display (buffer, action, str_args);
+            if (!weechat_hashtable_has_key (ptr_server->cap_list, "echo-message"))
+                irc_input_user_message_display (buffer, action, str_args);
             number++;
         }
         weechat_hashtable_free (hashtable);
```