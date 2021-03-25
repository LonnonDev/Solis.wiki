  # Lexer #
  - The lexer makes it so that it can process the code and put it into a list and then you can pass it to the tokeninator
  - For example ```out "Hello, World!"``` would be ```["out", '"', "Hello, World!", '"']```
  - The Lexer also takes the Lexed list and tokenizes it.
  - For example ```["out", '"', "Hello, World!", '"']``` would be ```[["out", "FUNC"], ['"', "STRING"], ["Hello, World!", "STRING"] ['"', "STRING"]]```