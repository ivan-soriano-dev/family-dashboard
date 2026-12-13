Family Dashboard — Home Security Integration Plan

Status: Proposed
Repository: ivan-soriano-dev/family-dashboard
Primary approach: Manual security controls from the Family Dashboard
Optional approach: Automatic security activation based on phone presence

⸻

1. Objectives

Integrate the Family Dashboard with Home Assistant, Reolink and Verisure to provide a unified home-security control system.

The implementation should allow household members to:

* Activate Away mode using a button on the Family Dashboard.
* Return the home to Home mode using the dashboard.
* View the current security status of Reolink and Verisure.
* Optionally automate Away mode when the last household member leaves home.
* Keep the existing GitHub Pages and Cloudflare infrastructure.

The solution should be reliable, secure and easy to extend.

Important design principle: Home Assistant is responsible for security automation and device control. The Family Dashboard is the user interface. Cloudflare Worker and KV provide the secure API and dashboard-facing state.

2. Architecture overview

                    FAMILY DASHBOARD
                    GitHub Pages
                          |
                          |
                    Cloudflare Worker
                          |
                     Cloudflare KV
                          |
                          |
                    Home Assistant
                          |
              +-----------+-----------+
              |                       |
          Reolink                  Verisure
        Home Hub                   Alarm
              |
          Argus 4

There are two ways to activate the security system:

OPTION A — MANUAL (PRIMARY)
Family Dashboard button
          |
          v
Cloudflare Worker
          |
          v
Home Assistant
          |
          +------ Reolink Away
          |
          +------ Verisure Arm
OPTION B — AUTOMATIC (OPTIONAL)
Household phones
          |
          v
Home Assistant presence detection
          |
          v
Last person leaves home
          |
          v
Grace period and presence check
          |
          v
Same Home Assistant security automation
          |
          +------ Reolink Away
          |
          +------ Verisure Arm

Both options must execute the same Home Assistant security script. This avoids implementing security logic twice.

3. Option A — Manual activation from Family Dashboard

This is the primary feature and should be implemented first.

Add security controls to the existing Family Dashboard.

3.1 Dashboard controls

The initial interface should include:

Control	Action
I’m leaving home	Activate Away mode
I’m home	Activate Home mode
Security status	Display current system state

The dashboard should also display:

* Reolink current mode.
* Verisure alarm state.
* Overall security status.
* Last successful operation.
* Last error, if any.
* Whether an operation is currently in progress.

3.2 Away activation workflow

When a user presses I’m leaving home:

1. The dashboard asks for confirmation.
2. The browser sends an authenticated request to the Cloudflare Worker.
3. The Worker validates the request.
4. The Worker sends the command to Home Assistant.
5. Home Assistant starts the shared Away activation script.
6. Reolink is switched to Away mode.
7. Verisure is armed using the configured alarm mode.
8. Home Assistant verifies the resulting states.
9. The Worker updates dashboard-facing state in Cloudflare KV.
10. The dashboard displays the final result.

The dashboard must distinguish between:

* PENDING: The operation is running.
* ARMED: Both systems confirmed the expected state.
* PARTIAL: One system succeeded and another failed.
* ERROR: The operation failed.
* UNKNOWN: The current state cannot be verified.

Never display ARMED merely because a request was accepted.

3.3 Home activation workflow

When a user presses I’m home:

1. The dashboard asks for confirmation.
2. The Worker validates the request.
3. Home Assistant executes the Home activation script.
4. Reolink switches to Home mode.
5. Verisure follows the configured arrival policy.
6. Home Assistant verifies the resulting states.
7. The dashboard receives the updated state.

Initial recommendation: Keep Verisure disarming as an explicit action within the Home activation workflow, rather than automatically disarming based on a phone’s location. This reduces the risk of accidental disarming.

3.4 Manual override

Manual controls must remain available even if automatic presence detection is enabled.

A household member should be able to activate Away mode regardless of phone presence, provided the system is reachable and the request is authorized.

