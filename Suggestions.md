# Parrot Bot Suggestions Feature

## What are Suggestions?

Suggestions in Parrot Bot provide a platform for community members to share ideas, proposals, and recommendations that can be collectively reviewed and voted upon. This feature fosters engagement, encourages feedback, and enables the community to shape the direction of the server.

## Suggestion Commands

- **Make a Suggestion:** `suggest <suggestion>`
  - Share your idea or proposal using this command. Community members can view and vote on your suggestion. Note that sending messages in the suggestion channel will be considered as suggestions, and using the format `suggest <message_content>` subliminally triggers the suggestion command.

- **Flag a Suggestion:** `suggest flag <message_id> <flag> [remark]`
  - Flag a suggestion for review, indicating concerns or issues with the content. Optionally, you can provide a remark for context. This action can be performed by server administrators.

- **Add a Note to a Suggestion:** `suggest note <message_id> <remark>`
  - Attach a note to a suggestion that only the original suggester can see. This note can provide additional information or context. Server administrators can utilize this feature.

- **Mark Suggestion as Resolved:** `suggest resolved <message_id>`
  - Mark a suggestion as resolved. This action archives the thread and locks further interactions, indicating that the suggestion has been addressed.

## Mod Actions

Moderators have the ability to perform the following actions:

- **Clear Suggestion Embed:** `suggest clear <message_id>`
  - Remove unnecessary notes and additional reactions from the suggestion embed. Streamline the appearance of the suggestion for better visibility.

- **Delete Suggestion:** `suggest delete <message_id>`
  - Delete a suggestion, which helps manage the list of suggestions in the channel.

- **Flag Suggestion via Reply:** `[COMMAND]>[REMARK]`
  - Mods can flag a suggestion by replying to the bot message with the flag and a remark. For example: `DENY > bad suggestion idea`

## Configuration

- **Configure Suggestion Channel:** `config suggestchannel [channel]`
  - Set or remove the suggestion channel. If no channel is provided, the suggestion channel configuration will be removed.

## Available Flags

- INVALID / NOTVALIDATED / NOTVALID / NOT VALID
- ABUSE / SPAM
- INCOMPLETE / NEEDINFO / MOREINFO / WHAT? / NEED INFO / MORE INFO
- DECLINE / DENY / REJECT
- APPROVED / OK / ACCEPT / ALRIGHT
- DUPLICATE / COPY / SAME

Parrot Bot's Suggestions feature empowers your community to contribute, discuss, and collectively decide on ideas and proposals. Engage your server members in shaping the future of your community environment.
