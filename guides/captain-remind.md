# Captain Remind

**Captain Apps** menu. Inside an organization.

CaptainPBX calls people before an appointment, a delivery or a payment. They press a key to confirm, cancel or ask for a new time. Anything that needs a person is listed on **Today**.

## Before you start

You need a trunk and an outbound route, because reminders are real calls. See [Trunks](trunks.md) and [Outbound](outbound.md). Follow the calling and consent rules of your country.

## Do this

1. Select the organization and open **Captain Apps → Captain Remind**.
2. On **Settings**, enter your business name, the number people can call back, and the number they see when you call.
3. On **Reminder types**, choose **New reminder type**. Pick the closest template, fill in your details, check what people hear, and save.
4. Choose **Test & go live**. Take the test call on your own phone and press a key, then choose **Go live**. Nobody is called while a type is in testing.
5. Add people on **Reminders**, or bring in a CSV file on **Import**. Another system can also send them through the [System API](api-tokens.md).
6. Check **Today** every day. It lists who cancelled, who wants a new time, and who could not be reached.

## You are done when

A reminder you added calls the person on time, and their answer shows on the **Reminders** tab. Results over time are under **Insights → Reminder Analytics**.
