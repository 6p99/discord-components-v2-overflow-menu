# Discord Components V2: Overflow Menu

Discord's Overflow Menu is a small `⋯` menu for actions that don't need to stay visible all the time. It helps keep a message clean while still giving users access to extra actions.

This guide covers the two component types, where to use them, and a few examples.

> **Status:** These components are currently marked as preview/unstable in `discord-api-types`. Check the latest Discord API docs and your library's support before using them in a production bot.

## The two components

| Component | Type | What it does |
|---|---:|---|
| `OVERFLOW_MENU` | `25` | Creates the `⋯` menu and holds groups of actions. |
| `MENU_ACTION_ITEM` | `26` | Adds one action or link to the menu. |

An Overflow Menu contains `groups`, and each group contains `MENU_ACTION_ITEM` components.

## Where can it go?

An Overflow Menu must be placed in one of these locations:

- `SECTION.accessory` — useful when the menu belongs beside a piece of text.
- `ACTION_ROW.components` — useful when the menu is part of an action row.

The message must use the Components V2 flag:

```json
{
  "flags": 32768
}
```

`32768` is the value of `IS_COMPONENTS_V2`. When you use this flag, build the message with Components V2 components instead of the traditional `content` and `embeds` fields. The flag cannot be removed from the message later.

## Menu structure

The menu has a `groups` array. A group can have a `label` and a `components` array.

```json
{
  "type": 25,
  "groups": [
    {
      "label": "Actions",
      "components": [
        {
          "type": 26,
          "label": "Edit",
          "style": 1,
          "custom_id": "item:edit"
        }
      ]
    }
  ]
}
```

The `id` field is optional. It identifies a component in the message; it is not the same as `custom_id`.

## Menu action styles

A `MENU_ACTION_ITEM` uses `type: 26` and one of three styles:

| Style | Value | Use |
|---|---:|---|
| `Default` | `1` | A normal action handled by your bot. |
| `Danger` | `2` | An action with a potentially serious result, such as deleting something. |
| `Link` | `3` | Opens a URL. |

### Normal action

Use `custom_id` for `Default` and `Danger` items. Discord sends an interaction to your app when the user selects one.

```json
{
  "type": 26,
  "label": "View logs",
  "style": 1,
  "custom_id": "deployment:view-logs"
}
```

### Danger action

`Danger` changes the appearance of the item. It does not add permission checks or confirmation by itself.

```json
{
  "type": 26,
  "label": "Delete deployment",
  "style": 2,
  "description": "This action cannot be undone.",
  "emoji": {
    "name": "🗑️"
  },
  "custom_id": "deployment:delete"
}
```

Always check the user's permissions in your bot before carrying out a sensitive action.

### Link action

Use `url` for a Link item. It opens the URL and does not send an interaction to your bot.

```json
{
  "type": 26,
  "label": "Open dashboard",
  "style": 3,
  "url": "https://example.com/dashboard"
}
```

Do not use `custom_id` for a Link item. Use `url` instead.

## Full example

This message shows a failed deployment with a small menu beside it. The menu has one group for actions and another for useful links.

```json
{
  "flags": 32768,
  "components": [
    {
      "type": 9,
      "components": [
        {
          "type": 10,
          "content": "**Deploy #4821 failed**\nThe build step returned an error."
        }
      ],
      "accessory": {
        "type": 25,
        "groups": [
          {
            "label": "Actions",
            "components": [
              {
                "type": 26,
                "label": "Redeploy",
                "style": 1,
                "custom_id": "deploy:4821:retry"
              },
              {
                "type": 26,
                "label": "Cancel deployment",
                "style": 2,
                "custom_id": "deploy:4821:cancel"
              }
            ]
          },
          {
            "label": "Links",
            "components": [
              {
                "type": 26,
                "label": "View logs",
                "style": 3,
                "url": "https://example.com/deployments/4821/logs"
              }
            ]
          }
        ]
      }
    }
  ]
}
```

In this example:

- `type: 9` is a `SECTION`.
- `type: 10` is a `TEXT_DISPLAY`.
- `type: 25` is the `OVERFLOW_MENU`.
- `type: 26` is a `MENU_ACTION_ITEM`.

When a user selects **Redeploy** or **Cancel deployment**, your app receives a message component interaction containing the item's `custom_id`. Selecting **View logs** opens the URL directly.

## Handling interactions

For `Default` and `Danger` items, handle the interaction in your bot like any other message component interaction. Check the `custom_id` to decide what should happen.

For example, you might receive:

```json
{
  "type": 3,
  "data": {
    "component_type": 26,
    "custom_id": "deploy:4821:retry"
  }
}
```

The exact code depends on the library or framework you use. Your library may not support these preview components yet, so check how it exposes raw interaction data.

**Important:** A `custom_id` is only an action identifier. It does not prove that the user is allowed to perform that action. Check permissions, server context, and the target record before changing or deleting anything.

## When is it useful?

Overflow Menus work well when a message has a few main actions and several less-used ones. For example:

- **Moderation:** view member, timeout, ban, or open moderation history.
- **Tickets:** claim, rename, add a member, close, or delete a ticket.
- **Reports:** assign, review, reject, or open evidence.
- **Deployments:** retry, cancel, view logs, or open a dashboard.

A good rule is to keep the most important action visible and put secondary actions in the menu. Don't hide every action just to use the new component.

## Quick notes

- `OVERFLOW_MENU` is type `25`; `MENU_ACTION_ITEM` is type `26`.
- The menu belongs in a Section accessory or an Action Row.
- The message needs `IS_COMPONENTS_V2` (`32768`).
- `Default` and `Danger` use `custom_id` and send interactions.
- `Link` uses `url` and opens the link directly.
- `id` and `custom_id` are different fields.
- The feature is currently marked preview/unstable. Library support may vary.

## References

- [Discord Components Overview](https://docs.discord.com/developers/components/overview)
- [Discord Component Reference](https://docs.discord.com/developers/components/reference)
- [Discord: Receiving and Responding to Interactions](https://docs.discord.com/developers/interactions/receiving-and-responding)
- [`APIOverflowMenuComponent`](https://discord-api-types.dev/api/discord-api-types-v10/interface/APIOverflowMenuComponent)
- [`APIMenuActionItemComponentBase`](https://discord-api-types.dev/api/discord-api-types-v10/interface/APIMenuActionItemComponentBase)
- [`MenuActionItemStyle`](https://discord-api-types.dev/api/discord-api-types-v10/enum/MenuActionItemStyle)
