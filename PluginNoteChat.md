# The _note-chat_ plugin

This plugin allows the server to handle "chat documents", i.e. documents in the directory tree that represent a chat session rather than a text document.

## Gobby Support

Support in Gobby for this feature is only partial. Gobby cannot create new chat documents, however if there is an existing chat document, Gobby can subscribe to it and use it. At the moment, chat documents can be created manually on the server, by placing a file called `XXX.InfChat` into the server's [`root-directory`](Dedicated-Server#configuration), where `XXX` should be the name of the document. The file must be created when the server is not currently running, otherwise it will not be picked up. The contents of the file must be equivalent to the following:

    <?xml version="1.0"?>
    <inf-chat-session/>

## Plugin options

This plugin does not have any configurable options.

## Other Plugins

Back to the [list of infinoted plugins](Dedicated-Server#available-plugins).