# IoT: Govee lights

Connect a Govee API key in **Settings → Integrations → Govee**, then discover your supported devices. Open **IoT** to control the lights. Credentials and device discovery belong in Integrations, not product views.

The integration targets Govee lights, including compatible curtain lights. Available controls depend on capabilities exposed for the exact model/account by Govee: power, brightness, RGB, colour temperature and supported scene/snapshot choices. A device appearing in the Govee mobile app does not guarantee its cloud API exposes every control.

## Calendar triggers

1. Subscribe to the relevant private iCal feed in Integrations.
2. Create an IoT rule that selects your calendar, event matching criteria, device and supported action.
3. Set whether it runs at an event boundary and the supported timing offset, then enable it.
4. Test with a short future event and inspect the rule's run history.

Rules are private to the account owning both the calendar and device. Workers run due actions from cached calendar events. Recurrence identity and run records prevent repeated execution of the same trigger. Provider failures are visible; an ambiguous device action is not blindly retried, so check the lights before manually repeating a request. This is scheduled cloud control, not a real-time/home-safety automation system. Keep the worker, scheduler, source calendar and internet connection available.