The interface should make the resulting security state clear.

4. Option B — Automatic activation using phone presence

Optional enhancement. Implement after Option A is stable.

Home Assistant can detect when household members leave or return using the Home Assistant Companion App.

4.1 Phone setup

Install the Home Assistant Companion App on participating household phones.

Configure:

* Background location permissions.
* Home zone and appropriate radius.
* A Home Assistant person for each household member.
* Device tracker association.
* Background update and battery settings.

Test location updates on both Android and iOS devices.

4.2 Presence states

Use these logical states:

State	Meaning
HOME	At least one person is home
AWAY_PENDING	Everyone appears away; waiting for confirmation
AWAY	Everyone is confirmed away
UNKNOWN	One or more trackers are unavailable or stale

Unavailable or stale trackers must not be interpreted as confirmation that someone has left.

4.3 Automatic Away workflow

1. The last household member leaves the Home zone.
2. Home Assistant changes the presence state to AWAY_PENDING.
3. Wait for a configurable grace period (initially 3 minutes).
4. Check every household member’s presence again.
5. Cancel if anyone has returned.
6. Cancel if any required tracker has an unknown state.
7. If everyone is still confirmed away, execute the shared Away activation script.
8. Publish the result to the Family Dashboard.

4.4 Automatic arrival workflow

When a household member enters the Home zone:

1. Cancel any pending departure operation.
2. Update the household presence state.
3. Update the dashboard.
4. Apply the configured arrival policy.

Automatic Verisure disarming should remain disabled by default.

4.5 Configuration

Make the following settings configurable:

* Enable/disable automatic presence activation.
* Participating household members.
* Departure grace period.
* Home zone radius.
* Arrival behaviour.
* Whether automatic activation is allowed when a tracker is temporarily unavailable.

The last setting should default to disabled.

5. Shared Home Assistant security automation

Both Option A and Option B must use the same Home Assistant scripts.

Suggested scripts:

Script	Responsibility
activate_away_mode	Activate Away mode on supported devices
activate_home_mode	Apply Home mode and configured alarm policy
get_security_status	Collect current security states

Suggested helper entities:

* input_boolean.security_automation_enabled
* input_select.security_system_mode
* input_boolean.presence_automation_enabled

The exact entity IDs can be adapted to the installed Home Assistant configuration.

5.1 Away script sequence

The shared Away script should:

1. Check that the required integrations are available.
2. Set an operation state to pending.
3. Set the Reolink Home Hub to Away.
4. Request Verisure arming.
5. Wait for state updates.
6. Verify both systems.
7. Record the operation result.
8. Publish the confirmed state to the dashboard.

If one operation fails, the script must report partial success rather than claiming the entire house is secured.

5.2 Duplicate command protection

Avoid overlapping security operations.

If an Away operation is already running, a second request should not create another concurrent operation.

Use Home Assistant script execution modes and an operation identifier or equivalent mechanism to prevent duplicate execution.

6. Reolink integration

Camera model: Reolink Argus 4.

The Home Assistant Reolink integration supports battery-powered cameras through a compatible Reolink Home Hub or NVR.

The Home Hub can expose scene modes such as:

* Home
* Away
* Disarmed

6.1 Implementation

1. Confirm standard Argus 4 compatibility with the chosen Home Hub.
2. Connect the Home Hub to Home Assistant.
3. Configure the Reolink integration.
4. Identify available scene and detection entities.
5. Test Home and Away scene changes.
6. Verify motion detection and notifications.
7. Confirm that the camera behaves as expected after each change.

Compatibility warning: The Home Assistant tested-model documentation explicitly includes Argus 4 Pro, but this should not be assumed to prove compatibility with the standard Argus 4. Verify the exact model and firmware before purchasing hardware.

Avoid continuously streaming the battery camera on the dashboard because keeping it awake can increase battery consumption.

7. Verisure integration

The intended integration is Home Assistant’s Verisure integration.

However, the official integration documentation reports problems in Spain.

