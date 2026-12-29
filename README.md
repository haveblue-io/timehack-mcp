# Timehack MCP

Timehack is an AI calendar by Have Blue, Inc. ([timehack.ai](https://timehack.ai)). It also offers a hosted [Model Context Protocol](https://modelcontextprotocol.io) (MCP) server, so AI assistants can work with your Timehack calendars, events, availability, bookings, team chat, and places.

This repository contains connection documentation for the hosted service. The server's source code is not published here.

## Endpoints

Both endpoints use Streamable HTTP and require a Timehack account.

| Server | URL | Tools |
| --- | --- | --- |
| Timehack (recommended) | `https://api.timehack.ai/mcp/directory` | 62 typed tools, one per Timehack API operation (listed below) |
| Timehack Code Mode | `https://api.timehack.ai/mcp` | `search`, `execute_read`, and `execute_write` |

## Authentication

Both endpoints use OAuth 2.1 with PKCE (S256) and dynamic client registration, so clients don't need an API key or manually configured headers. Clients discover the sign-in flow from the protected-resource metadata:

- Directory endpoint: https://api.timehack.ai/.well-known/oauth-protected-resource/mcp/directory
- Code Mode endpoint: https://api.timehack.ai/.well-known/oauth-protected-resource/mcp
- Authorization server metadata: https://api.timehack.ai/.well-known/oauth-authorization-server

The authorization server supports dynamic client registration at `https://api.timehack.ai/oauth/register` and Client ID Metadata Documents. The supported scope is `offline_access`.

## Connect

### Cursor

**[Add to Cursor](https://cursor.com/en/install-mcp?name=timehack&config=eyJ1cmwiOiJodHRwczovL2FwaS50aW1laGFjay5haS9tY3AvZGlyZWN0b3J5In0%3D)** to connect to the recommended Timehack endpoint.

This repository is also a Cursor plugin. The plugin connects only to the recommended endpoint.

For manual setup, merge this into `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` in a project:

```json
{
  "mcpServers": {
    "timehack": {
      "url": "https://api.timehack.ai/mcp/directory"
    }
  }
}
```

Cursor prompts you to sign in to Timehack. Complete the OAuth sign-in; no API key or custom headers are needed.

Optional: [Add Timehack Code Mode to Cursor](https://cursor.com/en/install-mcp?name=timehack-code&config=eyJ1cmwiOiJodHRwczovL2FwaS50aW1laGFjay5haS9tY3AifQ%3D%3D), or add a server with the URL https://api.timehack.ai/mcp using the same configuration format.

Direct install links:

```text
cursor://anysphere.cursor-deeplink/mcp/install?name=timehack&config=eyJ1cmwiOiJodHRwczovL2FwaS50aW1laGFjay5haS9tY3AvZGlyZWN0b3J5In0%3D
cursor://anysphere.cursor-deeplink/mcp/install?name=timehack-code&config=eyJ1cmwiOiJodHRwczovL2FwaS50aW1laGFjay5haS9tY3AifQ%3D%3D
```

The first direct link adds Timehack; the second adds Timehack Code Mode.

### VS Code

Add this to `.vscode/mcp.json`:

```json
{
  "servers": {
    "timehack": {
      "type": "http",
      "url": "https://api.timehack.ai/mcp/directory"
    }
  }
}
```

Start the server and sign in to Timehack when prompted.

### Other clients

Add `https://api.timehack.ai/mcp/directory` as a remote Streamable HTTP MCP server and complete the Timehack sign-in.

## Tools on `/mcp/directory`

Each tool maps to one Timehack API operation. Arguments match that operation's JSON request body, using camelCase field names.

| Tool | Title | Description |
| --- | --- | --- |
| `list_calendars` | List Calendars | List calendars and linked calendar accounts for the authenticated user. Use when the user asks which calendars they have or before creating or listing events. |
| `get_calendar` | Get Calendar | Retrieve one or more calendars by ID for the authenticated user. Use when calendar details such as name, time zone, or color are needed. |
| `create_calendar` | Create Calendar | Create a new calendar for the authenticated user. Optionally create it on a linked external calendar account. Use for adding a calendar; does not modify existing calendars. |
| `update_calendar` | Update Calendar | Overwrite fields on an existing calendar (name, description, time zone, color, and related metadata). Use when changing calendar settings. Side effect: replaces the selected fields on the calendar. |
| `delete_calendar` | Delete Calendar | Delete a calendar by ID from the user's Timehack account, including its locally stored events. Use when the user asks to remove a calendar. Does not delete the corresponding Google calendar on a linked account. |
| `import_calendar` | Import Calendar | Fetch an iCalendar (.ics) feed from a caller-supplied URL and import it as a calendar. Use when the user provides a public calendar URL. Side effects: performs an HTTP GET to that URL and may upsert an existing calendar that shares the same URL. |
| `list_events` | List Events | List calendar events for a calendar, optionally limited by a date span. Use when showing upcoming or historical events on a known calendar. |
| `get_event` | Get Event | Retrieve a single calendar event by ID. Use when event details such as time, attendees, or location are needed. |
| `search_events_by_location` | Search Events by Location | Search the user's calendar events by location (postal address or coordinates). Use when finding events that take place at or near a place. Searches the user's calendars, not a global place directory. |
| `get_availability` | Get Availability | Get free/busy availability across one or more calendars for a date span. Use when checking when the user is free before scheduling. |
| `create_event` | Create Event | Create a calendar event on a calendar the user can write to. Use when scheduling a new meeting or event. Side effects: may email arbitrary attendees or post to team chat when notification channels are provided, and may create a conference link. |
| `update_event` | Update Event | Overwrite fields on an existing calendar event. Use when changing time, attendees, location, or other event details. Side effects: replaces selected event fields and may notify attendees when notification channels are provided. |
| `delete_event` | Delete Event | Delete a calendar event by ID (a single instance or a recurring series, depending on recurrence options). Use when removing an event. Side effects: may notify attendees when notification channels are provided. |
| `clear_event` | Clear Event | Delete events on a calendar, optionally limited to a date span. Use when clearing many events from a calendar rather than deleting one event by ID. Side effect: permanently removes matching events on that calendar. |
| `respond_to_event` | Respond to Event | Respond to a calendar invitation with accept, decline, or tentative. Use when the user wants to RSVP. Side effect: overwrites the user's response status and may be visible to the organizer and other attendees. |
| `list_protocols` | List Scheduling Templates | List reusable scheduling templates for the authenticated user (saved meeting patterns such as duration and defaults). Use when browsing templates before creating or instantiating one. |
| `get_protocol` | Get Scheduling Template | Retrieve a reusable scheduling template by ID. Use when inspecting template defaults before instantiating or updating it. |
| `create_protocol` | Create Scheduling Template | Create a reusable scheduling template (meeting pattern with defaults). Use when saving a new template. Does not create calendar events by itself. |
| `update_protocol` | Update Scheduling Template | Overwrite fields on an existing scheduling template. Use when changing template defaults. Side effect: replaces the stored template fields. |
| `delete_protocol` | Delete Scheduling Template | Delete a reusable scheduling template by ID. Use when removing a template the user no longer needs. |
| `instantiate_protocol` | Instantiate Scheduling Template | Build a calendar event payload from a scheduling template for a chosen calendar and start time. Use when previewing what a template would create. Read-only: does not persist the event; call create_event to save it. |
| `get_booking` | Get Booking Page | Retrieve a public booking page or booking item by ID. Use when reading public booking details shared via a booking link. |
| `get_booking_availability` | Get Booking Availability | Get open time slots for a public booking page. Use when showing when a bookable person or resource is available on their public page. |
| `get_organizer` | Get Booking Organizer | Look up the organizer of a public booking page by handle or email. Use when resolving who owns a public booking link. |
| `book` | Book Appointment | Book an appointment on a public booking page for a chosen start time. Use when confirming a slot on someone else's public booking page. Side effect: creates a calendar event on the organizer's calendar with the booker as an attendee. |
| `complete_booking` | Complete Booking | Submit a follow-up message to complete a public booking intake (for example gathering name and email). Use after starting a booking that needs additional details. Collects booker identity on a public booking flow; does not by itself create the final calendar event. |
| `get_user_booking` | Get User Booking Settings | Get the authenticated user's public booking page settings. Use when reviewing or configuring their booking page. May create default settings if none exist yet. |
| `activate_user_booking` | Activate User Booking | Enable or disable the authenticated user's public booking page. Use when publishing or unpublishing booking. Side effect: disabling removes the page from public booking. |
| `update_user_booking` | Update User Booking Settings | Overwrite the authenticated user's public booking settings such as destination calendar, blocked calendars, and time zone. Use when changing how public bookings are scheduled. Side effect: changes the live public booking configuration. |
| `complete_user_booking_availability` | Complete User Booking Availability | Turn a free-form availability description into booking hours for the authenticated user's public booking page. Use when the user describes when they can be booked. Side effect: overwrites stored public availability hours. |
| `list_channels` | List Channels | List team chat channels for a linked team-chat account (for example Slack). Use when browsing channels the user can access in that workspace. |
| `get_channel` | Get Channel | Retrieve a team chat channel by ID. Use when channel metadata such as name or topic is needed. |
| `list_channel_members` | List Channel Members | List members of a team chat channel. Use when showing who is in a channel before inviting or messaging. |
| `create_channel` | Create Channel | Create a team chat channel in a linked workspace and optionally invite members. Use when starting a new channel. Side effect: may invite workspace users into the new channel. |
| `update_channel` | Update Channel | Overwrite team chat channel metadata such as name, purpose, or topic. Use when renaming or retitling a channel. Side effect: replaces the selected channel fields in the linked workspace. |
| `delete_channel` | Delete Channel | Archive or delete a team chat channel in the linked workspace. Use when the user asks to remove a channel. |
| `invite_to_channel` | Invite to Channel | Invite people to a team chat channel by workspace user ID or email. Use when adding members to an existing channel. Side effect: adds those people to the channel in the linked workspace. |
| `open_channel` | Open Channel | Open or focus a direct message or multi-person DM in a linked team-chat workspace. Use when starting a DM conversation. Does not send a message by itself. |
| `list_posts` | List Posts | List posts in a team chat channel or thread. Use when reading recent messages in a known channel. |
| `get_post` | Get Post | Retrieve a team chat post by ID. Use when a specific message's content is needed. |
| `create_post` | Create Post | Post a message to a team chat channel or thread. Use when sending chat text on the user's behalf. Side effect: irreversibly sends the message to channel members. |
| `update_post` | Update Post | Overwrite the text of an existing team chat post. Use when editing a previously sent message. Side effect: replaces the visible message content for channel members. |
| `delete_post` | Delete Post | Delete a team chat post by ID. Use when removing a message from a channel. |
| `share_post` | Share Post | Share a calendar event into a team chat channel or thread, optionally attaching an .ics file. Use when posting event details to chat. Side effect: irreversibly sends the share message to channel members. |
| `create_reaction` | Create Reaction | Add an emoji reaction to a team chat post. Use when reacting to a message. Additive only; does not remove other reactions. |
| `delete_reaction` | Delete Reaction | Remove an emoji reaction from a team chat post. Use when clearing a reaction the user previously added. |
| `get_user` | Get User | Retrieve the authenticated user or another visible user by ID. Use when user profile fields are needed for a known ID. |
| `find_user` | Find User | Find a user by email in a linked team-chat workspace. Use when resolving a workspace member from an email address. |
| `list_users` | List Users | List users visible to the authenticated user in a linked team-chat workspace. Use when browsing workspace members. |
| `get_profile` | Get Profile | Get the authenticated user's Timehack profile and subscription entitlements. Use when checking who is signed in or which features they can access. |
| `list_linked_accounts` | List Linked Accounts | List external accounts linked to the authenticated user (calendar, chat, conference providers). Use when showing connected accounts. May disable accounts that exceed the user's plan limits. |
| `get_linked_account_status` | Get Linked Account Status | Get the connection status of a linked external account. Use when diagnosing auth or sync issues. May refresh and persist OAuth tokens for that account. |
| `update_linked_account` | Update Linked Account | Overwrite settings on a linked external account, such as the disabled flag. Use when enabling or disabling a connection. Side effect: changes access to that linked account. |
| `delete_linked_account` | Delete Linked Account | Unlink and delete an external account connection for the authenticated user. Use when disconnecting a provider. Side effect: revokes that linked-account access in Timehack. |
| `get_place` | Get Place | Retrieve saved places by ID. Use when place details such as name or coordinates are needed for known IDs. |
| `find_place` | Find Place | Search for places matching a free-text query via Apple Maps geocoding. Use when looking up addresses or businesses that are not already saved. May persist newly found places into the place catalog. |
| `create_place` | Create Place | Geocode and save a place from a name and/or postal address. Use when storing a location for later events. Side effect: queries Apple Maps and saves the resulting place. |
| `update_place` | Update Place | Overwrite fields on a saved place such as name or address. Use when correcting a stored location. Side effect: replaces the selected place fields. |
| `update_place_coordinate` | Update Place Coordinate | Overwrite the geographic coordinates of a saved place. Use when correcting a place's map position. Side effect: replaces the stored coordinates. |
| `get_conference` | Get Conference | Retrieve a conference meeting by ID from a linked conference provider. Use when meeting join details are needed for a known conference. |
| `create_conference` | Create Conference | Create a conference meeting link on a linked provider account (for example Zoom). Use when the user needs a new joinable meeting link. Anyone with the resulting link may be able to join depending on provider settings. |
| `delete_conference` | Delete Conference | Delete a conference meeting by ID on the linked provider. Use when removing a meeting link that is no longer needed. |

## Tools on `/mcp` (Code Mode)

| Tool | Title | Description |
| --- | --- | --- |
| `search` | Search Timehack API | Search the Timehack API OpenAPI document to discover operations. It doesn't call the API or read user data. |
| `execute_read` | Execute Timehack API Read | Run JavaScript against read-only Timehack API operations. |
| `execute_write` | Execute Timehack API Write | Run JavaScript against Timehack API operations that create, update, or delete data. |

## Access and safety

The server acts on the signed-in user's account. Some tools can create, change, or delete data. In Code Mode, `execute_read` is read-only and `execute_write` handles changes, including deletes.

## Links

- [Timehack](https://timehack.ai)
- [Support](https://timehack.ai/support)
- [Privacy Policy](https://timehack.ai/privacy)
- [Terms of Service](https://timehack.ai/terms)
