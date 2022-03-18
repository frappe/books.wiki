Since Frappe Books is a Desktop app, there is no way for us to know whether
anyone is using it.

The only indicator we have is the installer download count from Github's APIs.
This is not very useful as someone could just download and delete the installer
and the counter would increment.

Because of this, and to increase motivation in developing Frappe Books, we have
decided to add anonymized opt-in telemetry.

## What is Anonymized Opt-in Telemetry?

Let's break it down:

- **Telemetry** is the collection and transmission of data. In this case, data 
  regarding how Frappe Books is used is sent to our server.
- **Anonymized** means that no personal details are added to this data, i.e. by
  looking at it there is no way for us to know who you are or where exactly you are.
- **Opt-in** means that the data will be collected only if you give us permission
  to do so.

## When and how is the data collected?

When a user starts using the app, useful information is collected and locally stored,
and when the user closes the app, this information is sent to our server.

For more details, you can check the code.

## What data is collected?

Data for each session consists of a timeline of events, stored in a `Telemetry`
object, here is what it looks like:

```typescript
interface Telemetry {
  deviceId: UniqueId;                // Unique id for each device
  instanceId: UniqueId;              // Unique id for each instance i.e. database file
  openTime: Timestamp;               // When the app was opened
  closeTime: Timestamp;              // When the app was closed
  timeline?: InteractionEvent[];     // Sequence of events, see the InteractionEvent interface below
  counts?: Record<string, number>;   // How many entries of certain docs. Eg: { "Payment": 18 }
  errors: Record<string, number>;    // How many times an error occured. Eg: { "NotFoundError": 3 }
  country: string;                   // Country set during Setup
  language: string;                  // Selected language.
  platform: string;                  // "Mac" or "Linux" or "Windows"
  version: string;                   // The app's version. Eg: "v0.3.2.-beta.0"
}

interface InteractionEvent {
  time: Timestamp;                   // When the event occured
  verb: string;                      // What the event was. Eg: "created", "navigated"
  noun: string;                      // On what the event was performed. Eg: "Payment"
  more?: Record<string, unknown>;    // Contextual information. Eg: navigation routes
}

type UniqueId = string;              // A randomly generated alphanumeric string. Eg: "nb2ii7sq0k61h4l483cn1nbiq9bx"
type Timestamp = number;             // Number of milliseconds since Unix epoch. Eg: 1646976516269
```

The `deviceId` and `instanceId` are completely anonymized, we don't collect your
name or company name or some other personal information.

Since `more` is ambiguous, you can:

- Take our word that it doesn't contain personal information.
- Check the code for assurance. The term to [search for is `telemetry.log`](https://github.com/frappe/books/search?q=telemetry.log), the
  third parameter is `more`.

Here's a [reference to the full `telemetry/types.ts` file](https://github.com/frappe/books/blob/master/src/telemetry/types.ts).
And here's the [telemetry source code](https://github.com/frappe/books/tree/master/src/telemetry).

## Telemetry Settings
The telemetry settings are under _Setup > Settings > System_

Since some may not be comfortable with detailed usage tracking using `timeline` and
`counts`, there are three options for the telemetry setting.

1. **Allow Telemetry**: This collects all the fields for the above mentioned
   `Telemetry` object.
2. **Don't Log Usage**: This prevents `counts` and `timeline` from being
   collected.
3. **Don't Log Anything**: This completely stops telemetry, no data is sent to
   our server, you will be invisible to us.

_Note: switching on Telemetry also enables automatic error reporting, which means that if an unexpected error is_
_thrown then a report regarding it will be sent to our servers. So you'll be helping us twofold!_

## Example Telemetry Data

<details>
<summary><code>[show/hide]</code></summary>

This is actual collected data (not generated).

```json
{
   "locale":{
      "country":"India",
      "language":"English"
   },
   "deviceId":"nb2ii7sq0k61h4l483cn1nbiq9bx",
   "instanceId":"ermz5td2714d6kfvl0imz3pgdr59",
   "openTime":1646977913890,
   "timeline":[
      {
         "time":1646977913890,
         "verb":"navigated",
         "noun":"route",
         "more":{
            "from":"/",
            "to":"/"
         }
      },
      {
         "time":1646977921078,
         "verb":"navigated",
         "noun":"route",
         "more":{
            "from":"/",
            "to":"/list/SalesInvoice"
         }
      },
      {
         "time":1646977927538,
         "verb":"navigated",
         "noun":"route",
         "more":{
            "from":"/list/SalesInvoice",
            "to":"/list/Customer"
         }
      },
      {
         "time":1646977930656,
         "verb":"navigated",
         "noun":"route",
         "more":{
            "from":"/list/Customer",
            "to":"/list/Customer?edit"
         }
      },
      {
         "time":1646977941416,
         "verb":"created",
         "noun":"Customer"
      },
      {
         "time":1646977941417,
         "verb":"navigated",
         "noun":"route",
         "more":{
            "from":"/list/Customer?edit",
            "to":"/list/Customer?edit"
         }
      },
      {
         "time":1646977944769,
         "verb":"navigated",
         "noun":"route",
         "more":{
            "from":"/list/Customer?edit",
            "to":"/list/PurchaseInvoice"
         }
      },
      {
         "time":1646977946392,
         "verb":"navigated",
         "noun":"route",
         "more":{
            "from":"/list/PurchaseInvoice",
            "to":"/list/JournalEntry"
         }
      },
      {
         "time":1646977949571,
         "verb":"navigated",
         "noun":"route",
         "more":{
            "from":"/list/JournalEntry",
            "to":"/report/general-ledger"
         }
      },
      {
         "time":1646977955880,
         "verb":"exported",
         "noun":"general-ledger",
         "more":{
            "extention":"csv"
         }
      }
   ],
   "errors":{
      
   },
   "counts":{
      "Payment":201,
      "PaymentFor":852,
      "SalesInvoice":770,
      "SalesInvoiceItem":921,
      "PurchaseInvoice":81,
      "PurchaseInvoiceItem":130,
      "JournalEntry":2,
      "JournalEntryAccount":5,
      "Account":80,
      "Tax":18,
      "Customer":207,
      "Supplier":8
   },
   "version":"0.3.2-beta.0",
   "closeTime":1646977959805
}

```

</details>

---

P.s We really hope you switch telemetry on to whatever extent. It would be really helpful if you do and would help us make Frappe Books better. But if you don't want to enable it, it's alright, we understand. 🙂

If you have any additional questions, you can either ask on our [Telegram Group](https://t.me/frappebooks) or [raise an issue](https://github.com/frappe/books/issues/new).