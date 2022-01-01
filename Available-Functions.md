All of the Telegram Bot API methods are represented by functions of the `telegrambot-lib.core` namespace.

Find the list of the available functions with their parameters in the
[namespace documentation](https://cljdoc.org/d/telegrambot-lib/telegrambot-lib/CURRENT/api/telegrambot-lib.core).

### Functions Contract

All library functions expect the bot instance as their first argument.

Some functions, such as `get-me`, only take this single argument.

Most functions are multi-arity with the following options:

- Send all parameters in a `content` map.

  ```clojure
  (let [content {:chat_id -560000000
                 :text "Greetings!"
                 :parse_mode "MarkdownV2"}]
    (tbot/send-message mybot content))
  ```

- Send only the required parameters as simple values.

  ```clojure
  (let [chat-id -560000000
        text "Greetings!"]
    (tbot/send-message mybot chat-id text))
  ```

- Send the required parameters as simple values and then `optional` parameters map.

  ```clojure
  (let [chat-id -560000000
        text "Greetings!"
        optional {:parse_mode "MarkdownV2"}]
    (tbot/send-message mybot chat-id text optional))
  ```

Required function parameters are named to match the Telegram Bot API method params.
Refer to the function docstrings or the [Telegram Bot API documentation](https://core.telegram.org/bots/api)
for the exact names and a complete list of valid `optional` parameters.

### Generic Function Call

Additionally, there is a generic `call` function that may be used to send a request to any Bot API endpoint.
This will come in handy in the rare case when the Telegram Bot API already provides some method that this library
does not yet cover with a function.

```clojure
;; generic call example
(tbot/call mybot "getMe")

;; generic call example with content
(tbot/call mybot "sendMessage" {:chat_id 280000000 :text "Hello Bot World!"})
```