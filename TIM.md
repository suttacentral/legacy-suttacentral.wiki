#Text Info Model

The `Text Info Model` or `TIM` for short is essentially a index of information about the texts, such as the title, file paths, and so on.

The module is `sc.textdata`, an instance of the TIM can be acquired like so:
`tim = sc.textdata.tim()`

In a development environment, the TIM will be automatically updated when files changed. In production, it is necessary to send a message to the server to trigger an update.

The [[IMM]] relies heavily on the TIM for determining the titles and page numbers of texts.