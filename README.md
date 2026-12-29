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
| `list_calendars` | List Calendars | List calendars and linked accounts for the authenticated user. |
| `get_calendar` | Get Calendar | Get one or more calendars by ID. |
| `create_calendar` | Create Calendar | Create a calendar for the authenticated user. |
| `update_calendar` | Update Calendar | Update an existing calendar. |
| `delete_calendar` | Delete Calendar | Delete a calendar by ID. |
| `import_calendar` | Import Calendar | Import a calendar from a URL. |
| `list_events` | List Events | List calendar events (items) for a calendar and optional date span. |
| `get_event` | Get Event | Get a calendar event (item) by ID. |
| `search_events_by_location` | Search Events by Location | Search calendar events by location. |
| `get_availability` | Get Availability | Get free/busy availability across calendars for a date span. |
| `create_event` | Create Event | Create a calendar event (item). |
| `update_event` | Update Event | Update an existing calendar event (item). |
| `delete_event` | Delete Event | Delete a calendar event (item) by ID. |
| `clear_event` | Clear Event | Clear the contents of a calendar event (item). |
| `respond_to_event` | Respond to Event | Respond to a calendar event invitation (accept, decline, or tentative). |
| `list_protocols` | List Protocols | List calendar scheduling protocols for the authenticated user. |
| `get_protocol` | Get Protocol | Get a calendar scheduling protocol by ID. |
| `create_protocol` | Create Protocol | Create a calendar scheduling protocol. |
| `update_protocol` | Update Protocol | Update a calendar scheduling protocol. |
| `delete_protocol` | Delete Protocol | Delete a calendar scheduling protocol by ID. |
| `instantiate_protocol` | Instantiate Protocol | Instantiate a calendar scheduling protocol into events. |
| `get_booking` | Get Booking Page | Get a public booking page by handle or ID. |
| `get_booking_availability` | Get Booking Availability | Get availability for a public booking page. |
| `get_organizer` | Get Booking Organizer | Get the organizer for a public booking page. |
| `book` | Book Appointment | Book an appointment on a public booking page. |
| `complete_booking` | Complete Booking | Complete a booking that requires a follow-up step. |
| `get_user_booking` | Get User Booking Settings | Get the authenticated user's booking page settings. |
| `activate_user_booking` | Activate User Booking | Activate the authenticated user's booking page. |
| `update_user_booking` | Update User Booking Settings | Update the authenticated user's booking page settings. |
| `complete_user_booking_availability` | Complete User Booking Availability | Mark booking availability setup as complete. |
| `list_channels` | List Channels | List team chat channels for the authenticated user. |
| `get_channel` | Get Channel | Get a team chat channel by ID. |
| `list_channel_members` | List Channel Members | List members of a team chat channel. |
| `create_channel` | Create Channel | Create a team chat channel. |
| `update_channel` | Update Channel | Update a team chat channel. |
| `delete_channel` | Delete Channel | Delete a team chat channel. |
| `invite_to_channel` | Invite to Channel | Invite people to a team chat channel. |
| `open_channel` | Open Channel | Open or focus a team chat channel. |
| `list_posts` | List Posts | List posts in a team chat channel. |
| `get_post` | Get Post | Get a team chat post by ID. |
| `create_post` | Create Post | Create a post in a team chat channel. |
| `update_post` | Update Post | Update a team chat post. |
| `delete_post` | Delete Post | Delete a team chat post. |
| `share_post` | Share Post | Share a team chat post. |
| `create_reaction` | Create Reaction | Add a reaction to a team chat post. |
| `delete_reaction` | Delete Reaction | Remove a reaction from a team chat post. |
| `get_user` | Get User | Get the authenticated user or another user by ID. |
| `find_user` | Find User | Find a user by handle or identifier. |
| `list_users` | List Users | List users visible to the authenticated user. |
| `get_profile` | Get Profile | Get a user's public profile. |
| `list_linked_accounts` | List Linked Accounts | List external accounts linked to the authenticated user. |
| `get_linked_account_status` | Get Linked Account Status | Get the status of a linked external account. |
| `update_linked_account` | Update Linked Account | Update a linked external account. |
| `delete_linked_account` | Delete Linked Account | Unlink and delete an external account connection. |
| `get_place` | Get Place | Get a saved place by ID. |
| `find_place` | Find Place | Find places matching a query. |
| `create_place` | Create Place | Create a saved place. |
| `update_place` | Update Place | Update a saved place. |
| `update_place_coordinate` | Update Place Coordinate | Update the coordinates of a saved place. |
| `get_conference` | Get Conference | Get a conference meeting link by ID. |
| `create_conference` | Create Conference | Create a conference meeting link. |
| `delete_conference` | Delete Conference | Delete a conference meeting link. |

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