7.1 Implementation approach

1. Test the official Home Assistant integration.
2. Verify login and account authentication.
3. Check whether alarm status is reported correctly.
4. Test supported alarm modes.
5. If the official integration is not working, evaluate the community Verisure OWA integration.
6. Test arming, disarming and status updates.
7. Verify behaviour after authentication renewal or internet interruption.

The community integration is not an official Verisure product and may break if Verisure changes its backend.

7.2 Security requirements

* Never expose Verisure credentials to the browser.
* Do not store Verisure credentials in public GitHub files.
* Keep the Verisure alarm operational independently of Home Assistant.
* Verify alarm state after every command.
* Report integration failures clearly in the dashboard.

Automatic arming must not be enabled until the integration has been tested reliably.

8. Cloudflare Worker and KV integration

The existing dashboard uses Cloudflare KV. Keep this architecture where possible.

8.1 Responsibilities

Cloudflare Worker:

* Authenticate dashboard requests.
* Validate security commands.
* Communicate with Home Assistant.
* Return current security state.
* Update dashboard-facing status in KV.
* Apply request validation and rate limiting.

Cloudflare KV:

* Store dashboard-facing security status.
* Store presence summaries.
* Store the last operation result.
* Store timestamps and non-secret configuration.
* Provide cached information to the dashboard.

Home Assistant remains the source of truth for security decisions and actual device states.

KV is eventually consistent, so it must not coordinate alarm operations or be treated as proof that an alarm is armed.

8.2 Suggested API

These routes are proposed and should be adapted to the existing Worker architecture.

Method	Endpoint	Purpose
GET	/api/security/status	Read current security status
GET	/api/security/presence	Read household presence
POST	/api/security/arm	Request Away activation
POST	/api/security/disarm	Request disarming
POST	/api/security/home	Request Home mode
GET	/api/security/events	Read recent security events

The Worker must validate every request and reject unauthorized commands.

8.3 Suggested status structure

Example dashboard-facing state:

{
  "mode": "AWAY",
  "operation": "ARMED",
  "reolink": {
    "state": "AWAY",
    "available": true
  },
  "verisure": {
    "state": "ARMED",
    "available": true
  },
  "presence": {
    "state": "AWAY"
  },
  "last_updated": "2026-12-13T00:00:00Z",
  "last_operation": "dashboard"
}

This is an illustrative schema, not a required final implementation.

8.4 Security and authentication

* Store Home Assistant tokens in Cloudflare Worker secrets.
* Never put privileged credentials in GitHub Pages JavaScript.
* Never store credentials in public KV values.
* Use HTTPS.
* Authenticate and authorize all security commands.
* Use Home Assistant Cloud or a properly secured VPN/private connection for remote access.
* Do not expose an unauthenticated Home Assistant API to the public internet.
* Apply rate limiting to security endpoints.
* Log security actions without logging secrets.

9. Family Dashboard UI

Add a dedicated Security section without disrupting existing dashboard functionality.

Suggested layout:

