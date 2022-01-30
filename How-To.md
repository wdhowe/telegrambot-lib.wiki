## Bot Prep

In the Telegram client:

- Add your bot to a group chat/channel or message it directly, in a private chat.
- When testing plain messages in a group chat, make sure to disable the
  [privacy mode](https://core.telegram.org/bots#privacy-mode) or make the bot an "admin" first.

On the side of your bot:

- Setup it to [receive updates](https://core.telegram.org/bots/api/#getting-updates)
  (either by long-polling or via a webhook).

[//]: # (TODO: Add an exemplary code snippet on how to do updates long-polling?)

## Determining the Chat and User

Recent updates (messages, inline queries, etc.) are returned from the server along with the `chat` information.

For instance, this is what the `get-updates` function can return when called without optional params.

```clojure
(tbot/get-updates mybot)
=>
{:ok true
 :result [{:update_id 760000018
           :message {:message_id 9
                     :from {:id 280000000, :is_bot false, :first_name "Bill", :last_name "Howe", :username "myusername", :language_code "en"}
                     :chat {:id 280000000, :first_name "Bill", :last_name "Howe", :username "myusername", :type "private"}
                     :date 1602815917
                     :text "Oh hi bot!"}}
          .....
          {:update_id 760000010
           :message {:message_id 1
                     :from {:id 123, :is_bot true, :first_name "mybot", :username "my_roboto"}
                     :chat {:id 280000000, :first_name "Bill", :last_name "Howe", :username "myusername", :type "private"}
                     :date 1602813645
                     :text "Hello Bot World!"}}]}
```

In this case, since we are in a private chat with the bot, the sender (the `message` > `from` > `id`)
is either the bot itself or the same as the message chat (the `message` > `chat` > `id`).

## Sending a Message into a Chat

Send your message to the target `chat_id`. Details on the different [parameter options here](https://github.com/wdhowe/telegrambot-lib/wiki/Available-Functions#functions-contract).

```clojure
;; Option 1: send all `content` as a map
(tbot/send-message mybot {:chat_id 280000000 :text "Oh hi yourself."})

;; Option 2: send only required parameters as simple values
(tbot/send-message mybot 280000000 "Oh hi yourself.")

;; Option 3: send required params as simple values + `optional` params as a map
(tbot/send-message mybot 280000000 "Oh hi yourself." {:disable_notification true})
```

In all three cases you'll get a similar response parsed into a Clojure map:

```clojure
=>
{:ok true
 :result {:message_id 10
          :from {:id 123, :is_bot true, :first_name "mybot", :username "my_roboto"}
          :chat {:id 280000000, :first_name "Bill", :last_name "Howe", :username "myusername", :type "private"}
          :date 1602816282
          :text "Oh hi yourself."}}
```

Notice the incrementing `message_id` number. This is useful for keeping track of the message order and which messages
have already been processed. Save it and use it later as the `get-updates` optional `offset` parameter.