+----------------------------------------+
|              HOME SECURITY             |
+----------------------------------------+
|                                        |
|         [ I'M LEAVING HOME ]           |
|                                        |
|             [ I'M HOME ]               |
|                                        |
+----------------------------------------+
| SECURITY STATUS                        |
|                                        |
| Overall:       Armed                   |
| Reolink:       Away                    |
| Verisure:      Armed                   |
| Presence:      Everyone away           |
|                                        |
| Last update:   12:30                   |
+----------------------------------------+

UI behaviour

* Ask for confirmation before arming or disarming.
* Show a loading state during operations.
* Disable conflicting controls while a command is running.
* Display success only after Home Assistant confirms the resulting state.
* Display partial success and errors clearly.
* Refresh status from the Worker periodically.
* Allow manual status refresh.

The dashboard should remain usable even when Option B is disabled.

10. Reliability and failure handling

The system must account for:

* Home Assistant unavailable.
* Cloudflare Worker unavailable.
* Cloudflare KV temporarily unavailable.
* Reolink disconnected.
* Verisure integration unavailable.
* Phone location unavailable.
* Duplicate requests.
* Network interruption during a security operation.

A failed dashboard request must never be interpreted as a successful alarm operation.

The dashboard should distinguish between:

* Command accepted.
* Command executing.
* Command confirmed.
* Command partially completed.
* Command failed.
* Current state unknown.

Security state should be refreshed from Home Assistant rather than inferred from the last button press.

11. Implementation phases

Phase 1 — Repository review

* Inspect the existing frontend.
* Inspect Cloudflare Worker code and KV bindings.
* Identify existing API routes and authentication.
* Identify deployment and rollback procedures.
* Determine how the security section should fit into the existing UI.

Phase 2 — Home Assistant foundation

* Install and configure Home Assistant.
* Configure remote access securely.
* Create the required scripts and helpers.
* Verify that Home Assistant can communicate with the dashboard infrastructure.

Phase 3 — Reolink integration

* Confirm Argus 4 and Home Hub compatibility.
* Connect the hub.
* Configure the integration.
* Verify scene switching and detection behaviour.

Phase 4 — Verisure integration

* Test the official integration.
* Evaluate the community alternative if needed.
* Verify alarm modes and state reporting.
* Test authentication and recovery.

Phase 5 — Option A: Dashboard controls

* Add the Security section to the Family Dashboard.
* Implement authenticated Worker endpoints.
* Connect the Worker to Home Assistant.
* Implement the shared Away and Home scripts.
* Add confirmation, pending, success and error states.
* Test manual operation end to end.

This phase must be completed and tested before proceeding to automatic presence activation.

Phase 6 — Option B: Automatic presence

* Install Companion Apps on household phones.
* Configure people and device trackers.
* Implement presence states.
* Add departure grace period and final presence validation.
* Connect the presence automation to the shared Away script.
* Test arrival and departure behaviour.

Phase 7 — Testing and rollout

Test the following scenarios:

1. Manual Away activation.
2. Manual Home activation.
3. One household member leaving while others remain.
4. Last household member leaving.
5. Someone returning during the grace period.
6. Phone tracker becoming unavailable.
7. Reolink integration failure.
8. Verisure integration failure.
9. Home Assistant becoming unavailable.
10. Cloudflare Worker or KV becoming unavailable.
11. Duplicate button presses.
12. Dashboard access from outside the home.

Enable automatic arming only after the manual workflow is stable and all critical safety tests pass.

12. Acceptance criteria

The implementation is complete when:

* The Family Dashboard contains functional manual Home and Away controls.
* Manual Away activation controls both Reolink and Verisure.
* Home Assistant confirms the resulting states.
* The dashboard displays actual confirmed states.
* Failed or partial operations are clearly reported.
* No privileged credentials are exposed in frontend code.
* Existing dashboard functionality remains intact.
* Option B can be enabled or disabled independently.
* Automatic activation only occurs after all configured household members are confirmed away.
* Unknown presence never triggers automatic arming.
* Manual controls continue to work when presence automation is disabled.

13. Future enhancements

Possible future improvements:

* Separate Night mode.
* Vacation mode.
* Configurable alarm modes.
* Security event history.
* Notifications when the alarm is armed.
* Notifications when an operation fails.
* Per-person presence display.
* Manual override and automation pause.
* Dashboard camera snapshots.
* Configurable departure delay.

These should be considered after the initial implementation is stable.

14. Documentation and references

* Home Assistant Companion App
* Home Assistant Person integration
* Home Assistant Reolink integration
* Reolink Home Hub compatibility
* Home Assistant Verisure integration
* Verisure OWA community integration
* Cloudflare Workers KV
* Cloudflare Workers KV consistency
* Cloudflare Worker secrets

⸻

Implementation priority: Option A — Manual Family Dashboard controls first. Option B — Automatic phone presence second. Both must use the same Home Assistant security automation.